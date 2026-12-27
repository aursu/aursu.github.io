---
layout: post
title: "Moving Objects Between MinIO Pools Lost Some of Them"
date: 2026-12-14 10:00:00 +0100
series: minio-fork
categories: minio storage
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A MinIO cluster with several pools could spread one key's versions over
  them, and draining a pool could revert overwrites, lose nested keys and lose
  objects a removed lifecycle rule had covered. The drain still reported
  "Complete".
---

A MinIO cluster grows by adding pools, each a group of servers with its own erasure sets. It shrinks by decommissioning one: the drain moves every object out of the pool, then the pool can be removed. Rebalance moves data between pools the same way. Four defects in this code lost or hid data, and none of them showed up in a single-pool test. All four were fixed in aursu.16 on 14 December.

## An overwrite that went to another pool

A new key goes to a pool picked by free space. An existing key should stay in the pool that holds it. Upstream commit [`83b2ad4`](https://github.com/minio/minio/commit/83b2ad418b15ff0fa78175e2014d78d02046edd8) of July 2025 wanted the free-space check for existing keys too, and wrote a condition that threw the found pool away. From then on, every overwrite picked a pool as if the key were new.

Measured on aursu.15 with two pools, 20 PUTs of one key left 11 versions in pool 1 and 9 in pool 2. `mc rm` sends a delete to every pool in parallel, so it wrote a delete marker in each. Removing the marker a client sees did not bring the object back, because the other pool's marker still hid it. Lifecycle rules that count versions saw only a part of them.

Now an existing key stays in its pool ([`6f28f86`](https://github.com/aursu/minio/commit/6f28f86c40cd4307c2db0249143081816a3ab9b7)). If that pool has no room, the write fails with 507, as it does on a full cluster. Simply reverting the upstream condition would have kept the key in place with no space check at all, so a write to a full set would have started and failed on the drives.

## A drain that reverted overwrites

While a pool is being drained, writes skip it. An overwrite of a key the drain has not reached yet lands in another pool, and the old copy stays behind. When the drain reached that old copy, it wrote it to the pool that now held the key. Nothing compared the two copies. In an unversioned bucket both have the version ID `null`, so the old content replaced the new.

An independent review of the code found this, and a live run measured it: all 100 overwrites made during a drain were reverted, and the drain reported "Complete". A moved version now stops when the destination already has a newer copy or delete marker, and the drain counts it as moved ([`56dfe1d`](https://github.com/aursu/minio/commit/56dfe1d6f4f4a0034bb2660597387a144d49a741)). A follow-up covered versions whose data sits in a remote tier.

## Keys nested under another key

S3 allows a key `k` next to keys under `k/`. On MinIO's drives, `k` is a directory holding its metadata, and `k/child` is a directory inside it. Listings do not descend into an object's directory, so the drain never moved `k/child`. When it then deleted `k` from the drained pool, the delete took the whole directory with it. Measured on aursu.15: all 200 nested keys were lost, and the drain still reported "Complete".

Lifecycle "expire all versions" and batch expire deleted the same way, and removed the whole `k/` tree along with `k`. The drain now walks into such directories, and a delete of an exact object removes only that object's own files ([`65bef5f`](https://github.com/aursu/minio/commit/65bef5fd0b123804df8894114f4118684ed2288d)).

## A lifecycle snapshot

The drain skips versions that lifecycle would expire anyway, and it read the lifecycle configuration once, when it started. A rule removed during the drain still decided what got left behind. Measured on aursu.15: a rule was removed two seconds after a decommission started, and of the 2000 objects it had covered, 1013 and 1015 were lost in two runs. Each version is now checked against the current configuration ([`a2c2517`](https://github.com/aursu/minio/commit/a2c25174713eae32468c9fe0f68eb9f4ae4509fb)).

AIStor's release notes listed this last one as fixed in December 2025. The other three were the fork's own findings. A second independent review of these changes found more ways for data movement to go wrong, and those fixes went into the same release.

Details are in the fork's notes [152](https://github.com/aursu/minio/blob/master/fork/notes/152-pool-placement-existing.md), [161](https://github.com/aursu/minio/blob/master/fork/notes/161-decom-keeps-newer.md) and [162](https://github.com/aursu/minio/blob/master/fork/notes/162-nested-keys.md).
