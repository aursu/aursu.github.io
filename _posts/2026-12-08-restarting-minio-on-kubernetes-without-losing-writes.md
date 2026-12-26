---
layout: post
title: "Restarting MinIO on Kubernetes Without Losing Writes for Minutes"
date: 2026-12-08 18:00:00 +0100
series: minio-fork
categories: minio kubernetes
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A StatefulSet rolls one pod at a time, and MinIO servers refuse to start next
  to peers with a different binary or configuration. A new image left a Tenant
  without write quorum for over two minutes. The Operator now restarts the
  servers itself, all at once, and checks the change before it does.
---

Kubernetes updates a StatefulSet one pod at a time: replace one, wait for it to be ready, go on. For most software that is the safe way. For MinIO it was the slow way to an outage ([issue #31](https://github.com/aursu/operator/issues/31)).

## Why one at a time fails here

When a MinIO server starts, it compares its binary checksum, its endpoints, its command line and its `MINIO_*` settings with its peers, and it goes on only when at least half of them match. Roll a new image or a new configuration one pod at a time, and the new servers refuse to join the old ones until half the cluster has changed. On a production-like cluster with 7 × 2 servers, the Tenant was without write quorum for about 2 minutes 12 seconds. MinIO's own advice is to restart all servers at once.

## The Operator restarts, by what changed

Since `v7.1.1-aursu.8`, the pool StatefulSets use `updateStrategy: OnDelete` ([`e4e85330e`](https://github.com/aursu/operator/commit/e4e85330edd49b6ffb7d090ae2aa8746201cbae7)). The StatefulSet still re-creates a pod lost to a node failure, without the Operator, but it no longer replaces pods on a template change. The Operator does, in the way the change needs:

| what changed | how the pods get it |
|---|---|
| the MinIO image or its configuration | every server at once |
| anything else in the pod template (resources, probes, scheduling) | one pod first as a canary, then one at a time, each after its server sees all its drives again |
| only the sidecar image (an Operator upgrade) | patched into the running pods, one by one; MinIO keeps running |
| only pod labels and annotations | patched on the live pods; nothing restarts |

## Losing the canary, and replacing it

The one-pod-at-a-time roll had one virtue: it was a natural canary. A bad configuration stopped at the first pod while the others kept serving. Restarting every server at once removes that brake, so an image or configuration change must pass checks before any template is written:

- **Static checks:** every referenced Secret and key exists, and the root credentials are present. A server-side dry run of one pod from the new template must be accepted by quotas, Pod Security and webhooks.
- **Pre-pull:** one short-lived pod per node pulls the new image first. The kubelet stops a container whose image changed before it pulls the new one, so a missing image on one node would otherwise keep that server down.
- **The new binary checks the new configuration.** I added a mode to the server fork, `minio server --check-config` ([`2dbdf4ac0`](https://github.com/aursu/minio/commit/2dbdf4ac030b7f8c790ff3adac7c7408a1daac09), `aursu.13`). The Operator runs it in one pod per pool before the restart ([`bb8d4fd0d`](https://github.com/aursu/operator/commit/bb8d4fd0d8df639ca5e92ebf2ae9098d0b88bb5e)). A configuration it refuses restarts nothing, and the status names the settings, never their values.

## One configuration per revision

The servers used to read whatever their configuration sources held when a pod started, so two servers of one revision could run different settings. The Operator now renders each server's configuration itself, from the Tenant and the Secrets it refers to, into an immutable Secret named after its content hash ([`c0537e7db`](https://github.com/aursu/operator/commit/c0537e7db3fd5a89380d41334858f2a22c3aea62)). The configuration becomes part of the pod template: a pod that restarts for any reason gets exactly the configuration of its revision.

A change to the Tenant is the user's intent and applies at once. A change in a referenced Secret, typically a rotation by External Secrets, does not. The Operator renders it, reports it as pending with its hash, and applies it only when the Tenant carries `v1.min.io/apply-configuration: <that hash>`. Before, a rotated Secret took effect at whichever restart came next.

The numbers, the first row from issue #31 and the others on kind under load:

| change | release | without quorum or failing |
|---|---|---|
| new image, StatefulSet roll (7 × 2 servers, production-like cluster) | upstream behaviour | about 2 min 12 s |
| new image or configuration, every pod deleted at once (8 × 2 servers) | `.8` | about 3 s |
| new image, patched into every pod at once (2 × 4 servers) | `.9` | 1.4–2.7 s of failed requests |
| Operator upgrade, sidecars patched one by one | `.9` | no request failed |

Upgrading to `.8` restarted every server of every Tenant once, and the upgrade guide said to plan a window. An annotation keeps upstream's rolling update for anyone who wants it. Details in the fork's [`.8`](https://github.com/aursu/operator/blob/master/fork/releases/v7.1.1-aursu.8.md) and [`.9`](https://github.com/aursu/operator/blob/master/fork/releases/v7.1.1-aursu.9.md) release notes and in [note 22](https://github.com/aursu/operator/blob/master/fork/notes/22-operator-driven-restarts.md).
