---
layout: post
title: "Range Reads That Failed at Every Megabyte"
date: 2026-11-26 14:00:00 +0100
series: minio-fork
categories: minio compression
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A compatibility check for a compression library update found two failed
  reads. They failed on the released server too: range reads of compressed,
  encrypted objects that started on a 1 MiB boundary returned no data. The fix
  was one condition.
---

`klauspost/compress` is the library behind MinIO's on-disk object compression, so updating it from 1.20.2 to 1.20.5 got the same check as [the 1.20 upgrade](/minio-fork/2026/11/21/can-old-and-new-minio-nodes-read-each-others-compressed-data.html): old and new servers write objects and read each other's, whole and in ranges. Almost everything passed. Two reads did not. A 30 MiB object of one repeated line, in a bucket with server-side encryption, read from offset 8388608 and from 15728640, ended with `unexpected EOF`.

Before blaming the update, I ran the released server against its own objects. It failed at the same two offsets. Copies of the same data in an unencrypted bucket read fine, and so did the other offsets I tried. The update was innocent: this was a bug in released code.

## Three numbers for one range

A compressed and encrypted object has two layers. [S2](https://github.com/klauspost/compress/tree/master/s2) compresses the data and keeps an index entry for every 1 MiB of it, so a range read can start near the right place instead of at the beginning. The compressed stream is then encrypted in [packages of 64 KiB](https://github.com/minio/sio). A range read turns its offset into three numbers: whole encrypted packages to skip on disk, bytes to skip inside the first decrypted package, and bytes to skip after decompression.

The decompressor needs to know whether it starts at the beginning of the stream, where S2 writes a stream identifier, or in the middle, where there is none. MinIO told it "middle" only when the first or the third number was above zero. My object compressed so well that 30 MiB fit in a few kilobytes. Every 1 MiB index entry then fell inside the first encrypted package: no package to skip, nothing to skip after decompression, only a skip inside the package. The decompressor started in the middle of the stream and waited for an identifier that only the start has. The server answered 206 and sent nothing.

That explains the pattern. A range starting one byte after a boundary takes the third skip and works. A whole-object read starts at the beginning and works. A range starting exactly on a 1 MiB boundary fails, and downloaders that fetch in aligned chunks, often 8 MiB, request exactly those offsets. Logs, CSV with repeated values and plain text compress this well.

## One condition

The fix ([`d3e89b59b`](https://github.com/aursu/minio/commit/d3e89b59b5cb5285d0b94f4169709224ded2f315)) counts the skip inside the package too: the decompressor expects a stream identifier only when all three numbers are zero. The condition dates from 2022, when the compressed index [was added](https://github.com/aursu/minio/commit/911a17b1499f1571ecb6e7fbad92e5345e2327d3). Only reading changes, so objects already written read correctly after the update. Nothing has to be rewritten.

The check on the published image, with the setup that found it (four drives, bucket default SSE-S3, compression of `.txt`, reads with `mc cat --offset`):

| offset | `aursu.3` | `aursu.4` |
|---|---|---|
| 0, 1048577, 8388609 | ok | ok |
| 1048576, 2097152, 8388608, 15728640 | `unexpected EOF` | ok |
| 16777216, single PUT | `unexpected EOF` | ok |
| 16777216, multipart, start of part 2 | ok | ok |
| the same object without encryption | ok | ok |

The multipart row works because a new part starts a new compressed stream, identifier included.

A new test writes 10 MiB through the PUT handler in all eight layer configurations (plain, compressed, encrypted, both, with and without versioning, on one drive and on erasure) and reads ranges around the index entries. On the old code only the compressed-and-encrypted runs fail, at 1, 2 and 8 MiB.

Afterwards I compared the public forks. [pgsty/silo](https://github.com/pgsty/silo) had made the same one-line change in [`7c0a99284`](https://github.com/pgsty/silo/commit/7c0a99284f312a683ad6810c5dccd459232471ef); there is no other sensible fix. relvo-labs/granary had not touched this code. The fix shipped the same day in `aursu.4`. Details in [note 37](https://github.com/aursu/minio/blob/master/fork/notes/37-compressed-encrypted-range.md).
