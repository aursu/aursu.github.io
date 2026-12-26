---
layout: post
title: "When the OpenID Provider Is Down, Only Root Gets In"
date: 2026-12-08 10:00:00 +0100
series: minio-fork
categories: minio iam
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A MinIO server that started while its OpenID provider was unreachable served
  S3 to root alone. Built-in users, service accounts and the console all waited
  for a provider they do not use. Letting IAM start without it took three
  changes.
---

MinIO can let users sign in through an OpenID provider such as [Keycloak](https://www.keycloak.org/). At start-up, the server fetches the provider's discovery document while it loads its identity and access management (IAM). If the provider does not answer, the server retries, and the whole IAM waits with it.

## Measured during an outage

I ran four servers with an OpenID stub, stopped the stub, and restarted first one server and then all four. A server started while the provider was down served S3 to root only:

- built-in users and service accounts got 503, "IAM sub-system not initialized yet";
- `/minio/health/cluster` answered 503;
- the console did not listen at all.

That lasted as long as the provider was down. With every server restarted during an outage, only root through S3 was left. None of the accounts that failed had anything to do with OpenID. Upstream has the same loop.

## IAM first, OpenID in the background

The server now tries OpenID once at start-up. If the provider does not answer, users, service accounts, policies and the console come up without it, and OpenID is retried in the background ([`f66511ac7`](https://github.com/aursu/minio/commit/f66511ac74ff0a475838907e21a89bcc3f40b390)). While it is pending, OpenID logins get the same 503 "please try again" answer they got before. LDAP and the authorization plugin stay in the blocking start-up path. LDAP needs no network at that point, and without the authorization plugin requests would be checked against the built-in policies instead of the external ones.

Two things had to change for that. About twenty readers across STS, the admin API, the console and site replication read the OpenID configuration without the IAM lock. A late plain assignment would race with them, so the configuration and the role map are now atomic pointers, replaced whole and never changed in place.

The console had its own copy. It builds its single sign-on providers when it starts, so a console that started during the outage showed only the password form until the server restarted. The server now hands the providers to the console when OpenID comes up ([`af8c21a06`](https://github.com/aursu/minio/commit/af8c21a064d2812164f13e57ec7519fd7871e0db)). In my test all four consoles showed the SSO button again within seconds of the provider returning, without a restart.

## A 503 turned into a 403

A review found what the first version cost. Credentials issued earlier through OpenID with a role found no role in the map while OpenID was pending, and were denied with 403 `AccessDenied` by a server that reported itself healthy. Before, they had received a 503 that clients retry. A clean refusal is worse than a retriable wait, because clients give up on it.

The provider is needed to issue a credential, because its keys validate the ID token. It is not needed to authorize a credential the server signed itself. Role names are derived from configuration the server already has, so they can be read without asking the provider ([`73967c8e2`](https://github.com/aursu/minio/commit/73967c8e2903af1c3d45b9478fcd4fe92994343e)). Those credentials keep working during an outage, as they do on a server that was already running when the provider went away.

| during a provider outage, server restarted | `aursu.9` | `aursu.10` | `aursu.11` |
|---|---|---|---|
| built-in users, service accounts | 503 | 200 | 200 |
| console | not listening | password form, SSO when the provider returns | the same |
| new OpenID login | 503, retry | 503, retry | 503, retry |
| earlier OpenID credential with a role | 503 | **403** | 200 |

The first two changes shipped in `aursu.10` and the role fix in `aursu.11` the next day. Details in [note 111](https://github.com/aursu/minio/blob/master/fork/notes/111-iam-without-openid-provider.md) and [note 115](https://github.com/aursu/minio/blob/master/fork/notes/115-openid-roles-without-provider.md).
