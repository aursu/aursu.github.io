---
layout: post
title: "Forking the Operator: Secrets That Reached MinIO Empty"
date: 2026-12-08 14:00:00 +0100
series: minio-fork
categories: minio kubernetes
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The MinIO Operator writes a Tenant's environment into a file that MinIO reads
  at start, and it copied only literal values. A client secret taken from a
  Kubernetes Secret reached MinIO as an empty string, without an error. That
  was the first fix of the Operator fork.
---

The server fork needs something to run it on Kubernetes, and the [MinIO Operator](https://github.com/minio/operator) was archived upstream in October 2025, its last release `v7.1.1`. So I forked it as [aursu/operator](https://github.com/aursu/operator). Its first release, `v7.1.1-aursu.1`, came out on 4 December. Before any feature, it had to stop doing one thing: starting MinIO with empty secrets.

## An environment that was not an environment

A Tenant is the Operator's description of one MinIO deployment. Its `spec.env` looks like a container's environment, and it accepts the same syntax, including values taken from a Secret:

```yaml
env:
  - name: MINIO_IDENTITY_OPENID_CLIENT_SECRET
    valueFrom:
      secretKeyRef: {name: oidc, key: client-secret}
```

Kubernetes resolves `valueFrom` for a container. But current Operator releases no longer pass `spec.env` as container environment. The sidecar writes it into `config.env`, a file MinIO reads at start, and it wrote only literal values. A variable from a Secret has no literal value, so it was written as `export MINIO_IDENTITY_OPENID_CLIENT_SECRET=""`. MinIO started with an empty OpenID client secret and reported nothing. Manifests written when Kubernetes still resolved these references broke silently.

## Resolve it, or refuse to start

Now every `secretKeyRef` is resolved to the value it names ([`e0fa01709`](https://github.com/aursu/operator/commit/e0fa017095656d59894cbcad92c4eeb7b8f7621e)). A missing Secret or key stops the init container, with the variable and the Secret named in its log, so MinIO never starts with an empty value. `optional: true` leaves the variable out, as Kubernetes does. `configMapKeyRef` and `fieldRef` are refused: the Tenant's service account may read only Secrets, and a pod field means nothing in a file that every server of the Tenant shares.

The review of that change found three more cases:

- **A line break in a value**, such as a PEM key, split its line, and MinIO refused the whole file at start. That is now an error naming the variable.
- **`optional` hid real errors.** Any failure to read the Secret, not only a missing one, left the variable out silently. Now only a Secret that does not exist is skipped, as in Kubernetes.
- **A Secret created after the Tenant**, as External Secrets does, never reached a running pod, because the sidecar handled Secret updates but not additions. It now handles both.

## Half a file, or an old one

Reviewing that code turned up two older weaknesses in how `config.env` was written. The file was truncated and then written, so a MinIO container that restarted at that moment could read part of its configuration, or none of it. And the sidecar had two informers, for Tenants and for Secrets, each calling its handlers from its own goroutine. A handler working from an older Tenant could write its file over a newer one, and the stale file could stay until the next event, possibly an hour later. Now the file is written next to the old one and renamed over it, so a reader sees one or the other, and rebuilds run under one lock from the newest state ([`869469f18`](https://github.com/aursu/operator/commit/869469f180ca940d0f728a0f4cfe9c6ffd8cdc84)).

The end-to-end tests on [kind](https://kind.sigs.k8s.io/) had never run in the fork: the upstream CI stopped at a step that needs an account. They now run on every pull request, against the fork's MinIO images.

One honest gap: `.1` still defaulted to upstream's sidecar image, which has neither fix. Its release notes said to set the sidecar image explicitly until `.3` changed the default. The change of behaviour also needed a warning. A reference that cannot be resolved used to start MinIO with an empty value, and now it stops the pod. So the upgrade guide gives one `kubectl` and `jq` command that lists every Tenant's `valueFrom` entries before the upgrade. Details in the fork's notes [01](https://github.com/aursu/operator/blob/master/fork/notes/01-sidecar-env-valuefrom.md) and [08](https://github.com/aursu/operator/blob/master/fork/notes/08-config-env-atomic-write.md).
