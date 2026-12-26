---
layout: post
title: "A Re-created StatefulSet and the Checks It Skipped"
date: 2026-12-09 10:00:00 +0100
series: minio-fork
categories: minio kubernetes
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A live Operator upgrade that followed the upgrade guide restarted every MinIO
  server without the image pre-pull and the configuration check. The Operator
  had looked at a re-created StatefulSet before it adopted its pods, and seen
  nothing to check.
---

The Operator's [all-at-once restarts](/minio-fork/2026/12/08/restarting-minio-on-kubernetes-without-losing-writes.html) depend on their checks: the new image pulled on every node first, the new configuration checked by the new binary, and only then every server restarted. On 16 December, a live upgrade on a production-like cluster, from `v7.1.1-aursu.6` to `.11`, skipped both ([issue #74](https://github.com/aursu/operator/issues/74)).

## What the events said

The Tenant had two pools with `podManagementPolicy: OrderedReady`. One edit set a new MinIO image and `podManagementPolicy: Parallel`, exactly as step 2.2 of the upgrade guide asks:

```
10:08:11  StatefulSetRecreated   (pool-1, pool-0) deleted to be re-created ...; pods kept
10:08:16  PoolRecreated          (pool-1, pool-0) re-created; no restart
10:08:17  RestartTargetRecorded  Target 14d365cacae2801e recorded; no pod needs a restart
10:08:23  RestartServers         Every outdated pod deleted at once (class Servers, ...)
```

There was no pre-pull and no configuration check. The new pods pulled the image themselves. Had the configuration been one MinIO refuses, it would have reached every server at once, which is exactly what the check exists to prevent.

## A StatefulSet without pods

Kubernetes cannot change a StatefulSet's pod management policy in place, so the Operator deletes the StatefulSet, keeps its pods, and creates it again. The new StatefulSet then adopts the old pods, a moment later.

The Operator's next sync ran inside that moment. It looks only at the pods a StatefulSet controls, so it found none, decided "no pod needs a restart", and recorded the change as its target. Once the pods were adopted, everything looked already prepared: the template, the strategy and the target. That path only applies a restart, so every pod was deleted at once, unchecked.

The fix ([`0d1a2af88`](https://github.com/aursu/operator/commit/0d1a2af88aee9b69ad5e4dcfa006a4a5b2165b50), `.12`) makes the sync wait while any pod of a pool is waiting for its StatefulSet to adopt it. After the adoption it sees the pods on their old revision and goes the way of any image or configuration change: pre-pull, check, then restart.

## The template that arrived too early

A review of that fix found the second half. The re-created StatefulSet was built from the Tenant, so it already carried the new template before any check. Under `OnDelete` nothing replaces pods, but any pod created again in the meantime, after a drain, an eviction or a lost node, started on that unchecked template. If the check then refused the configuration, that pod stayed on it. For `.12`, the upgrade guide said to change the policy in an edit of its own. In `.13` the re-created StatefulSet takes the template its pods were running, from the newest revision the deleted one left behind, and the new image or configuration follows through the normal, checked restart ([`5dcf2530a`](https://github.com/aursu/operator/commit/5dcf2530ae00f2ee0edd880603ca9a379ed24c2e)).

## Where the rest of the window went

The same issue reported a restart window longer than the kind numbers. Part of it was the Operator's own: the "at once" deletes went out one after another, each waiting for the API server. On the seven-server Tenant, the last delete left 0.75–1.9 seconds after the first, and 5.7 seconds after it while the API server was slow. They are now sent concurrently, within the client's usual rate limit.

Most of the window was not the Operator's. The cluster's volumes came from [TopoLVM](https://github.com/topolvm/topolvm), whose node plugin unmounts a node's volumes one after another, 10–20 seconds each, so deleting a pod waited for each unmount in turn. Volumes whose file system the host mounts itself, such as `local` PersistentVolumes, do not pay that cost. Both releases came out on 17 December. Details in the fork's notes [58](https://github.com/aursu/operator/blob/master/fork/notes/58-recreated-statefulset-adoption.md), [61](https://github.com/aursu/operator/blob/master/fork/notes/61-recreated-statefulset-keeps-pod-template.md) and [62](https://github.com/aursu/operator/blob/master/fork/notes/62-restart-pods-deleted-concurrently.md).
