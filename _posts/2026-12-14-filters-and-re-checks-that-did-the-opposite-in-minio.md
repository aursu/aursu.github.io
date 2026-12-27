---
layout: post
title: "Filters and Re-checks That Did the Opposite in MinIO"
date: 2026-12-14 14:00:00 +0100
series: minio-fork
categories: minio storage
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A lifecycle re-check that never ran, a key rotation that brought deleted
  objects back, a batch filter that copied exactly what it was meant to leave
  out, and part numbers that returned another part with status 206. None of
  them raised an error.
---

The [pool and decommission bugs](/minio-fork/2026/12/14/moving-objects-between-minio-pools-lost-some-of-them.html) lost data in bulk. The bugs in this post were quieter. Each one did something close to what was asked, returned success, and left the data deleted, exposed or wrong. Most were leads from AIStor's release notes, which I measured on aursu.15 and fixed in aursu.16 on 14 December.

## A lifecycle re-check that never ran

A lifecycle rule can expire every version of a key. The scanner evaluates the rule and queues the expiry, and a worker deletes later. A client may write a new version in between. Upstream added a re-check for that window in March 2024 ([`289223b`](https://github.com/minio/minio/commit/289223b6de752e20e2d77c59ade64e026431008a)): read the current version and evaluate the rule again before deleting.

The re-check runs only when the expiry options reach it, and they never did. The multi-pool delete path passed on a single flag and dropped the rest, so the re-check was dead code on every deployment, one pool included. The AIStor note covered the re-check. Reading it led to the dropped options, the wider defect.

With one pool, a version written in the window was deleted along with every older one. With two pools it got worse. Each pool's scanner sees only that pool's versions. An old matching version in one pool and a newer version in the other were both deleted, on every scan, with no race needed.

The expiry now reaches the re-check, which reads the newest version across all pools ([`5f6ab92`](https://github.com/aursu/minio/commit/5f6ab9234017a7a4fd4b3015215b16e5038aa68c)). Two independent reviews then found more. The re-check has to wait while a pool cannot be read, and it has to lock the key in every pool, so that a write landing between the check and the delete is not lost. Batch expiry now takes the same lock.

## A key rotation that brought deleted objects back

A key rotation batch job re-encrypts objects under a new KMS key. It wrote each version's user metadata back as the version's whole metadata. That copy lacked the tags and `Expires`, so every rotated version lost them, and with them the lifecycle filters, replication filters and tag-based policies that read them. It also passed no modification time, so each version got the current one. Versions are ordered by that time. An old version under a delete marker rose above the marker, and `GET` returned the deleted object.

Rotation now changes only the encryption key ([`b95ca01`](https://github.com/aursu/minio/commit/b95ca016bb80666a18feabdc42e221c7c86a66e6)).

A second problem with rotation was not in AIStor's notes. The template that `mc batch generate <alias> keyrotate` prints names the key filter `kmskey` and gives ages like `7d`. The server read only `kmskeyid` and Go durations like `168h`. A job with `kmskey` alone dropped the filter without an error and re-encrypted every object it matched. Both spellings are now accepted ([`ac18a33`](https://github.com/aursu/minio/commit/ac18a334bee1e89b5c8586d9a64b2cb26f8be35c)).

## Filters that worked backwards

**Batch replication from a remote source.** The filter function is named `skip`, and returns true to leave an object out. Its tag and metadata branches were written as if true meant "copy". A job filtered on `class=public` copied every object except the public ones, so an operator pulling a public subset got exactly the data the filter was meant to keep out ([`d5526c8`](https://github.com/aursu/minio/commit/d5526c88cbc525bb4b444c0e6787e1aa88f2b298)).

**Replication rules with several tags.** In S3, an `And` filter requires every tag. The replication code accepted an object on the first tag it had. A rule for `env=prod` and `class=public` also replicated objects tagged `env=prod` and `class=secret`, often to another site with other readers. Lifecycle filters in the same code base already required every tag ([`81c364a`](https://github.com/aursu/minio/commit/81c364a0a1fac99c0cea21eaade43232522c60ed)).

## Part 3 that was part 5

S3 lets a multipart object consist of parts 1, 3 and 5. For `GET` with `partNumber=3`, the server checked that part 3 existed, then counted three parts from the start and returned part 5. The status was 206 with a valid-looking `Content-Range`, so a parallel downloader would assemble wrong data and never know. HEAD reported the wrong size the same way. The lookup is now by number ([`2db7033`](https://github.com/aursu/minio/commit/2db70337d9d8e6698fef35f0107e90ff6c968a5e)).

Details are in the fork's notes [153](https://github.com/aursu/minio/blob/master/fork/notes/153-key-rotate-metadata.md) to [158](https://github.com/aursu/minio/blob/master/fork/notes/158-part-number-lookup.md).
