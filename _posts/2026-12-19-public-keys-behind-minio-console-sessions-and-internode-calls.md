---
layout: post
title: "Public Keys Behind MinIO Console Sessions and Internode Calls"
date: 2026-12-19 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's Console encrypted its session cookies under a key made from the
  deployment ID, which clients can learn. Its internode calls accepted a token
  that an STS login or a Prometheus config could carry. Two fixes in aursu.18,
  and why the first fix for the Console was the wrong one.
---

Two more fixes in aursu.18, released on 18 December, concern keys that turned out not to be secret. One protects the Console's sessions, the other the calls MinIO's nodes make to each other.

## A cookie key anyone could compute

MinIO embeds its web Console. After sign-in, the Console keeps the user's STS credentials in a session cookie, encrypted under a key derived with PBKDF2 from a passphrase and a salt. The server set both to the deployment ID. The key that signs the OAuth `state` of an SSO login came from the OpenID client ID and the deployment ID.

Neither is secret. The client ID is in every SSO redirect. The deployment ID reaches any user who may start a multipart upload, because the upload ID is the base64 of `<deployment id>.<uuid>`, and it appears in admin errors, S3 Select errors and event records. So whoever had those two values could decrypt a captured cookie into the credentials it held, forge sessions, and forge the SSO `state` for login CSRF.

This is [CVE-2026-113466](https://www.cve.org/CVERecord?id=CVE-2026-113466), published on 20 October with a [public write-up](https://github.com/zast-ai/vulnerability-reports/blob/main/minio/unauth_admin_takeover.md). The write-up reads the deployment ID from an anonymous S3 error. In my fork that field is a per-node hash, which I checked on aursu.17, but the other sources remained. The CVE reached my list on 17 December, when I went through the [other forks' fixes](/minio-fork/2026/12/11/finding-bugs-in-my-fork-through-other-peoples-fixes.html) again.

## The first fix was the wrong one

My first fix derived the keys from the root secret with HMAC-SHA256. I closed it unmerged nine hours after opening it. The SSO page hands every anonymous visitor a `state` value signed under that key. With a fast derivation, one such value is an offline test of root password guesses for someone who has no account at all.

The fix that went in came from an outside contributor, OxCom, in [#251](https://github.com/aursu/minio/pull/251) ([`84854d1`](https://github.com/aursu/minio/commit/84854d1ae3eb2d34d94b2225aadc2aca60b6ce12)). A master key is derived once per process with [Argon2id](https://datatracker.ietf.org/doc/html/rfc9106) from the root access key and secret, salted with the deployment ID, with 64 MiB of memory. It takes about 40 ms. The session key and salt are HKDF-SHA256 outputs of it, and the SSO state key also takes the OpenID client secret.

Every node derives the same keys, so a session works on all of them. Sessions from before the upgrade are refused, and during a rolling restart old and new nodes disagree: restart every node, then sign in. Rotating the root credentials now ends every Console session. With the default `minioadmin` credentials the keys are public again, and the startup warning now says so instead of printing the credentials.

## A token that opened the cluster

Nodes authenticate every internode call, to storage, locks and peers, with a JWT signed with the root secret. The check accepted a token if either its `accessKey` claim or its `sub` claim was the root access key.

STS session tokens are signed with the same secret, and the server does not choose their `sub`: it comes from the identity provider's claims, or from a client certificate's common name. A user whose subject equalled the root access key got a token that could read and write any disk and take any lock. That is rare. A more common holder is a Prometheus scrape configuration: `mc admin prometheus generate` for a root alias writes a token signed with the root secret, with the root access key in `sub`, valid for 100 years. This was read in the code during the independent review of aursu.18.

The check now requires the `accessKey` claim, which only a node's own token carries ([`a07eb62`](https://github.com/aursu/minio/commit/a07eb626a6e506e9e401ed04174bac225f48a932)). It is the same check as pgsty's public fix [`bd8c253`](https://github.com/pgsty/silo/commit/bd8c2536001032705673e326e7de1a3e4bf3ac99). Node tokens have set both claims for a long time, so a rolling upgrade keeps working.

I did not refuse tokens that carry STS claims instead: that is a list of claim names, and the next login flow with another set reopens it. A separate secret for node tokens is the right design, but older and newer nodes would stop trusting each other during a rolling upgrade.

Details are in notes [182](https://github.com/aursu/minio/blob/master/fork/notes/182-internode-token-access-key.md) and [185](https://github.com/aursu/minio/blob/master/fork/notes/185-console-session-keys.md).
