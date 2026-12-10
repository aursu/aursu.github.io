---
layout: post
title: "Can Old and New MinIO Nodes Read Each Other's Compressed Data?"
date: 2026-11-21 16:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A compression library update closed one panic in MinIO, but the same library
  writes MinIO's compressed objects to disk. Before taking it, I checked that a
  cluster in the middle of an upgrade can read its own data in both directions,
  and found a default that changed on the admin API.
---

The fix itself was small. [`klauspost/compress`](https://github.com/klauspost/compress) 1.20.2 closes a panic on crafted input in the entropy coders that its zstd uses, and the [MinIO](https://github.com/minio/minio) server reached that code from the zstd encoder on its admin update path ([#27](https://github.com/aursu/minio/pull/27)). It was the first fixed version and the one the console already required. One line in `go.mod`, two in `go.sum`.

But this library is not on a side path. MinIO compresses objects on disk with its [S2](https://github.com/klauspost/compress/tree/master/s2) format, streams directory listings through it, and uses zstd in the data usage cache and between nodes. Version 1.20.0 also added new assembly encoders for arm64. And a cluster is upgraded node by node: for a while, old and new nodes read data that the other version wrote.

## Write with one version, read with the other

So I wrote a throwaway program and built it twice, once against 1.18.0 and once against 1.20.2. Each build wrote data, and each build read the other's. The cases followed what MinIO actually does:

- S2 streams with the writer options MinIO uses: default, better compression, padding for encrypted objects, and the block size and concurrency of the listing streams;
- ranged reads through the S2 index, for inputs above the 8 MiB at which MinIO starts writing one, started in the middle of the stream as MinIO does;
- zstd one-shot encoding and decoding;
- random and text inputs from 0 bytes to 11 MiB.

| Written by | Read by | Checks passed |
|---|---|---|
| 1.18.0 | 1.18.0 | 68 of 68 |
| 1.18.0 | 1.20.2 | 68 of 68 |
| 1.20.2 | 1.18.0 | 68 of 68 |
| 1.20.2 | 1.20.2 | 68 of 68 |

On linux/amd64 the two encoders even produced identical output for this sample. What I could not check is arm64, where the encoder actually changed: the test host has no arm64 emulation. The note on this update says so.

## The default that changed on the admin API

Reading the library's changes for anything that alters behaviour turned up something the compatibility test would never have caught. Since 1.18.4, the library's HTTP compression wrapper also offers zstd, **enables it by default and prefers it over gzip** when a client accepts both. MinIO wraps its admin and KMS APIs with that wrapper and no zstd option, so it inherits the new default.

Who would see it? Not [`mc`](https://github.com/aursu/mc) or the console: their admin client library turns compression off in its HTTP transport, so they send no `Accept-Encoding` and get plain responses, exactly as before. A client that does advertise zstd, such as a `curl --compressed` built with zstd support, now gets zstd instead of gzip. It asked for it, so it can read it.

I left the new default in place. Turning it off is two lines of server code, `gzhttp.EnableZstd(false)` in both routers, and that is a server code change inside a dependency update. It stays available if some client turns out to advertise zstd and then mishandle it.

All the cases, the packages MinIO uses from the library, and the reasons for not taking a newer patch release are in [the note on the compress update](https://github.com/aursu/minio/blob/master/fork/notes/07-klauspost-compress.md).

The next group of libraries, gRPC and OpenTelemetry, was where the fork's two vulnerability checks stopped agreeing.
