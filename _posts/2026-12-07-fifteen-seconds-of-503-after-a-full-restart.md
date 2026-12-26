---
layout: post
title: "Fifteen Seconds of 503 After a Full Restart"
date: 2026-12-07 10:00:00 +0100
series: minio-fork
categories: minio erasure-coding
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  When every MinIO server restarts at once, some keep answering 503 for about
  15 seconds while the cluster reports itself healthy. The cause was a timer:
  a server only looked again for a peer's drives every 15 seconds, even when
  the connection to that peer had come up long before.
---

I was measuring what happens when every server of a deployment restarts at once, for a change in the Kubernetes operator ([issue #31](https://github.com/aursu/operator/issues/31)). Write quorum came back within 0–3 seconds, and `/minio/health/cluster` already answered 200. Yet some servers kept answering `503 SlowDownRead` and `SlowDownWrite` for 13–18 seconds. Clients retry a 503, so from outside a request just looked held for that long.

## A slot that only a timer fills

The chain of causes is short:

1. A server that starts while a peer is not yet listening has its first connection to that peer refused, and retries a second or two later.
2. It does not wait for every peer. MinIO starts with half the peers and half the drives, on purpose, so that a server can come up while another is down.
3. The erasure sets keep the drives the server could identify. A drive behind a connection that was not up yet stays an empty slot.
4. Only one function fills empty slots. It runs once at start-up, after a random delay of up to a second, and then every 15 seconds. A connection that comes up in between does not trigger it.
5. Until that tick, the server sees too few drives of a set for an object's quorum and answers 503 in milliseconds. The cluster health check adds up the drives each server reports for itself, so it reports the cluster healthy.

Uploads through such a server are acknowledged, but with extra parity for the drives it cannot see, and no copy on them until a heal writes one. Which servers get stuck is a race: those with two or more peer links still down at their first check. On a four-server bench it happened in a quarter to two thirds of the restarts. A rolling restart is not affected, because the restarting server finds its peers listening.

## Wait for the event, not the timer

The fix ([`300e1c543`](https://github.com/aursu/minio/commit/300e1c5437d46fe09383d6e185db217eaa22a2da)) starts one small goroutine per peer. Each waits for the connection to that peer to come up. Then, while any of that peer's drives is missing from the sets, it asks the monitoring loop to fill the slots, up to ten times, a second apart, and ends. The request goes through a channel with one slot and never blocks, so slot filling still runs in one place and never twice at once. The 15-second tick stays as it was.

I rejected the obvious alternatives:

- **A shorter interval** would mean more work on every tick, for every pool, for the server's whole life, and still up to one interval of 503s.
- **Polling every second for the first minute** checks whether or not anything is missing, and still lags the connection by up to a second. The connection event says exactly when.
- **Waiting at start-up for every peer** would stop a server from starting while a peer is down, which MinIO allows by design.
- **Reporting such a server as not ready** to Kubernetes would keep the Service from sending it traffic, but direct clients and the other servers would still get 503s. That hides the problem instead of fixing it.

The bench had four servers with two drives each, at `EC:2`, on [kind](https://kind.sigs.k8s.io/). The load read and wrote through the Service and read from each server directly:

| restart | image | servers stuck ~15 s | last failed request, read / write |
|---|---|---|---|
| `mc admin service restart`, 12 runs | `aursu.9` | in 8 of 12 runs | up to 16.5 / 16.6 s |
| `mc admin service restart`, 12 runs | with the fix | none | 0.5–2.4 / 0–3.3 s |
| all pods deleted at once, 4 runs | with the fix | none | 0.1–4.9 / 0–4.4 s |

What remains is the time to quorum plus one connection retry. It shipped in `aursu.10`. Details in [note 110](https://github.com/aursu/minio/blob/master/fork/notes/110-connect-disks-on-peer-connect.md).
