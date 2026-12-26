---
layout: post
title: "Gigabytes Reserved on the Word of a Header"
date: 2026-12-04 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's nodes talk to each other in MessagePack, and the generated decoders
  allocated whatever size a header claimed. A message of a few dozen bytes
  could kill a node. Fixing it meant forking the code generator, and then
  winning back the speed it cost.
---

MinIO's nodes exchange metadata, lock requests and storage calls in [MessagePack](https://github.com/msgpack/msgpack/blob/master/spec.md), decoded by code that [tinylib/msgp](https://github.com/tinylib/msgp) generates. Every array, map, string and binary value starts with a header that states its size, up to 2<sup>32</sup>−1. That size is the sender's claim, read before any of the data. The generated decoders made slices and maps of the claimed size, and the stream reader allocated string buffers of it. So a few dozen bytes could ask for gigabytes.

Only a holder of the internode token can send such a message: any node, or anyone with the root credentials. A compromised or faulty node can also answer a call with one, and plain-HTTP traffic between nodes can be altered in transit. I measured real message types, one decode per process, under a 2 GiB memory limit:

| message of a few dozen bytes | before | with the fix |
|---|---|---|
| metadata write, its metadata map claims 2<sup>32</sup>−1 entries | **killed**, 2020 MiB | error, 72 MiB |
| file versions list claims 2<sup>32</sup>−1 | **killed** | error, 72–73 MiB |
| one string claiming 4 GiB | error, 78 MiB | error, 72 MiB |
| the same string four times in a row | **killed** | error, 74 MiB |
| a field name claiming 4 GiB, four times | **killed** | error, 73 MiB |

The rows with strings surprised me. A single 4 GiB claim did no harm, because a fresh buffer is only address space. But Go zeroes memory whenever it reuses it, so the second request touched all of it, and four in a row killed the process.

## Why fork the generator

msgp already has limits: a `limit=N` tag per field and a directive per file. I rejected them. The limit is checked on encoding too, so a legitimate message above it is refused by its own sender. Every one of 37 files would need correct numbers for versions, parts, delete batches and listings, and a wrong number shows up only on large real data. A file added later would be unprotected until someone remembered the directive. And the limits do not cover strings at all. The reader's own maximum settings are off by default and do nothing for in-memory decoding.

So I forked msgp and changed what the decoders reserve, not what they accept ([`3956df6bb`](https://github.com/aursu/msgp/commit/3956df6bba838a1e7f5f7deb9a0bbfbedeeea3d9)). A new slice starts with at most 1024 elements and doubles as elements actually decode, never beyond the claim. A map gets a size hint of at most 1024. In-memory decoding refuses a header that claims more elements than there are bytes left, because every element takes at least one byte. The stream reader allocates up to 1 MiB at once and grows longer buffers as the data arrives. The review of the fork added field names: every struct of the storage and internode calls reads its field names through one function, and a 9-byte message could make it reserve 4 GiB. No size limit is imposed anywhere, so no valid message is refused, however long. MinIO regenerated 22 files with the forked generator ([`494579f67`](https://github.com/aursu/minio/commit/494579f67e43619f7f0eb6990a57d7131ea06d54)).

## Winning back the speed

Below 1024 elements nothing changed. Above it, growing a slice costs copies. That is the hot path for an object of more than 1024 parts, whose metadata is decoded on every read, on every drive. With 5,000 parts, decoding it took 217 µs instead of 160 µs.

In-memory decoding has a way out. The message is already there, and the bytes-left check bounds the claim, so a slice of a small base type can be made at its claimed length at once: at most 24 bytes per byte received. The fork's second release does that ([`0fff8c265`](https://github.com/aursu/msgp/commit/0fff8c265b46622b9bec18996bfe43a80f0faca4)):

| parts, object metadata decode | before | first fix | second release |
|---|---|---|---|
| 1,000 | 33.7 µs | 34.0 µs | 32.3 µs |
| 5,000 | 160 µs | 217 µs | 160 µs |
| 10,000 | 325 µs | 435 µs | 311 µs |

## The code I did not generate

Dependencies get the runtime half of the fix, not the generator half. Only [madmin-go](https://github.com/aursu/minio-madmin-go) had generated code that reaches MinIO from the peers: a map of error counts in the replication statistics. It is now a regenerated fork as well. The decoders that MinIO writes by hand, for the object metadata format and the scanner's usage cache, reserved by a count read from the data in the same way, and now reserve no more than the data can hold.

Everything shipped in `aursu.9`. The measurements are in [note 93](https://github.com/aursu/minio/blob/master/fork/notes/93-msgp-bounded-allocations.md) and in the msgp fork's [note 01](https://github.com/aursu/msgp/blob/aursu/v1.6.5/fork/notes/01-bounded-allocations.md).
