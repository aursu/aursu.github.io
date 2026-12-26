---
layout: post
title: "A Heal That Deleted What It Was Only Asked to Look At"
date: 2026-12-05 18:00:00 +0100
series: minio-fork
categories: minio erasure-coding
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  mc admin heal deletes objects it judges unrecoverable only with --remove,
  and never in a dry run. That is what its flags say. The server ignored both
  and deleted the object anyway.
---

`mc admin heal` checks an object's copies across the drives and repairs what it can. Its help names two flags for the cautious: `--remove`, "remove dangling objects in heal sequence", and `--dry-run`. An object is "dangling" when its metadata or data is missing on more drives than the parity can cover, so it can no longer be rebuilt. Deleting such an object is the right thing to do, if the judgement is right, and the flags exist so that an operator makes that decision.

## Found while measuring something else

The [flaky resiliency tests](/minio-fork/2026/11/29/the-flaky-test-was-right-uploads-acknowledged-with-no-redundancy.html) ended with an object deleted by a heal. That heal had run without `--remove`. I followed the call: `healObject` reaches the delete from two places, once when the metadata has no quorum and once when the object cannot be healed. Neither looked at the remove flag or the dry-run flag. A heal that was asked only to look deleted the object from every drive that still held it.

The judgement is made from what the drives answer at that moment. Drives that are slow or briefly absent can make an intact object look dangling. That is exactly the case in which an operator runs a dry run first.

I reproduced it on one node with four drives at `EC:2`. I removed the metadata of a 4 MiB object from three drives, so that it was unrecoverable, and ran the heal with each flag:

| flags | `aursu.7` | with the fix |
|---|---|---|
| none | object deleted from the last drive | kept |
| `--dry-run` | deleted | kept |
| `--remove` | deleted | deleted |

## The fix, and the heal that keeps deleting

Both places now delete only with `--remove` and without `--dry-run` ([`9936d0a3d`](https://github.com/aursu/minio/commit/9936d0a3d91c6ec113b47a2a5700586e564a5cbb)). Otherwise the heal reports the object as not healable, with the quorum error MinIO already returns for an object it cannot decide on. Two other heal paths, for directories and abandoned parts, already followed that rule. `healObject` was the one that did not.

The background heal is unchanged. The scanner, the queue of failed writes and the global heal always pass "remove", so they still clean up dangling objects, as they should. Only a heal an operator starts without `--remove`, or with `--dry-run`, now leaves the decision to them.

[pgsty/silo](https://github.com/pgsty/silo) had fixed part of this: the dry-run case, at the first of the two places. A heal without `--remove` still deleted there, and both flags were ignored at the second place. The test runs five cases on 16 drives at `EC:4`, with either the metadata or a data part removed from five drives. On the old code, the three cases that should keep the object fail: the metadata is left on 0 of 11 drives.

It shipped in `aursu.9`. Details in [note 84](https://github.com/aursu/minio/blob/master/fork/notes/84-heal-honours-remove.md).
