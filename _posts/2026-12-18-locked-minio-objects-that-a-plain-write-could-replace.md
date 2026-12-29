---
layout: post
title: "Locked MinIO Objects That a Plain Write Could Replace"
date: 2026-12-18 18:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Object Lock is meant to keep a version unchanged until its retention ends.
  In MinIO a key ending in a slash, a multipart upload under its stored name,
  a batch delete and a write that named a version could all replace or remove
  a locked version. The fixes in aursu.18, and the one exception folders
  needed.
---

[Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) keeps a version from being overwritten or deleted. Under COMPLIANCE retention nobody can change it until the date passes, root included. Under GOVERNANCE only a caller with `s3:BypassGovernanceRetention` who sends the bypass header can. A legal hold works like COMPLIANCE without a date. aursu.18, released on 18 December, closes five ways around it. A probe test on 17 December found the first; the others turned up in reviews of the fixes, the same week as the [signature fixes](/minio-fork/2026/12/18/what-a-signed-minio-request-could-still-change.html).

## Keys that end in a slash

A key like `reports/` usually marks a folder. MinIO stores it as a directory object with only one version, the null version, even in a versioned bucket. A second write to it does not add a version: it replaces that one in place.

The lock check read the existing version only when the request named a version, and a write to `reports/` names none. So any user with `s3:PutObject` could write to a locked `reports/` again, and the write replaced the data and removed the retention and the legal hold. A plain `PutObject`, a streaming upload, `CopyObject`, a POST upload and a directory entry in an uploaded archive all did it.

A multipart upload reached the same object by another name. MinIO stores `x/` on disk as `x__XLDIR__`. A multipart upload for `x/` is refused, but one for the literal key `x__XLDIR__` was not. It got the null version, and completing it replaced the locked `x/`.

`DeleteObjects` removed such a version for good. The batch delete read each entry's version before it mapped the key to the null version, and kept what it read in variables shared by all entries. For a locked `x/` the retention check saw an empty object, or the entry before, and let the delete through.

## Writes that name a version

`PutObject`, `CopyObject` and `CreateMultipartUpload` accept a `versionId` in MinIO, which replaces that version in place. AWS S3 has no such parameter. The check refused it over COMPLIANCE and legal hold, but not over GOVERNANCE: any user with `s3:PutObject` replaced a version under GOVERNANCE retention without the bypass header or the right a delete of that version needs.

An entry of an uploaded archive can name a version too, with a `minio.versionId` record. The check read the version from the request URL instead, saw none, and the entry replaced a version under any lock.

## The fixes

All of this is in one commit ([`ce366f3`](https://github.com/aursu/minio/commit/ce366f3d17da34bad27129fb077c32b8b153abd2)):

- A write to a key ending in `/` in a bucket with Object Lock reads the null version first and is refused with `ObjectLocked` while it is locked, GOVERNANCE included.
- A multipart upload for a name stored as a directory object is refused.
- `DeleteObjects` maps each key before it reads the version, and starts every entry with a clean state.
- A write that names a version honours GOVERNANCE: without the bypass header it is refused, with it the caller needs `s3:BypassGovernanceRetention`. An archive entry is checked against its own version.

The code is the same in upstream's last release; the defects were not run there. No CVE record for them is known to me.

## The folder exception

Refusing every write to a locked `reports/` broke something real. Clients write empty folder markers again and again, and in a bucket with default retention the first marker is locked at once. So an empty marker may replace an empty locked marker when the old one is not on legal hold and the new one gets the same mode, or COMPLIANCE over GOVERNANCE, until the same date or later.

The first version of this exception only checked that both objects were empty. That left a gap: an empty write without retention headers left an unlocked marker, and the next write put data there. The check now looks at the lock the handler is about to store, and at the stored size, not one the client declares.

A marker locked longer than the bucket's default retention, for example after that default was shortened, cannot be re-created without headers that keep its lock. Such a client gets 400.

Details are in notes [180](https://github.com/aursu/minio/blob/master/fork/notes/180-directory-object-lock.md) and [181](https://github.com/aursu/minio/blob/master/fork/notes/181-versioned-write-lock.md).
