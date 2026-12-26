---
layout: post
title: "Counting Failed Logins Across a Cluster Without Making Logins Wait"
date: 2026-12-03 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Each MinIO server counted login failures on its own, so a cluster of N servers
  gave a guesser N times the tries. Broadcasting lockouts would not have helped
  behind a round-robin load balancer. Sharing every failure did, and its first
  version could shorten a lockout to one second.
---

The login limits of the [last](/minio-fork/2026/12/02/an-ldap-login-that-named-its-users-and-never-stopped-a-guess.html) [two](/minio-fork/2026/12/02/a-login-limit-that-refused-honest-parallel-logins.html) posts lived in each server's memory. Behind a load balancer, a cluster of N servers let a guesser make N times the tries, and the documentation said so. The question was how to make the cluster count as one server would.

## Why broadcasting lockouts is not enough

My first plan was to broadcast the start of a lockout to the other servers. That stops a guesser from moving from a locked server to a fresh one. But it does not touch the usual case. A round-robin load balancer gives every server a third of the tries in a three-server cluster, so all three reach the limit at about the same time, after three times the tries. Only sharing every failure makes the cluster count once.

## What others do

I read how other projects count login failures across nodes. [Keycloak](https://www.keycloak.org/) keeps the count in its database or its distributed cache and updates it synchronously inside the login. When that store fails, the login fails: a request to fail open was declined because "failing open might not be a good thing for a security feature" ([#47873](https://github.com/keycloak/keycloak/issues/47873)). [Vault](https://developer.hashicorp.com/vault/docs/concepts/user-lockout) keeps it on the active node. GitLab keeps it in Redis and the database and lets logins through if Redis fails. [SFTPGo](https://docs.sftpgo.com/latest/defender/) shares it only through its SQL provider.

Nobody broadcasts asynchronously. Everyone who shares a count has one store that every login consults. MinIO has no such store that a login could consult without depending on its peers. A peer that is down would then delay or refuse logins on the others.

## Best effort, never in the way

So each server queues the failures its limiters record, plus the successes that clear failures, and sends them to every peer every 100 ms over the cluster's internal connection ([`c7babd509`](https://github.com/aursu/minio/commit/c7babd50964369d2750c6797d947accc8e9e9afe)). A receiving server counts them as its own, at its own clock. Honest logins send nothing. If sharing fails, a server logs it and keeps its own count. It never refuses a login or makes one wait for a peer. A call to a peer is bounded to 2 seconds, and the queue drops events beyond 5,000 and says so in the log. Like Keycloak, this leaves a small race: up to one extra attempt per server can pass in the 100 ms before a failure arrives.

With the default limits, a guesser on one account from one address got:

| 15 servers | tries before the lockout |
|---|---|
| without sharing | 150 |
| sharing every 2 s (a slow peer) | 30 |
| sharing every 100 ms | 15 |

From the same comparison came a bound on the limiter's tables, as granary and SFTPGo have: 50,000 keys each ([`0f0e08613`](https://github.com/aursu/minio/commit/0f0e086130023fe70c2b7b6e6c219bf824261a25)). A full table drops its oldest idle entries but never one with a wait or lockout in force.

## A failure that shortened a lockout

The reviews of these changes found two defects that sharing had made common. A lockout resets the pair's failure count to zero. A failure arriving during the lockout made the count one, and the one-second wait after a single failure replaced the lockout. On one server that hardly happens, because attempts during a lockout are refused. With sharing it is routine: two servers that lock a pair out within the same 100 ms each receive the other's failure during their own lockout. A test with three failures showed a one-hour lockout turning into a one-second wait. A guesser who kept two tries in flight got 90 tries in the first hour against three sharing servers, as many as against three that did not share. With the fix, a failure never shortens a lockout in force ([`b1a525a66`](https://github.com/aursu/minio/commit/b1a525a6681ac1e404f8bbfd32576c2bd70e9cd8)), and the same guesser got 42.

The second defect was silence. When a load balancer spreads the guesses, no server reaches the limit alone, so the lockout starts through shared failures. Only the server where a failure happens logged a lockout, so no line was written at all, although the documentation promised one for every lockout. Lockouts started by shared failures are now logged too ([`7ed0d608c`](https://github.com/aursu/minio/commit/7ed0d608c5bea80dae48432d4d3e57aa5794dd2c)).

All of it shipped in `aursu.9`. The prior-art comparison is in [note 92](https://github.com/aursu/minio/blob/master/fork/notes/92-cluster-login-limits.md), and the two defects are in notes [97](https://github.com/aursu/minio/blob/master/fork/notes/97-loginlimit-lockout-kept.md) and [99](https://github.com/aursu/minio/blob/master/fork/notes/99-loginlimit-shared-failures.md).
