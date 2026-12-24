---
layout: post
title: "Writing to a Bucket With Nothing but an Access Key ID"
date: 2026-11-24 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  An upload mode whose body is unsigned let MinIO skip the signature of the
  request itself. An access key ID in the query string was enough to write
  objects as its owner, and the bulk-extract path took any signature while
  failing for honest clients.
---

An S3 access key has two halves. The access key ID is not a secret: it travels in every request and shows up in logs. The secret key signs the request. Two advisories against the code the fork started from, [GHSA-hv4r-mvr4-25vw](https://github.com/advisories/GHSA-hv4r-mvr4-25vw) (CVE-2026-41145) and [GHSA-9c4q-hq6p-c237](https://github.com/advisories/GHSA-9c4q-hq6p-c237) (CVE-2026-40344), both rated high, come down to one question: could someone write into a bucket with only the first half?

## An unsigned body, read as an unsigned request

Signature Version 4 has an upload mode called `STREAMING-UNSIGNED-PAYLOAD-TRAILER`. The body is sent in chunks without a signature, and a checksum follows at the end, in a trailer. Only the payload is unsigned; the request itself must still carry a valid signature. Upstream added the mode in 2023 with [`76913a9fd`](https://github.com/minio/minio/commit/76913a9fd5c6e5c2dbd4e8c7faf56ed9e9e24091).

In the last upstream code, the PUT handler starts the reader for this mode like this:

```go
rd, s3Err = newUnsignedV4ChunkedReader(r, true, r.Header.Get(xhttp.Authorization) != "")
```

The last argument decides whether the signature is checked at all: only when an `Authorization` header is present. But the permission check takes the caller's identity either from that header or from the `X-Amz-Credential` query parameter of a presigned URL. A PUT that names an access key ID in the query string and carries no signature passes both: no header, so no signature check; a credential, so an identity with that key's permissions. The same held for uploading a part of a multipart upload.

The second advisory is the Snowball extract: a PUT of a tar archive that the server unpacks into the bucket. Its handler had no case for this auth mode, so any signature passed.

## Proof against the image

I ran it against the release image on a single node, with a client that knew only the root access key ID:

| Image | PUT, `X-Amz-Credential` only | Extract, zero signature | Signed `mc cp` |
|---|---|---|---|
| before the fix | **200, object written** | **200, entry written** | works |
| with the fix | 400 `InvalidRequest` | 403 `SignatureDoesNotMatch` | works |

The extract path had a twist of its own. A client that did sign its request correctly in this mode got "invalid tar header" from the unfixed server, because the handler never decoded the chunked body. The only requests that path served were the ones it should have refused.

## Where to close it

Again the advisories' only fix was in AIStor, and again three public forks had their own. They differ in where they check. Granary closes the hole where the server decides a request's auth type, in [`ea5efbdf5`](https://github.com/relvo-labs/granary/commit/ea5efbdf53b67c32d0ecc2697120c6d502c45c0f): any presigned or Signature V2 parameter in the query makes an unsigned-trailer request unknown, so no handler can take an identity from the query again. A malformed `Authorization` header is refused, not treated as anonymous, and the request has to be within the usual 15 minutes of the server's clock. [pgsty/silo](https://github.com/pgsty/silo) covered the last two only in two follow-up commits, seven months after its first fix.

I cherry-picked granary's commit and its two follow-ups, authors kept ([`3ff6da1e5`](https://github.com/aursu/minio/commit/3ff6da1e58bee988a255962102e5853fc2cc46ac), [`e57e7ec28`](https://github.com/aursu/minio/commit/e57e7ec28c411aeb16165b8d52100f13fcdf2c88), [`5a8760dc8`](https://github.com/aursu/minio/commit/5a8760dc8b6229762cebced57afb865d20bdeaec)). The last one keeps the reader's terminal error, which the extract needs: without it, archives over 4 KiB were written and then answered with an error. On the old code granary's tests failed in 123 of 202 cases; with the three commits, all pass. They run with every CI test run of the server package.

What a client sees now: a presigned unsigned-trailer upload is refused with 400. The AWS SDKs do not send those; their presigned uploads use `UNSIGNED-PAYLOAD`. A signed extract in this mode works for the first time, and a wrong trailer checksum fails it.

With [the fix from the previous post](/minio-fork/2026/11/24/the-client-secret-that-signed-admin-tokens.html), this was the first release, `aursu.1`. The comparison of the three forks is in [the note](https://github.com/aursu/minio/blob/master/fork/notes/20-unsigned-trailer-auth.md), and both advisories are on [the fork's security page](/minio-fork/security/).
