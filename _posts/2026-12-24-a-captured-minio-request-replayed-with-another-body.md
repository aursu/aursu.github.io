---
layout: post
title: "A Captured MinIO Request Replayed With Another Body"
date: 2026-12-24 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A Signature V4 request signs the hash of its body, but MinIO compared that
  hash only when a handler read the body to its end, and most stopped at the
  end of their XML. A captured request could be replayed with another body.
  The fix in aursu.20, and the HTTP/2 case my own note got wrong.
---

A request signed with [Signature V4](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html) in its `Authorization` header carries the SHA-256 of its body in `x-amz-content-sha256`, and the signature covers that value. So whoever captures such a request can send it again within its 15-minute window, but only with the same body. That is the assumption aursu.20, released on 24 December, had to restore.

## When the hash was compared

MinIO wraps the body of a signed request in a reader that hashes what passes through and compares the sum with the signed one when the body reaches end of file. Most handlers parse their body with an XML or JSON decoder. A decoder stops at the end of its document and never asks for end of file, so the comparison never ran. Two handlers, DeleteObjects and PutObjectTagging, read the body before they checked the signature at all.

So a captured request could be replayed with another body of the same length, or with another document followed by whitespace. Measured on aursu.19, 39 of 48 replays took effect:

- a retention signed as GOVERNANCE was stored as COMPLIANCE, which nobody can undo before its date;
- a lifecycle configuration became a rule that expires every object;
- a DeleteObjects deleted another key;
- a CompleteMultipartUpload assembled the object from other parts;
- the other bucket and object configuration calls took their replacement documents too.

The same held for Signature V2 and for presigned V4 URLs that sign a `Content-MD5`. The code is upstream's.

## One helper at the handler

Since [`2c5aa4d`](https://github.com/aursu/minio/commit/2c5aa4dbb8e1a30273eeb56c8439226e8b037341) every handler that parses a body first reads it whole, within its limit, through one helper. Reading to the end lets the hash reader compare, so a body the signature does not cover is refused before the handler acts. A body over the limit is refused, no longer cut. DeleteObjects and PutObjectTagging now authenticate before they read, and Signature V2 checks a signed `Content-MD5` as V4 does.

The review that found the two body-first handlers named only those two. Reordering them would have left retention, lifecycle and the others open, so the fix covers every handler that did not read to the end.

I weighed three other places for the check. Buffering every signed body in the authentication layer would cover new handlers by default, but it needs one limit for all of them, loads the body before authorization, and has to know which routes stream object data. Comparing on `Close` comes after the handler has acted. Making each parser read to its end means changes in half a dozen packages, some shared with other callers. One helper at the handler is one rule in one place.

Presigned V4 URLs carry `UNSIGNED-PAYLOAD`. Without a signed `Content-MD5` they never covered their body and still do not.

## What my note got wrong

My note on the fix listed the bucket policy handler among those that already read to the end. It read exactly `Content-Length` bytes through a limited reader, which stops when its count is spent.

Over HTTP/1.1 that made no difference: Go's server returns end of file together with the last bytes, so the hash was compared anyway. Over HTTP/2 end of file comes in a separate read, which the limited reader never made. The review before the tag ran it over TLS with HTTP/2. A bucket policy request signed for `s3:GetBucketLocation` stored one that gave anonymous users `s3:GetObject`. `mc admin policy create` signed for the same stored `admin:*` and `s3:*`. Both handlers now use the same helper ([`b9bc25f`](https://github.com/aursu/minio/commit/b9bc25f2d4b07f636be327fb33807d47adccd970)).

"Read to the end" and "read `Content-Length` bytes" look the same in a test over HTTP/1.1. They differ only over HTTP/2, which the fix's tests did not run.

Details are in notes [205](https://github.com/aursu/minio/blob/master/fork/notes/205-request-body-signature.md) and [239](https://github.com/aursu/minio/blob/master/fork/notes/239-policy-body-hash-http2.md).
