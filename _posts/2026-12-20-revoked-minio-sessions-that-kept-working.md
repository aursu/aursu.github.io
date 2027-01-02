---
layout: post
title: "Revoked MinIO Sessions That Kept Working"
date: 2026-12-20 14:00:00 +0100
series: minio-fork
categories: minio security iam
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Revoking an STS session in MinIO removed it on one node; the others kept
  accepting it. After a restart, revocation found nothing to revoke. And every
  OpenID session of a user took the policy of that user's latest login. Three
  session defects fixed in aursu.19.
---

Two entries in AIStor's public release notes, the [leads](/minio-fork/2026/12/11/finding-bugs-in-my-fork-through-other-peoples-fixes.html) I had been checking since 10 December, described session problems my fork might share: token revocation that did not reach every node, and OpenID sessions that took each other's policies. Both were present. The fixes shipped in aursu.19 on 20 December, with a third defect the review of the first fix found.

## Revocation on one node

An STS session is a temporary credential that MinIO issues after an OpenID, LDAP or certificate login. `mc admin accesskey sts-revoke` ends a user's sessions before they expire, for example after a laptop is lost.

The admin call deleted the sessions from disk and from the cache of the node that received it, and told no other node. The periodic IAM refresh read every session from disk but never removed cached ones. Measured with four nodes: after revoking on node 1, nodes 2, 3 and 4 accepted the session for the whole 17 minutes of the test.

Since [`349ffbf`](https://github.com/aursu/minio/commit/349ffbf533a45a69b45fbb8f6bfcf0f31b637fb5) every node is told of each revoked session, and the periodic refresh drops cached sessions that are no longer on disk. A node that was down or partitioned during the revocation lets the session go within one refresh, 5 to 15 minutes. I did not rely on the notifications alone: a node unreachable at that moment would keep the session until it expired, while the admin saw a success. Revocation is an incident tool, and it must not fail silently.

The same call looked an LDAP user up before it checked whether the caller was allowed to revoke. Any LDAP user could crash the handler into a 500 with a DN not in the directory, and learn which login names exist from 403 versus 404. The permission now comes first, as in pgsty's public fix [`7829f68`](https://github.com/pgsty/silo/commit/7829f681f30a7866f44e71d25c162ac55e89a5fd).

## Nothing to revoke after a restart

An independent review before the tag found that revocation went over the node's cache only. Sessions are cached on first use, so after a restart the cache is empty. One server, two sessions, a restart, then `sts-revoke`: it answered 204 at once, and both sessions still worked.

My own earlier check had called this "not reproduced". That test server kept its IAM data in memory-backed storage and lost it on restart, so there was nothing left to revoke and nothing to see. Revocation now reads the sessions on disk first ([`f48e4c6`](https://github.com/aursu/minio/commit/f48e4c68867212d0fbad00e7567ceae7a5bb483a)): 0.11 s with 1,000 sessions, 0.92 s with 10,000. A disk that cannot be read fails the call instead of answering 204.

The same review found a side effect of my refresh change. It removed every cached session missing from its disk listing, including one created after the listing was read. Under load, 14 of about 3.5 million requests in 90 seconds got 403 with valid new sessions. It had shown up as one CI failure, which I had taken for a flake. The refresh now judges only sessions cached before it listed the disk ([`ff447b0`](https://github.com/aursu/minio/commit/ff447b081dd689b24d6d7404719eb9e33d77fc54)).

## One policy for all of a user's sessions

All OpenID sessions of one user share a parent identity, a hash of the subject and the issuer. Each login stored its policies as that parent's mapping, overwriting the last one, and authorization read the mapping before the policy in the session's own token. Measured with [Keycloak](https://www.keycloak.org/): a session issued with `readonly` could write once the same user logged in with `readwrite`, and a `readwrite` session lost write access after a `readonly` login.

Now a session is authorized by the policy written into its signed token when it was issued ([`681e8a4`](https://github.com/aursu/minio/commit/681e8a4007721be80e2da884ff79a8c2c6c7b2d2)), as in AWS STS, and the admin calls show that policy. A policy narrowed in the identity provider reaches a running session when it is renewed. I did not store a mapping per session: the token already holds the same value, signed. Access keys created from a session have no token of their own and still follow the latest login.

Details are in notes [195](https://github.com/aursu/minio/blob/master/fork/notes/195-sts-revocation-every-node.md), [196](https://github.com/aursu/minio/blob/master/fork/notes/196-openid-session-own-policy.md) and [198](https://github.com/aursu/minio/blob/master/fork/notes/198-revoke-uncached-sessions.md).
