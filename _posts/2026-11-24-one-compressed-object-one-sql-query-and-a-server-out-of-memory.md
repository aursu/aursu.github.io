---
layout: post
title: "One Compressed Object, One SQL Query, and a Server Out of Memory"
date: 2026-11-24 20:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  S3 Select completed each block of its input up to the next newline with
  no limit. A 3 MB GZIP object without a newline became a 3 GiB allocation.
  Bounding it took one design choice, and the follow-up found an older bug:
  a corrupt compressed object could answer as complete.
---

[S3 Select](https://docs.aws.amazon.com/AmazonS3/latest/userguide/selecting-content-from-objects.html) runs a small SQL query over a CSV or JSON object on the server and returns only the matching records. [GHSA-h749-fxx7-pwpg](https://github.com/advisories/GHSA-h749-fxx7-pwpg) (CVE-2026-39414, rated high) asks what one such query can cost the server.

## A line that never ends

MinIO reads the object in blocks of 128 KiB. A block rarely ends on a record boundary, so the reader completes it up to the next newline with Go's `bufio.Reader.ReadBytes('\n')`. That call has no limit. If there is no newline, it reads the whole rest of the object into one allocation.

A compressed object makes this cheap. A 3 MB GZIP file inflates to 3 GiB of bytes without a newline, and the server tries to hold all of it. Any user allowed to upload and read an object can do it. The code dates from 2018.

The advisory names the CSV reader. The two JSON Lines readers had the same loop, including the one built on [simdjson-go](https://github.com/minio/simdjson-go), which most server CPUs use.

## Proof, with a memory limit

I ran the server with a 2 GiB memory limit and a user with only upload and read permissions:

| query | first release, `aursu.1` | with the fix |
|---|---|---|
| normal CSV and JSON Lines, a 1,000,000-byte line | correct results | correct results |
| CSV, 3 MB GZIP without a newline | **killed, out of memory** | error, peak memory unchanged |
| JSON Lines, the same object | **killed, out of memory** | error, peak memory unchanged |

## Where to put the limit

S3 Select already allows a record of at most 1 MiB, so that is the bound. The three public fixes differed in the simdjson path. [pgsty/silo](https://github.com/pgsty/silo) removed simdjson for JSON Lines, so every query of that kind runs on the slower reader. jarvit's patch left both JSON Lines readers unbounded. [relvo-labs/granary](https://github.com/relvo-labs/granary) bounded all three readers and kept simdjson: it wraps the input in a reader that stops a line at the limit before the parser sees it, without changing the third-party parser. I cherry-picked its three commits, starting with [`0b678d46a`](https://github.com/aursu/minio/commit/0b678d46a414e8b0939ca30821d7108562949f04).

## The follow-up found two older bugs

The cherry-pick left the bounded loop and its error in several copies, and every error in the middle of a result stream reported as `InternalError`. Cleaning that up into one package turned up two defects older than the advisory:

- **Records lost before an error.** Up to 99 records already produced were dropped when an error followed them.
- **A corrupt GZIP object answered as complete.** On one of the JSON Lines readers, a read error on the last block, a GZIP checksum mismatch for example, was overwritten by the parser's "no error". The query ended as if the object were whole.

I fixed both in [`d03bbb0af`](https://github.com/aursu/minio/commit/d03bbb0af046bb29b77d09c6738f15f5bb6becd7), together with an ordering fix cherry-picked from pgsty, [`25caedade`](https://github.com/aursu/minio/commit/25caedadee6fcc2eb22fa4924cfb5eaec277bd0c). Clients now see an error's own code, such as `OverMaxRecordSize`, and the records before it. Benchmarks of the three versions, run interleaved, showed no difference beyond the usual 1–2% spread: the line limit costs nothing measurable.

Both changes shipped in `aursu.2`. The fork comparison is in [note 24](https://github.com/aursu/minio/blob/master/fork/notes/24-s3select-line-limit.md), the follow-up and its benchmarks in [note 25](https://github.com/aursu/minio/blob/master/fork/notes/25-s3select-line-limit-refactor.md). The same release also changed whose address MinIO believes a request comes from, which is the next story.
