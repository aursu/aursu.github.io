---
layout: post
title: "Five More Ways Around One Upload Form"
date: 2026-12-05 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  After the first fix to MinIO's fan-out upload, the same form kept finding
  ways past the rules: a list decoded before authentication, an empty list
  that became a plain upload, a published CVE I had missed, and fields the
  signed policy never named.
---

The [previous post](/minio-fork/2026/12/05/one-upload-form-many-objects-and-metadata-nobody-checked.html) ended with fan-out uploads checked for metadata, permission per key and size, in `aursu.9`. Over the next three weeks the same form came back five times.

## 1. Bounded bytes are not bounded memory

I had limited the list to about 20 MiB and treated that as a limit on memory. A cross review of the next pull requests showed that it was not. The list was still decoded while the form was read, before the signature check, so any client could make the server decode it. On the published `aursu.9`, one unauthenticated 20 MiB request of minimal entries added up to a gigabyte of memory, and four in parallel were killed under a 2 GB limit. A count limit alone would not have helped: one entry whose metadata was full of short keys cost 310 MB. Now the list is kept as bytes until the signature and the form's permission are checked, and then decoded, with at most 10,000 entries ([`3b338a9ed`](https://github.com/aursu/minio/commit/3b338a9ed3b00e101468a7839a8822a3a857979f)).

## 2. The fix's own regression

To decode after authentication, the handler had to decide earlier whether a request is a fan-out, and it now decided by whether the list was blank. A list of just `}` is not blank, but it decodes to no entries without an error. Every fan-out check passed, and further down the handler, which still counted entries, stored the form as a plain upload. A user allowed `s3:PutObjectFanOut` but not `s3:PutObject` stored 64 MiB under the form's key. The review of the next set of pull requests caught it before the release, and a list with no entries is now refused ([`0216bb7c9`](https://github.com/aursu/minio/commit/0216bb7c94d95a1689a052624ef93827f1cdd357)). Both shipped in `aursu.10`.

## 3. A field outside the signed policy

A POST policy is a signed list of conditions on the form's fields, and a plain form is refused if it carries a field the policy does not name. The fan-out list was exempt from that rule, and its entries' keys from the policy's `$key` conditions. Since `aursu.14`, the policy must name the list, and every entry's key must meet the key conditions ([`f66343f94`](https://github.com/aursu/minio/commit/f66343f942d68db067c1535ba87819d6bac5447d)). This changes the contract: the Go SDK's `PutObjectFanOut` does not name the list, and it is now refused.

## 4. The CVE I had missed

On 17 December, re-reading the other forks' public fixes, I found one I lacked. [relvo-labs/granary](https://github.com/relvo-labs/granary) had fixed it on 4 December as CVE-2026-55801, and it was published on 21 December as [CVE-2026-156782](https://github.com/advisories/GHSA-pw87-fjp6-4j8m), rated high. A fan-out checked only `s3:PutObjectFanOut`. That action has no tag or encryption condition keys, and a `Deny` on `s3:PutObject` does not name it. So a user with a broad grant such as `readwrite` could write past a `Deny s3:PutObject` on a prefix or a tag, and in an unversioned bucket an overwrite is data loss. On `aursu.17`, all four attacks wrote their objects: an entry under a denied prefix, an entry with a denied tag, an entry stored as `text/html` against a policy signed for `image/*`, and a user with only `s3:PutObjectFanOut`. One existing test even asserted that the last one should succeed.

Each entry is now authorized as the PUT it is, with both permissions and with its own tags, and held to the policy's conditions on its content type, metadata and tags ([`f8050263d`](https://github.com/aursu/minio/commit/f8050263da8af198e1dad24876a233400f88d97d)). All four attacks get 403 in `aursu.18`. Removing fan-out altogether would have been a few lines, but clients use it, so I kept it working.

## 5. Fields no condition names

One gap remained, found while preparing `aursu.20`. An entry was checked against the conditions that named its fields, but a field that no condition named was not checked at all. Under a policy whose only fan-out condition was `["starts-with", "$x-minio-fanout-list", ""]`, an entry stored `x-amz-meta-planted` and a tag, while a plain form with the same field was refused. Now an entry's metadata and tags must be named by the policy, as a form's fields are ([`9a80e9edb`](https://github.com/aursu/minio/commit/9a80e9edbbb974258ca80d70ab38e8d02fa8e359)).

Looking back, every round fixed what it saw. The rule that covers all of them, that an entry is an upload and must pass everything an upload passes, took until the fourth round to be written down. The notes are [106](https://github.com/aursu/minio/blob/master/fork/notes/106-fanout-list-after-auth.md), [113](https://github.com/aursu/minio/blob/master/fork/notes/113-fanout-list-without-entries.md), [184](https://github.com/aursu/minio/blob/master/fork/notes/184-fanout-put-authz.md) and [216](https://github.com/aursu/minio/blob/master/fork/notes/216-fanout-entry-fields-named.md).
