---
layout: post
title: "One Upload Form, Many Objects, and Metadata Nobody Checked"
date: 2026-12-05 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's fan-out upload writes one form's data under many keys, each with its
  own metadata. That metadata was stored as given: a user could lock an object
  so that even root could not delete it, plant response headers, and write
  outside the prefix they were allowed.
---

MinIO has an extension to the browser-form upload, the S3 POST policy: a form field named `x-minio-fanout-list` makes one request write the same data under many keys. Each entry in the list gives its own key, metadata and tags. The Go SDK exposes it as `PutObjectFanOut`. An independent review of the upload handlers flagged this path, and it turned out to skip most of what a plain upload checks.

## What an entry could store

An ordinary upload keeps only user metadata (`x-amz-meta-*`) and a fixed set of standard headers from the client. A fan-out entry's `metadata` went into the object's stored metadata exactly as given. Two kinds of key do harm there.

The first kind is keys the server reads as its own state: the internal keys for encryption, compression and the archive index, and the Object Lock keys. In a bucket with Object Lock, I stored an entry with `X-Amz-Object-Lock-Mode: COMPLIANCE` and a retain-until date of 2999. Deleting that version as root then failed with "Object is WORM protected and cannot be overwritten". A user who may upload had locked an object for a thousand years.

The second kind is keys that come back as response headers. On every GET and HEAD, MinIO writes each stored key that is neither internal nor user metadata as a header. A `Set-Cookie`, `Access-Control-Allow-Origin`, `Strict-Transport-Security` or `X-Accel-Redirect` stored with an object was served with it.

Two more gaps sat beside these:

- **The permission covered only the form's own key.** A user allowed fan-out under `allowed/*` wrote `admin/secret`.
- **The list had no size limit,** and it was decoded before the signature was checked. A 21 MiB list was accepted.

Smaller oddities confirmed that nobody had looked closely. A `Content-Type` given in an entry was stored under that spelling, which the object layer does not read, so the object came back as `application/octet-stream`. In a list where only the second entry was bad, the first had already been written. Upstream MinIO has the same code.

## An allowlist, not a denylist

My first version refused only `x-amz-*` and `x-minio-*` keys other than user metadata, so that clients sending bare keys such as `color` kept working. A review pointed out what I had missed: every bare key is exactly the kind that comes back as a response header. The second version ([`1d1311ee1`](https://github.com/aursu/minio/commit/1d1311ee18c8124ec50af3bcc9c82419513ed9f1)) uses an allowlist, and three rules refuse the whole request before any entry is written:

- **Metadata.** An entry may carry user metadata and six standard headers (`content-type`, `cache-control`, `content-language`, `content-encoding`, `content-disposition`, `expires`). Anything else gets the same `InvalidArgument` a plain PUT gets for reserved metadata.
- **Permission.** `s3:PutObjectFanOut` is checked for every entry's key, not only the form's.
- **Size.** The list must fit the memory budget every other form field is read within, about 20 MiB.

I rejected dropping the refused keys and writing the rest. The client would believe its metadata had been stored. I also did not check entries against the policy's `$key` condition at this point: the Go SDK signs its form for one random key and lists the real keys only in the fan-out field, so every SDK fan-out would have been refused.

| entry | before | `aursu.9` |
|---|---|---|
| Object Lock retention until 2999 | stored, root cannot delete | refused |
| `Set-Cookie`, `Access-Control-Allow-Origin` | stored, served on GET | refused |
| key outside the allowed prefix | written | `AccessDenied` |
| 21 MiB list | accepted | refused |
| bad second entry | first entry written | nothing written |

That shipped in `aursu.9`, and I considered fan-out done. It was not. The next post covers the five ways around this form that turned up over the following weeks. Details in [note 102](https://github.com/aursu/minio/blob/master/fork/notes/102-post-policy-fanout-reserved-metadata.md).
