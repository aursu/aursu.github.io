---
layout: post
title: "A MinIO Batch Job That Deleted COMPLIANCE Data"
date: 2026-12-24 18:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's batch expire job deleted versions under COMPLIANCE retention and
  legal hold, and reported success. A POST upload accepted lock fields and
  stored no lock. A replication copy changed a locked version's metadata.
  Three Object Lock fixes in aursu.20.
---

Under [Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) COMPLIANCE retention, not even root can delete a version before its date. The [earlier Object Lock fixes](/minio-fork/2026/12/18/locked-minio-objects-that-a-plain-write-could-replace.html) closed writes that replaced locked versions. aursu.20, released on 24 December, closes three more gaps, one of them a plain delete.

## Batch expire ignored the lock

MinIO's [batch expire](https://aursu.github.io/minio/administration/batch-framework-job-expire.html) job walks a bucket and deletes the versions its rules match: older than some age, or all but the newest few. None of its delete paths looked at a lock. It deleted versions in bulk through an internal call that neither the pool nor the erasure layer checks, and "all versions" through a prefix delete that removes a key with whatever versions it has at that moment.

Measured on aursu.19: 9 of 9 locked versions deleted, under COMPLIANCE, GOVERNANCE and legal hold, as the latest version and under a delete marker, and every job reported success. The root user's plain `DELETE` of the same version is refused. So anyone allowed `admin:StartBatchJob` could destroy COMPLIANCE data for good. The code is upstream's.

Since [`0693e1a`](https://github.com/aursu/minio/commit/0693e1a4b6d2ec4c49bd7d08e677103cbfa14b35), on a bucket with Object Lock, the job deletes each version as an S3 `DELETE` would: the lock is checked under the object's write lock, after the version is read. A locked version is kept, and the batch trace shows it as "Object is WORM protected". It counts neither as expired nor as failed, so the job does not retry it three times and then end failed for doing what it may. Buckets without Object Lock are unchanged.

With `retainVersions: 0`, which means "delete every version of the key", a key with any locked version is left whole. Deleting the unlocked versions around a locked older one would have made that older version the latest, so a deleted object would come back, or old content would replace new.

I did not filter locked versions during the walk alone. A legal hold placed while the job runs would then not hold. The check at the delete costs one metadata read the delete does anyway. On a lock bucket the job is now slower, one version per call instead of up to 1,000.

The new test also exposed a data race at the end of every batch expire job, upstream's too. I fixed it in the same change rather than keep the test out of the race run.

## A POST that promised a lock

A POST policy form could name `x-amz-object-lock-mode`, `x-amz-object-lock-retain-until-date` and `x-amz-object-lock-legal-hold`. MinIO accepted them and applied none. Measured on aursu.19: a form asking for COMPLIANCE for 30 days and a legal hold stored the object with neither, and answered 204. The uploader believed the object locked.

Such a form is now refused with 400 before anything is written, and the message points to `PutObjectRetention` and `PutObjectLegalHold` ([`5540254`](https://github.com/aursu/minio/commit/55402541bec72b3eeff8800e70aee216aed5f58f)). Applying the fields instead would have let a POST set locks without `s3:PutObjectRetention` or `s3:PutObjectLegalHold`, which is a new feature, not a fix. The bucket's default retention still applies to POST uploads.

## A replication copy that changed metadata

Replication sends a lock or tag change as a copy of the version onto itself. aursu.19 made that copy [keep the data](/minio-fork/2026/12/20/replica-writes-that-broke-object-lock-and-decrypted-data.html), but the target still took the request's content type, user metadata and time. So the replication right could change a locked version's metadata, and a newer time made an older version the latest.

A lawful source never changes an existing version's metadata this way: a metadata change on the source makes a new version, and that replicates as one. So such a copy now keeps the version's metadata and time for every version, locked or not, and changes only its tags, retention and legal hold ([`125d0a3`](https://github.com/aursu/minio/commit/125d0a3cd4ae188db563253077223f922961301a)).

Details are in notes [201](https://github.com/aursu/minio/blob/master/fork/notes/201-post-object-lock-fields-refused.md), [206](https://github.com/aursu/minio/blob/master/fork/notes/206-batch-expire-object-lock.md) and [219](https://github.com/aursu/minio/blob/master/fork/notes/219-replica-self-copy-keeps-version.md).
