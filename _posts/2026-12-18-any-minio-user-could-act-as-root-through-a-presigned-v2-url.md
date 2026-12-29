---
layout: post
title: "Any MinIO User Could Act as Root Through a Presigned V2 URL"
date: 2026-12-18 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO checked a presigned Signature V2 URL with one access key and ran it as
  another. A user without any policy could sign a URL with their own key, put
  root's key in front, and act as root. The same gap let the holder of any V2
  URL change what it allowed.
---

The review of the [presigned upload fix](/minio-fork/2026/12/17/a-presigned-upload-url-that-could-copy-any-object.html) went on to the older signature scheme in the same code. What it found there was worse than the hole it started from. aursu.18, released on 18 December, fixes it.

## Two readers of one query

[Signature V2](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RESTAuthentication.html) is the scheme AWS S3 used before V4. A presigned V2 URL carries three query parameters: `AWSAccessKeyId`, `Expires` and `Signature`. The signature is an HMAC-SHA1 over the method, `Content-MD5`, `Content-Type`, the expiry, the `x-amz-*` headers and the path with a fixed list of subresources such as `versionId` or `uploadId`.

MinIO read that query twice. The verifier split the raw query itself, unescaped each parameter and kept the *last* value of a repeated name. The code that decided who the caller was used Go's `r.Form.Get`, which returns the *first*.

So a user without any policy signed a URL with their own key, then put `AWSAccessKeyId=<root's access key>` in front of the query. The verifier checked the user's signature with the user's key and found it valid. The identity check took root's key from the first parameter, and the request ran as root, past every policy. Only the name of root's access key was needed, not its secret. An access key is an identifier: it shows up in logs, in configuration and in every request its owner signs. Any other user's key worked the same way.

Measured on aursu.17: a user with no policy read a private object and listed every bucket. The verifier dates from 2016 and is the same in upstream MinIO, which is archived. No CVE record for it is known to me.

## What the holder of a URL could change

The same mismatch let the holder of any presigned V2 URL make it do more than its signer allowed:

- read another version than the signed `versionId`, by repeating the name or hiding the signed one in an escaped value (`x=1%26versionId%3D...`);
- store `x-amz-meta-*`, tags, storage class or `Content-Type` sent as query parameters, which V2 does not sign there;
- add an `x-minio-force-delete` header, which V2 does not sign either, and turn the deletion of one object into the removal of everything under its name;
- add `&replication=`, a subresource missing from the signed list, and turn the deletion of a bucket into the deletion of its replication configuration;
- add a second `Content-Type` header: V2 signs the first value, and the server stored both joined with a comma.

## The fix

After the signature matches, the verifier now refuses a request whose parts it did not check ([`ce366f3`](https://github.com/aursu/minio/commit/ce366f3d17da34bad27129fb077c32b8b153abd2)):

- an `AWSAccessKeyId`, `Signature` or `Expires` that, read the way the handlers read it, is not the one value checked;
- signed subresources that differ between the two ways of reading the query;
- any client `x-minio-*` header;
- an `x-amz-*`, `x-minio-*` or `Content-Type` query parameter, unless the same header with the same value is signed. [botocore](https://github.com/boto/botocore), behind boto3 and the AWS CLI, repeats signed headers in the query this way, and kept working in a check with boto3 1.35.99;
- a parameter that selects an API V2 does not sign, such as `lambdaArn`: that needs V4;
- a second `Content-Type` value.

I rejected two smaller fixes. Refusing repeated names misses the escaped forms. Handing the checked key to the handlers fixes the identity and leaves `versionId` and the rest open.

V2 still signs less than V4. `Cache-Control`, `Content-Disposition` and a few other headers stay unsigned, and the listing parameters are not part of the signature at all.

## V2 on its way out

The same refusals reached V2 in the `Authorization` header two days later, in aursu.19 ([`5f8688c`](https://github.com/aursu/minio/commit/5f8688c84ac5f6fd9ed6b6c62c98a91ade610e49)). There a request captured once could be replayed for 15 minutes: one signed `PUT` of a bucket, replayed on `?object-lock`, set its default retention to COMPLIANCE for 100 years. aursu.20 added `api signature_v2=off` ([`5540254`](https://github.com/aursu/minio/commit/55402541bec72b3eeff8800e70aee216aed5f58f)), which refuses V2 on every path, as AWS does. The next release makes `off` the default.

Details are in notes [179](https://github.com/aursu/minio/blob/master/fork/notes/179-presigned-v2-unsigned-parts.md) and [188](https://github.com/aursu/minio/blob/master/fork/notes/188-v2-header-unsigned-parts.md).
