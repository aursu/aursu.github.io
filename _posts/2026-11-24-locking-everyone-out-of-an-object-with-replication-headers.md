---
layout: post
title: "Locking Everyone Out of an Object With a Few Replication Headers"
date: 2026-11-24 16:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Headers meant for replication between MinIO sites were accepted from any
  upload. A user allowed to write could store an object as encrypted with a
  key that does not exist, and nobody, root included, could read it again.
---

The next advisory on the list, [GHSA-3rh2-v3gr-35p9](https://github.com/advisories/GHSA-3rh2-v3gr-35p9) (CVE-2026-34204, rated high), is not about reading other people's data. It asks something different: can a user who may only write to a bucket make an object unreadable for everyone else, root included?

## Internal metadata from outside

When MinIO replicates an encrypted object to another site, it cannot send the plain data and re-encrypt it there. It sends the encrypted bytes and, in headers named `X-Minio-Replication-Server-Side-Encryption-*`, the sealed key, the seal algorithm and the IV. The receiving server stores them as the object's internal encryption metadata. Upstream added this in 2024 to replicate SSE-C objects, in [`468a9fae8`](https://github.com/minio/minio/commit/468a9fae83e965ecefa1c1fdc2fc57b84ece95b0).

The function that turns request headers into object metadata mapped these headers for every request. It did not check that the request was replication. So anyone with `s3:PutObject` could send random bytes as the sealed key and IV. The server would store the object as SSE-encrypted with a key that never existed, and from then on refuse it to every reader. Completing a multipart upload had the same gap for the object's real size and the SSE-C checksum.

## What the server answered

I checked it with two servers and a user that had only `s3:PutObject` and `s3:GetObject`:

| | first release, `aursu.1` | with the fix |
|---|---|---|
| upload with forged headers | 200 | 200 |
| root reads it back | refused: "stored using a form of Server Side Encryption" | reads it |
| real bucket replication, small and 20 MiB multipart | replicated, checksums equal | replicated, checksums equal |

The second row is the denial of service. The first row stays 200 after the fix on purpose: the headers are dropped, and a client that sends them by mistake does not break. The third row was the condition for taking any fix at all: replication itself must keep working.

## The fix that covered every path

The only official fix was again in closed-source AIStor, and again three public forks had one. All three stopped the mapping on a plain upload. Only one of them, [relvo-labs/granary](https://github.com/relvo-labs/granary)'s [`be6063e88`](https://github.com/relvo-labs/granary/commit/be6063e8819fe00f130ff75b999720df17668548), also closed the gap in completing a multipart upload; the other two left it open. Its tests also proved the other half: on the unfixed code, every unauthorized case failed and every authorized replication case passed, so the tests did not simply forbid the headers.

I cherry-picked it, author kept, as [`092c4f8f0`](https://github.com/aursu/minio/commit/092c4f8f0de8e36602ff872cf41a235bb6650c2e). Now the encryption metadata is taken only from a request that is marked as replication, says it comes from a replication source, and passes the `s3:ReplicateObject` permission check. A server-side copy never takes these headers at all; replication of metadata changes goes through such a copy and never sends them, so it loses nothing.

One gap next to it stayed open, and [the note](https://github.com/aursu/minio/blob/master/fork/notes/23-replication-sse-headers.md) says so: a caller without the replication permission could still start a multipart upload marked as a replica. That is status, not encryption metadata, and outside the advisory. It was closed later, in the release of December 11, where the replica status became something only the server sets.

The fix shipped in `aursu.2`, together with the next one, which needed only a single compressed object to bring a server down: [S3 Select and a line without an end](/minio-fork/2026/11/24/one-compressed-object-one-sql-query-and-a-server-out-of-memory.html).
