---
layout: post
title: "One MinIO Request That Could Exhaust a Node's Memory"
date: 2026-12-24 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A streaming upload that broke off in its trailer sent MinIO's reader into a
  loop that filled memory until the node died. An anonymous batch delete made
  each connection hold 200 MB. Two denial-of-service fixes in aursu.20, and
  the follow-up that closed the second one.
---

aursu.20, released on 24 December, fixes two ways for one client to take a MinIO node down by memory. Both came out of independent reviews of the fork before its releases, and both are in code the fork inherited from upstream.

## A trailer that never ended

S3 clients can upload an object in chunks, each with its own length line, and send checksums after the data in a trailer: header lines such as `x-amz-checksum-crc32:...`, each ended by CR LF. An SDK uses it to send a checksum it computes while the data goes out.

MinIO's chunked readers, signed and unsigned, read the trailer one byte at a time, as in this excerpt from aursu.19:

```go
for {
    v, err := cr.reader.ReadByte()
    if err != nil {
        if err == io.EOF {
            return io.ErrUnexpectedEOF
        }
    }
    if v != '\r' {
        valueBuffer.WriteByte(v)
        continue
    }
```

When a read failed, they checked only for end of file. Any other error was dropped: the loop wrote the zero byte it got into a buffer without a limit and read again. Go's buffered reader clears the error it has reported, so the next read went back to the dead connection, failed again, and the loop went on.

Measured on aursu.19: one signed upload that sent the final `0` chunk, then a trailer without a line end, and then reset the connection, drove the server to 100% CPU and 16 GiB of memory in 40 seconds. It kept going after the client was gone. A connection that stalled instead of resetting reached 23 GiB. Any user allowed to write could do this, and so could anyone at all where a bucket allows anonymous writes.

Since [`5f5d277`](https://github.com/aursu/minio/commit/5f5d2777423e6affa97594a1cb8204a9e6e16147) any read error ends the request, and a trailer line over 4 KiB is refused. That bound is the one chunk length lines already had: the trailer is one more header line of the same encoding, and no checksum or signature line comes near it. On the same test stand both attacks now leave the server at 0% CPU and 170 MiB.

I did not bound the buffer alone. The loop would still have spun on a failing connection up to the bound, once per request, and hidden the error.

## 200 MB for a request that could delete nothing

[DeleteObjects](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjects.html) takes an XML list of up to 1,000 keys. MinIO reads the whole body before it answers a caller who may not delete anything: the per-object checks decide, and the signature check needs the whole body to compare its hash. The limit on that body was 204.8 MB, left over from lists of 100,000 keys. Parsing needed two to three times that again.

A review before the aursu.20 tag tried it: four anonymous connections killed a server limited to 1 GiB of memory before any of them had an answer, on aursu.19 and on the release candidate alike.

The limit is now 6.4 MB ([`b9bc25f`](https://github.com/aursu/minio/commit/b9bc25f2d4b07f636be327fb33807d47adccd970)): 1,000 keys of 1,024 bytes, every byte written as the longest XML escape, `&quot;`, plus room for markup and a version ID. Nothing larger was ever a valid request.

That made the attack about thirty times more expensive, not impossible. Many connections at once still cost 6.4 MB each. Refusing anonymous callers before the read would have changed the errors S3 clients see, since a refused key is reported per object inside a 200, so I took the smaller change first and decided the rest separately.

That decision went into aursu.21 ([`4e889ba`](https://github.com/aursu/minio/commit/4e889ba88587ed991908a68ef948c28893546943)). A DeleteObjects whose authentication fails, or an anonymous one on a bucket whose policy allows no anonymous delete at all, now gets one 403 before its body is read. A caller allowed to delete some keys still gets an answer per object.

Details are in notes [204](https://github.com/aursu/minio/blob/master/fork/notes/204-trailer-read-errors.md), [238](https://github.com/aursu/minio/blob/master/fork/notes/238-delete-objects-body-bound.md) and [243](https://github.com/aursu/minio/blob/master/fork/notes/243-delete-objects-refused-unread.md).
