---
layout: post
title: "A Hundred-Year Token in MinIO's Audit Log"
date: 2026-12-14 18:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's audit log recorded the token its servers use to call each other,
  valid for 100 years. A force-delete ignored a user's delete restrictions.
  A missing credential file started the server as minioadmin. All three are
  fixed in aursu.16.
---

Alongside its [data fixes](/minio-fork/2026/12/14/moving-objects-between-minio-pools-lost-some-of-them.html), aursu.16 carried three security fixes. On 14 December the release text asked every deployment to upgrade, and anyone who keeps audit logs to read the upgrade notes first.

## The token in the audit log

The servers of a MinIO cluster talk to each other over websocket routes. Each connection carries `Authorization: Bearer <token>`. The token is signed with the root secret and stays valid for 100 years. Each server's internal storage API accepts it from anyone who presents it.

Those websocket routes went through the same middleware as admin calls, which writes an audit record. A websocket handler runs for the life of the connection, so the record was written when the connection closed, for example at a node restart. The record copied the request headers, token included.

On aursu.15 I took a token from the audit log after the server that issued it had restarted, and used it to read a private object's data from another node. Audit records go to whatever audit target is configured, and its readers are not necessarily the cluster's administrators. The same records also held the signatures of presigned URLs in the query, so a URL could be rebuilt and replayed for as long as it was valid, up to seven days.

Audit records now redact these values the way `mc admin trace` has since aursu.15 ([`90f5415`](https://github.com/aursu/minio/commit/90f5415d1c6a2f5379362e1d1f8d876dd3654c76)). An `Authorization` header keeps its scheme, access key and signed header names, because those tell the reader who called. Signatures, tokens and passwords become `*REDACTED*`. One shared list of secret keys serves both trace and audit, so the two cannot drift apart.

I did not stop auditing those routes. That would have closed the token on one path only, and the records show when a node's connection ended, which is worth keeping. Only a new root secret invalidates the token itself. The upgrade notes say so: if old audit logs reached a place with wider access, rotate the root credentials and restrict the old records.

AIStor's release notes listed the token part as fixed in May 2026.

## A force-delete past delete restrictions

`mc rm --force --purge <key>` sends `x-minio-force-delete: true`. The server then deletes the key and everything under `<key>/`, every version, in every pool. It authorized all of that as `s3:DeleteObject` on the name alone. Measured on aursu.15:

- a user denied `s3:DeleteObjectVersion` erased every version of a key;
- a user denied deletes under `<bucket>/protected/*` erased the whole prefix by force-deleting `protected`, in versioned and unversioned buckets alike;
- a `versionId` sent with the header was ignored, and every version went.

Force-delete of an object now needs its own action, `s3:ForceDeleteObject`, just as force-delete of a bucket needs `s3:ForceDeleteBucket` ([`23d1e3e`](https://github.com/aursu/minio/commit/23d1e3e49dfa05692ec51e0c78366c20d8659346)). It is checked on the keys under the name as well, and refused together with a `versionId`. Root and the `s3:*` policies keep it. Custom policies that list actions need the new one added. I did not reuse the bucket action, because granting it on object resources would have widened existing bucket grants.

## The default credentials, by accident

`MINIO_ROOT_USER_FILE` and `MINIO_ROOT_PASSWORD_FILE` name files that hold the root credentials, which is how a container gets them from a mounted secret. If such a file was missing, because of a mistyped path or a secret that was not mounted, or if it was empty, the server ignored it. With no other credentials set, it started with `minioadmin`/`minioadmin` and printed only a warning.

Now an empty credential file stops the server, and so does a missing one when no other root credentials are set ([`5e33503`](https://github.com/aursu/minio/commit/5e33503f58697602a17319fd2550b48bdecbe4dc)). This one was fixed in the fork only.

A smaller fix in the same release: the account info API, with an option neither `mc` nor the console sends, cached one bucket's prefix usage for all buckets, so a user could see prefix names of a bucket they had no access to.

Details are in the fork's notes [149](https://github.com/aursu/minio/blob/master/fork/notes/149-audit-credentials.md) and [150](https://github.com/aursu/minio/blob/master/fork/notes/150-object-force-delete.md).
