---
layout: post
title: "A Deny That Another Spelling Walked Past"
date: 2026-12-11 18:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's policies compared a value as the request spelled it, while the
  server acted on the value as it parsed it. A lower-case lock mode, a padded
  version ID or an identity-token claim walked past a Deny. The fix gives
  policies the parsed value.
---

After the [previous fix](/minio-fork/2026/12/11/a-request-that-chose-the-values-its-policy-checked.html), a request could no longer choose where a condition value came from. It could still choose how the value was spelled. On 14 December pgsty/silo published two fixes for Object Lock conditions, [`713d2a5`](https://github.com/pgsty/silo/commit/713d2a5c4fd66f4da9aea672e703f8b2f0197d7b) and [`2d36e62`](https://github.com/pgsty/silo/commit/2d36e624dda8e7ad343fa2c19ad5b5de34dc0671). I read them against my code, measured the same holes, and then looked for the rest of the class.

## Measured bypasses

Each case below is one user with full rights on its bucket and one `Deny`, measured on the fork before the fix:

| Deny | What got past it |
|---|---|
| lock mode `COMPLIANCE` | `compliance` or `Compliance`, on PUT, copy and multipart uploads: COMPLIANCE stored |
| legal hold `ON` | `on` or `On`: legal hold set |
| retention above 30 days | retention set by header on PUT, copy or multipart: 3650 days accepted |
| one version ID | the ID with a space before or after it, or in upper case: the version deleted |
| SSE-S3 (`AES256`) | `aes256`: AES256 stored |
| one KMS key | the same key named as `arn:aws:kms:<key>` |
| `UNSIGNED-PAYLOAD` | a presigned PUT that names no payload hash |

Two of these were worse than a spelling. A COMPLIANCE lock is one that even root cannot remove, so a user forbidden to set one could still set it. Bulk delete (`DeleteObjects`) never put an entry's version into the conditions at all, so a `Deny` on a version ID did not hold there even for the exact ID.

The last case came from OpenID. String claims of an identity token became condition values under their lower-case names. A token with claims named `x-amz-server-side-encryption`, `versionid` or `prefix` bypassed conditions on those keys: a claim could replace a server value, or stand in for a request header the request did not send.

## Why it happened

`getConditionValues` handed policies the request's text. The handlers act on parsed values: `parseRetMode` reads the lock mode in any case, a version is looked up by its 16 bytes, and anything but `aws:kms` asks for SSE-S3. Wherever the text and the parsed value differ, a `Deny` written for the parsed value misses the other spellings.

## The fix: the value the handler acts on

Since aursu.19, released on 20 December ([`c15664a`](https://github.com/aursu/minio/commit/c15664acd5077c8d8b48ed4994bdc9c27a7a75ba)), each condition value is the one the handler uses:

- lock mode and legal hold in upper case;
- the remaining retention days of a header date, counted as `PutObjectRetention` counts them, so a write that sets retention by header is checked for `s3:PutObjectRetention` too;
- the canonical version ID, also for each entry of a bulk delete;
- `AES256` for any SSE-S3 request, and the KMS key as both its ID and its ARN;
- the payload hash the signature check uses.

A claim no longer replaces a value, and no longer names a request value.

I rejected three other ways. Case-insensitive matching in the policy engine would not help: the engine does not know how the server parses a value, and version IDs, SSE values and payload hashes are not case questions. Refusing the spellings the handler accepts would break clients that work today. Giving claims only a `jwt:` prefix would break upstream policies that read claims under bare names.

The fix has limits a policy author can notice. A KMS key condition sees two values, so `ForAllValues` with only one name of the key no longer holds; plain `StringEquals` does. An OpenID `username` claim no longer replaces `aws:username`; `jwt:preferred_username` still works.

relvo-labs/granary (#143, #90) and chainguard-forks/minio ([`a268815`](https://github.com/chainguard-forks/minio/commit/a268815dcb39a2c7961d74b5774c688471eb8f2e)) fixed parts of this class too. No CVE record for any of it is known to me. Details are in note [194](https://github.com/aursu/minio/blob/master/fork/notes/194-policy-condition-handler-values.md).
