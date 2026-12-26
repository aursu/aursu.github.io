---
layout: post
title: "The Flaky Test Was Right: Uploads Acknowledged With No Redundancy Left"
date: 2026-11-29 10:00:00 +0100
series: minio-fork
categories: minio erasure-coding
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's resiliency tests failed in CI on pull requests that changed nothing
  near them. Measuring why found a real defect: on a new cluster's first start,
  uploads could be acknowledged with every spare copy gone, and a heal then
  removed the object.
---

MinIO's CI has a set of [resiliency tests](https://github.com/aursu/minio/tree/master/docs/resiliency). They start four nodes with eight drives each, which makes two [erasure sets](https://aursu.github.io/minio/operations/concepts/erasure-coding.html) of 16 drives, upload a few objects, then remove or damage a known number of copies and check what a heal reports. With the default `EC:4`, an object is 12 data shards and 4 parity shards, so it survives the loss of any four.

These tests failed on my pull requests whatever the pull requests changed: a heal would report more copies missing than the test had removed. They had failed that way on at least seven of my pull requests.

## The test assumed something nobody checked

Every healing test assumes that each object was written with default parity and has a copy on all 16 drives of its set. The setup never checked that. I made it check, by reading every test object's metadata on all 32 drives after the upload, and measured with a debug build that logs drive placement, reconnects and every drive an upload counts as offline.

There were two ways to an object that broke the assumption. The first was harmless: a node that set up its erasure sets before a peer's drives were up left those slots empty for up to 15 seconds and wrote objects with more parity, as the storage class promises. The second was a defect. A node counted its own healthy drives as offline.

## How an acknowledged upload loses its redundancy

On a new cluster's first start, a node reconnected its own local drives about a second after setting them up. A reconnect builds the drive anew and moves the drive's `.minio.sys/tmp` directory out of the way. Peers that were uploading at that moment had their shards for this node's drives in that directory. Writing the shards succeeded, because open files survive a move, but the final rename did not find them.

The upload was still acknowledged: 12 of 16 copies is the write quorum. The node's four drives were missing, and no extra parity had been added, because those drives were online when the upload started. A 12+4 object stored as 12 copies has no redundancy at all. One more lost copy makes it unrecoverable, and a heal then correctly deletes the remains as dangling. The test's heal, which reported "Object not found" right after an upload, had been reporting a real loss.

The cause sat in how a fresh drive gets its ID. The node registers its local drives before they are formatted, so they have no ID yet. The erasure set took the registered drive after formatting but never gave it the ID. Two checks then disagreed about the empty ID: one counted the drive offline, the other let every call through because, as its comment says, "the peer might be coming up". Peers wrote to the drive while its own node rebuilt it.

## The fix, measured

The fix ([`320758344`](https://github.com/aursu/minio/commit/32075834476154760ffe4d00043ecdad110e1fd3)) gives a local drive the ID in its `format.json` when it is placed, if that ID is the one its slot expects. The reconnect loop also adopts such a drive instead of rebuilding it. The review found a second way in: a node restarted with a replaced, empty drive that another node formatted first. That one was read in the code, not measured; [`6d541143f`](https://github.com/aursu/minio/commit/6d541143f6db95200a21f10d5f4caa5334245b33) covers it.

Sixty runs of a fresh cluster with the test's original upload, before and after:

| | before | with the fix |
|---|---|---|
| shard writes cut by the `tmp` move | 29 | **0** |
| objects acknowledged with 12 copies, no extra parity | 4 runs | **0** |
| objects deleted by the heal | 2 | **0** |

I rejected skipping the `tmp` cleanup on a reconnect. It would hide this case, but a drive back from a real outage would keep stale temporary files until the next restart. I also rejected failing the upload when the rename loses drives: that changes the write quorum of every upload to cover a fault the fix removes at its source. Neither public fork had changed this code. The defect was in every earlier release of mine and in upstream's code paths.

The probe turned up one more surprise. The heal that deleted the object ran without the option that allows it to remove anything, which is the default of `mc admin heal`. That is a story of its own, later in the series. The fix shipped in `aursu.6`; the analysis is in [note 67](https://github.com/aursu/minio/blob/master/fork/notes/67-fresh-drive-reconnect.md).
