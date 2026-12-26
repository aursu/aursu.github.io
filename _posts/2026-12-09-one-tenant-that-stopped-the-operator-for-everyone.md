---
layout: post
title: "One Tenant That Stopped the Operator for Everyone"
date: 2026-12-09 14:00:00 +0100
series: minio-fork
categories: minio kubernetes
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Two Tenant specs made the MinIO Operator panic, and the Operator restarted
  into the same panic until someone deleted the Tenant. Every other Tenant in
  the cluster waited. A third defect let a second Tenant in a namespace freeze
  the first.
---

The [MinIO Operator](https://github.com/aursu/operator) manages every MinIO Tenant in a cluster from one process. On 24 December an independent review of the files two recent changes had touched found two Tenant specs that crash that process. Both bugs are in upstream code. The fix shipped the same day in Operator `v7.1.1-aursu.20`.

## Why one panic stops every Tenant

The Operator's workers run under `runtime.HandleCrash` from the Kubernetes libraries. It logs a panic and then panics again (`ReallyCrash = true`), so the process exits. After the restart the Tenant that caused it is still in the work queue, and the Operator panics again. The pod goes into `CrashLoopBackOff`. As long as that Tenant exists, no Tenant in the cluster gets synced: image changes, certificate renewals and pool expansions all wait.

Anyone allowed to create a Tenant in a namespace the Operator watches can trigger this.

## Two specs that crashed it

**An empty pool list.** `Validate` refused a Tenant only when `spec.pools` was missing. `pools: []` passed, and a later step of the same sync, the one that builds the certificate host names, read the first pool: `index out of range [0] with length 0`. `Validate` now refuses an empty list with the message it gives for a missing one, and the host-name helper no longer reads a pool that is not there.

**KES with an external client certificate.** When the Operator builds a pool, it picks the key names of `spec.externalClientCertSecret` from that secret's type. The condition compared, as its third type, the type of a different field, `spec.kes.externalCertSecret`. When KES uses an automatically generated certificate, that field is a nil pointer. With a client certificate of type `""` (Opaque) or `cert-manager.io/v1`, the Operator dereferenced it and panicked. With an external KES certificate of another type, there was no panic: the pod template asked a cert-manager secret for `public.crt` and `private.key`, keys such a secret does not have. The condition now looks at the client certificate's own type.

## A panic in one sync no longer ends the process

Both specs are fixed, but more such bugs are possible. The sync now runs through a recover ([`86c7243`](https://github.com/aursu/operator/commit/86c7243465d8c2aedcb5ef6778a423b3e0f5ec30)). A panic is logged with its stack and returned as an ordinary error. The Tenant goes back to the queue with the usual back-off, and the worker moves on to the next Tenant. This covers both queues, Tenant syncs and health checks.

Crashing is the client-go default for a reason: a bug gets noticed. Here the bug is triggered by one object, and every Tenant in the cluster pays for it after each restart. With the recover, the stack is still in the log, and the failing Tenant is still retried.

I did not add `minItems: 1` to the CRD. It would refuse `pools: []` at the API server, but it would change the CRD that users install, and the manifests were waiting to be regenerated. `Validate` already stops the sync before it reaches the pools.

Tests cover each case. On the code before the fix, the two pool tests fail and the certificate and recover tests panic. One existing test, for SFTP validation, built its Tenant with an empty pool list. Its passing cases passed only through that gap, so it now builds a valid pool.

## A second Tenant that froze the first

The same review found one more way for one Tenant to stop another. The Operator allows one Tenant per namespace. Its check went through the namespace's Tenants and wrote the refusal into the first one that was not yet `Initialized`, whichever Tenant was being synced, and then ended the sync.

While a second Tenant existed, every sync of the running one stopped at that check, before its pools. Its changes were not applied, and its status still said `Initialized`. If the second Tenant was created while the first was restarting, the first one's own sync wrote the refusal into its own status, with zero available replicas, and the restart stopped half way.

Now only the Tenant being synced can be refused ([`1ddbf6a`](https://github.com/aursu/operator/commit/1ddbf6af2eef0632018215af5be93c46a9685bfd)). It is refused when it is not `Initialized` and another Tenant in the namespace was created before it. The Tenant created first is never refused, whatever its state.

Details are in the fork's notes [77](https://github.com/aursu/operator/blob/master/fork/notes/77-tenant-panics.md) and [79](https://github.com/aursu/operator/blob/master/fork/notes/79-second-tenant-in-namespace.md).
