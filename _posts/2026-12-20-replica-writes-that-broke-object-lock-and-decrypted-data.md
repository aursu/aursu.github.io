---
layout: post
title: "Replica Writes That Broke Object Lock and Decrypted Data"
date: 2026-12-20 10:00:00 +0100
series: minio-fork
categories: minio security replication
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A MinIO write marked as a replica skipped the Object Lock check, so any user
  with readwrite could replace or delete a COMPLIANCE version. Fixing it led
  to a second finding: replication's own metadata updates rewrote the data and
  stored SSE-KMS objects in plain text on the target.
---

[Bucket replication](https://aursu.github.io/minio/administration/bucket-replication.html) copies each new version to a target bucket, usually on another cluster. The target accepts those writes as replicas: they arrive with `X-Amz-Replication-Status: REPLICA` and keep the source's version ID, time and lock. Two defects on that path are fixed in aursu.19, released on 20 December.

## A replica that ignored the lock

A replica write needs `s3:ReplicateObject`. Since aursu.14 the server checks that right before it accepts the header. But `s3:*`, and with it the built-in `readwrite` policy, includes the replication actions, as on AWS.

A write marked as a replica skipped the Object Lock check of the version it named. Measured on aursu.18 with four callers, from a `readwrite` user to root: each could replace the data of a version under COMPLIANCE, GOVERNANCE or legal hold with `PUT ?versionId=`, a copy, a multipart upload or an archive entry; drop its lock with a copy of the version onto itself; or delete it. COMPLIANCE, which is meant to stop even root, stopped nobody.

Lawful replication lost locks too. When the source extended a retention, the change reached the target as a metadata copy, and the target stored the version without any lock.

The fix on 19 December ([`ff509cd`](https://github.com/aursu/minio/commit/ff509cd424f9c3851e4952d36b43599371ab7e7e)):

- A version under COMPLIANCE that has not expired, or on legal hold, keeps its data and cannot be deleted by a replica. The one replica write allowed over it is a copy of the version onto itself, which is how replication sends lock and tag changes, and that copy cannot weaken COMPLIANCE.
- A replica that sets no lock keeps the one the version has.
- GOVERNANCE stays with the source. The source checked the bypass when its user deleted the version, and the delete it replicates carries no bypass header.

I did not protect GOVERNANCE on the target as well. A version the source deleted with the bypass would then stay on the target for good, because the documented replication users lack `s3:BypassGovernanceRetention`. Taking the replication actions out of `s3:*` would break setups that replicate with a `readwrite` target user, and leave root as it was.

## The copy that rewrote everything

An independent review before the tag tested the fix with real replication and found that the copy of a version onto itself did more than change metadata. The target wrote the data again:

- An SSE-KMS version was decrypted and stored in plain text on the target's drives. The copy carries no encryption headers, so the handler read the encrypted source and wrote it out unencrypted. The test data was found in the files on the target's drive, on aursu.18 too. A target bucket with SSE-KMS as its default encryption was not affected. This code is upstream's, from 2023.
- Lock changes of an SSE-C version never arrived: without the SSE-C copy headers the handler misread the stream and answered 400 `ExcessData`.
- SDK checksums and the multipart layout were lost, because a copy computes a new checksum on the server.
- My lock fix made it worse for multipart versions. The rewrite gave the target version a new ETag, the source then sent the whole version again, and the target refused it over the lock. Lock changes stopped replicating after the first.

Since [`ff447b0`](https://github.com/aursu/minio/commit/ff447b081dd689b24d6d7404719eb9e33d77fc54) a replica copy of a version onto itself changes metadata only. The data, its encryption, checksums, parts and ETag stay as the first replication wrote them. Such a copy with an SSE-C key is refused: replication never sends one.

The review's own suggestion was to keep the old ETag on the rewrite. That would have made the lock state converge, but the data would still be rewritten, and SSE-KMS data would have stayed in plain text for good, since matching ETags stop the source from ever sending the version again.

Data already stored in plain text on a target stays so until the version is replicated again in full. Details are in notes [191](https://github.com/aursu/minio/blob/master/fork/notes/191-replica-object-lock.md) and [197](https://github.com/aursu/minio/blob/master/fork/notes/197-replica-self-copy-metadata-only.md).
