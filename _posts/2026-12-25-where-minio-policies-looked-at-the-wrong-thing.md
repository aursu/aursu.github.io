---
layout: post
title: "Where MinIO Policies Looked at the Wrong Thing"
date: 2026-12-25 18:00:00 +0100
series: minio-fork
categories: minio security iam
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A Deny on p/* did not cover the stored name of p/. Anonymous reads chose
  their own response headers. Removing a group member needed the right to add
  one. Keycloak's purge asked about the wrong user. Authorization decisions in
  MinIO that read the wrong value, fixed in aursu.20.
---

A policy decision is only as good as the values it is given. aursu.20, released on 24 December, fixes a set of places where MinIO handed its checks the wrong name, the wrong user or nothing at all. Several had public fixes in pgsty's fork. All of them were measured on aursu.19.

## A stored name past a Deny

MinIO stores a directory object `p/` on disk as `p__XLDIR__`, the same suffix the [Object Lock post](/minio-fork/2026/12/18/locked-minio-objects-that-a-plain-write-could-replace.html) met in multipart uploads. A client could name the stored form directly. The object layer then acted on `p/`, while the policy was matched against `p__XLDIR__`, which a statement on `p/*` does not match.

With a `Deny` of `s3:PutObject` on `p/*`, a `PUT p__XLDIR__` wrote `p/`. HEAD, tagging, DELETE, a DeleteObjects entry, CopyObject, POST forms, fan-out and archive entries all read or changed it the same way. A key holding `__XLDIR__` is now refused with 400 wherever the S3 API takes a key ([`c61be3b`](https://github.com/aursu/minio/commit/c61be3bec196e8e9c8412a0e01f6d8e0e01ff1e3)). The check runs before authentication, because it depends on the name alone.

## Response headers chosen by anyone

S3 lets a signed GET override response headers with `response-content-type` and five siblings. MinIO allowed it anonymously too. So `response-content-type=text/html&response-content-disposition=inline` on a public text file served it as HTML from the S3 endpoint's origin. It also matched the parameter names in any case, while Signature V2 signs only the lower-case ones, so the holder of a presigned V2 link could add `Response-Content-Type`.

An anonymous `response-*` request now gets 400, as on AWS, and only the exact names set a header ([`7dc687e`](https://github.com/aursu/minio/commit/7dc687e8751460d55aa4afadbc1d8f1f131474d2)). pgsty's [`eda8ed4`](https://github.com/pgsty/silo/commit/eda8ed47fdda0252b53073d7ec9fe243bd6959bf) ignores the parameters instead. I refuse them, so a client can tell they did nothing.

## One right for two operations

`mc admin group add` and `mc admin group rm` use one admin endpoint, which checked `admin:AddUserToGroup` for both. A user with only that right removed a member and deleted an empty group; a user with only `admin:RemoveUserFromGroup` was refused. Each operation now needs its own action ([`9705024`](https://github.com/aursu/minio/commit/97050241efd74c09fca39a54fff696223ec82a0f)), as in pgsty's [`a8a6a66`](https://github.com/pgsty/silo/commit/a8a6a66ff5ae373383360fa7012072e77007a370).

## The wrong user, or the wrong value

MinIO periodically removes the credentials of users deleted from Keycloak. The purge asked Keycloak about the user named by an `ldapActualUser` claim, which an ID token could carry. A removed user whose token named an enabled user kept the session and the access key; the reverse would remove a live user's credentials. Credentials issued without an `iss` claim were never purged at all.

Two policy conditions read values that were not there. An internal user's groups are kept in IAM, not in its credentials, so a `Deny` on `aws:groups` did not stop a member of the group. A `Deny` of web identity sign-ins with `sts:DurationSeconds` over 3600 was passed by a sign-in that named no duration, and that sign-in got the ID token's 12 hours.

The purge now asks about the token's subject, and `ldapActualUser` is dropped from ID token claims at sign-in. Internal users' IAM groups are their `aws:groups`, and the duration check uses the lifetime the session actually gets ([`a5acbcd`](https://github.com/aursu/minio/commit/a5acbcd20ec446ffffa6d33c0fa9176e8d96ca62)). The purge fix is also pgsty's [`9284a9a`](https://github.com/pgsty/silo/commit/9284a9a14d7df21d0fb44a605ac4563a7c02ca90).

## Checks in the wrong order

Three PUT handlers that verify streaming signatures themselves checked the claimed key's permission before its signature. With a wrong secret, a key allowed to write got `SignatureDoesNotMatch`, a key without the right got `AccessDenied`. Anyone who knew an access key learned where it could write. The signature is now checked first ([`efc84e7`](https://github.com/aursu/minio/commit/efc84e725d4d997b9c6c8aaf02a7875fb283d925)).

The audit log took the claims of a request's `X-Amz-Security-Token` before authentication. One user's access key, sent with another user's STS token, was audited as the other user. An entry now records the claims of the credential authentication verified ([`e557dcf`](https://github.com/aursu/minio/commit/e557dcf58139a918675de488be8d938b163b7374)).

Details are in notes [208](https://github.com/aursu/minio/blob/master/fork/notes/208-response-header-overrides.md), [209](https://github.com/aursu/minio/blob/master/fork/notes/209-group-member-removal-authz.md), [212](https://github.com/aursu/minio/blob/master/fork/notes/212-put-signature-before-permission.md), [213](https://github.com/aursu/minio/blob/master/fork/notes/213-audit-verified-claims.md), [215](https://github.com/aursu/minio/blob/master/fork/notes/215-dir-suffix-key-refused.md) and [232](https://github.com/aursu/minio/blob/master/fork/notes/232-openid-purge-groups-duration.md).
