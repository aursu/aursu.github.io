---
layout: post
title: "What a Signed MinIO Request Could Still Change"
date: 2026-12-18 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  After MinIO started refusing unsigned x-amz-* headers, a signed request
  could still be bent three ways: with MinIO's own x-minio-* headers, with a
  signed header sent twice, and with a POST upload that read its options from
  outside the signed form.
---

aursu.17 refused any `x-amz-*` header a V4 signature does not cover: the [presigned upload hole](/minio-fork/2026/12/17/a-presigned-upload-url-that-could-copy-any-object.html). Reviewing that fix turned up three more ways to make a signed request do something its signer never signed. All three are fixed in aursu.18, released on 18 December, in the same commit as the [Signature V2 fix](/minio-fork/2026/12/18/any-minio-user-could-act-as-root-through-a-presigned-v2-url.html).

## MinIO's own headers

MinIO reads a family of headers of its own, `x-minio-*`, and they change what a request does as much as the `x-amz-*` ones. They were not part of the new check.

An unsigned `x-minio-force-delete` turned a presigned `DELETE` of `dir` into the removal of everything under `dir/`, when the signer was allowed to force-delete. An unsigned `x-minio-source-etag` or `x-minio-source-mtime` set the ETag or the modification time of the object a presigned `PUT` stored. Those two headers are meant for replication, which copies an object with its original ETag and time.

## A header sent twice

When a header appears twice, the [V4 signature](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html) covers its values joined with a comma. MinIO's handlers read the first value.

So a request signed with `x-amz-copy-source: /bucket/report,final.txt` could be sent with two headers, `/bucket/report` and `final.txt`. The signature still matched, and the server copied `report`. A signed `x-amz-meta-minio-snowball-prefix: in,box`, the setting that tells an archive upload where to extract, extracted under `in/`. The test for this sends both cases with a header signature, a presigned V4 URL and a presigned V2 URL: before the fix all six returned 200.

## The fix for headers

The check that refuses unsigned headers now also refuses ([`ce366f3`](https://github.com/aursu/minio/commit/ce366f3d17da34bad27129fb077c32b8b153abd2)):

- an unsigned client `x-minio-*` header. `X-Minio-Internal-*` is exempt: the server sets those itself, and refuses them from a client elsewhere;
- any `x-amz-*` or `x-minio-*` header with more than one value, signed or not.

Three kinds of header may still repeat, because the server reads all their values: `x-amz-trailer`, `x-amz-object-attributes` and user metadata (`x-amz-meta-*`, `x-minio-meta-*`).

I did not keep a list of dangerous `x-minio-*` headers. Such a list goes stale with the next header someone adds. Refusing repeats of signed headers only would have looked tidier, but the split-value attack uses a signed header, and an unsigned repeat is already refused by its name.

## A POST that read the URL

A browser upload with a POST policy signs the form, not the URL or the HTTP headers. MinIO's POST handler built its options with the same function as `PUT`, which reads `versionId` from the query and the `x-minio-source-*` headers.

The holder of a valid form could add `?versionId=` with the ID of an existing version of the form's key. The upload replaced that version in place and dropped its retention, under COMPLIANCE mode too. The POST handler never looked at the version it was replacing. The headers set the stored ETag and time, as above.

Two smaller places read the wrong source as well. The conditions of the signer's IAM policy saw `versionId` and the listing parameters from the query. The check that refuses two kinds of encryption in one request read the HTTP headers, so a form naming both SSE-C and SSE-S3 was accepted.

A POST upload now takes its options from the form only, and writes a new version. I did not pass the form fields where the headers used to go: fields such as `x-minio-source-mtime`, ignored until then, would have started to work. I did not add the lock check `PUT` has for a named version either. The form's signer never allowed choosing a version, locked or not.

## What clients see

A client that sends an `x-minio-*` header next to a presigned URL without signing it, such as `x-minio-extract`, now gets 400. So does one that sends an `x-amz-*` header twice. [minio-go](https://github.com/minio/minio-go) and botocore sign the headers they send; the one header minio-go repeats, `x-amz-trailer`, is among the three allowed.

Details are in notes [177](https://github.com/aursu/minio/blob/master/fork/notes/177-unsigned-minio-and-repeated-headers.md) and [178](https://github.com/aursu/minio/blob/master/fork/notes/178-post-policy-form-only.md).
