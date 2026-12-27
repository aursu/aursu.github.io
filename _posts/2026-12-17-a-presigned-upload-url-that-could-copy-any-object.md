---
layout: post
title: "A Presigned Upload URL That Could Copy Any Object"
date: 2026-12-17 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Whoever held a presigned MinIO upload URL could add one unsigned header and
  have the server copy any object the signer could read. Two CVEs, a public
  fix from September, and how my fork had the fix on a list and still missed
  it.
---

On 17 December a user reported a hole in aursu.16 that two published CVEs already described: [CVE-2026-97731](https://www.cve.org/CVERecord?id=CVE-2026-97731), published on 25 September, and [CVE-2026-122267](https://www.cve.org/CVERecord?id=CVE-2026-122267), published on 5 November. I fixed it the same day in aursu.17.

## One unsigned header

A Signature V4 request is valid only for the headers its signature lists. A presigned URL usually signs only `host`. An application hands such a URL to a browser so that it can upload one object to one key, without seeing the application's credentials.

MinIO checked the signed-header rule for `x-amz-meta-*` headers, and only on presigned URLs. Every other `x-amz-*` header went unchecked, on every signature path. A `PUT` that carries `x-amz-copy-source` is a CopyObject, whether or not that header was signed. With `uploadId` and `partNumber` it is an UploadPartCopy. The copy source is authorized with the request's credentials, which means the key that signed the URL.

So the holder of an upload URL for one key could add `x-amz-copy-source` and have the server copy into that key any object the application's key could read, from any bucket, and then read it back. The live run on aursu.16 copied another user's object and an object from another bucket. A request signed in its `Authorization` header and captured once could be replayed the same way within its 15 minutes. That includes an application that signs a request on its server and lets the browser send it.

The route dates from 2019. Upstream MinIO is archived and has no fix.

## The fix

Any `x-amz-*` header the signature does not cover is now refused with 400 `AccessDenied` ("There were headers present in the request which were not signed"), as AWS S3 refuses it ([`7cc59f7`](https://github.com/aursu/minio/commit/7cc59f7e33fb6a709a1ef54ef8929221504e87b4)). The check runs on all three V4 paths: presigned URLs, header signatures and streaming uploads.

It covers every `x-amz-*` header, not just the copy source. Headers added the same way could also change tagging, the metadata directive, object lock, encryption, storage class or the copy range of a signed request. The one exception is `x-amz-content-sha256`, whose value is already part of the signature as the payload hash.

minio-go, which `mc`, the console and the Operator use, and botocore, behind boto3 and the AWS CLI, sign every `x-amz-*` header they send, so they are not affected. A proxy or CDN that adds such a header after the client signed is affected: CloudFront adds `X-Amz-Cf-Id`, and every such request now fails until the proxy removes it. Objects already copied through the hole stay where they were copied. The release text says how to find such copies in access or audit logs.

## How I missed it

This is the uncomfortable part. On 23 November, while fixing another signature CVE, I listed granary's fix [`2b69e2c`](https://github.com/relvo-labs/granary/commit/2b69e2cd73c169f02865c946b6d7cb5db0284fda), "reject unsigned x-amz headers", as a candidate for a later change. Its source, pgsty's [`1233254`](https://github.com/pgsty/silo/commit/1233254309b15571f101b2b26d531951ceaeef1e) of 10 September, names the CopyObject consequence in its title. Chainguard's fork fixed it in RELEASE.2026-09-22.

The candidate was rated too low and never reached the backlog, so no release plan carried it. And after 24 November nobody watched the other forks. The fix was public, the CVEs were public, and the fork had a pointer to the fix. What it lacked was a verdict.

Since aursu.18, every release checklist fetches the three forks and gives each new security commit a verdict: fixed here, not affected, or a priority. A public fix for code the fork runs is top priority, whoever can trigger it. A later step added the CVE feeds. The [triage before aursu.19](/minio-fork/2026/12/11/finding-bugs-in-my-fork-through-other-peoples-fixes.html) was that rule applied to everything left unread.

The review of this fix found more holes in the same code: other headers a signature did not cover, and a presigned Signature V2 URL that let any user act as root. Those are the next post. Details are in note [175](https://github.com/aursu/minio/blob/master/fork/notes/175-unsigned-amz-headers.md).
