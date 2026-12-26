---
layout: post
title: "Passing an IP-Restricted Bucket Policy With One Header"
date: 2026-11-25 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO took the client address from X-Forwarded-For, X-Real-IP or Forwarded,
  from anyone, and used the entry the client writes itself. One header opened a
  bucket restricted to one network. Fixing it meant deciding which proxies to
  believe, and a later fix in the console nearly broke single sign-on.
---

The next fix on my list was [CVE-2026-33419](https://github.com/advisories/GHSA-jv87-32hw-hh99): LDAP logins that tell an attacker which accounts exist and never limit password guessing. The fix is a set of rate limits, and a rate limit counts failures per client address. Before I could count by address, I had to know whether the address was real. It was not.

## Whose address is it?

Behind a proxy, the TCP peer is the proxy, so the real client travels in a header: [`X-Forwarded-For`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-For), `X-Real-IP`, or the standard [`Forwarded`](https://www.rfc-editor.org/rfc/rfc7239) of RFC 7239. MinIO read all three, in that order, from any sender. From `X-Forwarded-For` it took the first entry. The code comment says why: "Only grab the first (client) address." But the first entry is the one the client writes. A proxy appends its peer to the end of the list and leaves the rest alone.

That address feeds the [`aws:SourceIp`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-sourceip) policy condition, the audit log and bucket notifications. I tested it on my first release, `aursu.1`, with a bucket that allowed anonymous reads only from `203.0.113.7` and a client on another network:

| request | `aursu.1` | with the fix |
|---|---|---|
| no header | 403 | 403 |
| `X-Forwarded-For: 203.0.113.7` | **200** | 403 |
| `X-Real-IP: 203.0.113.7` | **200** | 403 |
| `Forwarded: for=203.0.113.7` | **200** | 403 |

The advisory does not mention this, and the upstream code trusted the headers too, so the fix is my own.

## Believe only the proxies you name

The rule I settled on ([`62407e486`](https://github.com/aursu/minio/commit/62407e486ec57e0865f34e0b4749afe6c0fec6b9)): the client is the connection peer, unless the peer is a trusted proxy. Only then is the header read, from the right, past every trusted proxy, up to the first address that is not one. Everything to the left of that address was written by a sender I do not trust. The administrator lists the proxies in `api trusted_proxies` and names the one header they rewrite in `api trusted_proxy_header`. The server never guesses: a proxy that appends to `X-Forwarded-For` passes the client's own `X-Real-IP` through untouched.

The review found a trap in my first version. Loopback was the default list, because the embedded console and the SFTP and FTP servers call the S3 API over loopback and pass their own client in the header. Listing a load balancer replaced that default and silently lost those clients. The nodes of a cluster, which forward some admin requests to each other, were not trusted at all, so an `aws:SourceIp` condition failed on a forwarded request. Since [`907f75ef3`](https://github.com/aursu/minio/commit/907f75ef3d873a2410f4eea48c4fcc04332a772b), loopback and the cluster nodes are always trusted, and the list names only external proxies. A process on the host or a node can claim any address, but either one can already read the data.

`Forwarded` became the third choice, with a real parser for its quoting rules in place of the old regular expression. The scheme (`X-Forwarded-Proto` and `proto=`) now follows the same rule ([`047405246`](https://github.com/aursu/minio/commit/0474052469565420e2e7df098b19e002fc2a0778)). Before, a client could send `X-Forwarded-Proto: javascript` and get it back in a `Location` URL. All of it shipped in `aursu.2`.

## The console did the same, and the fix almost broke SSO

A week later I found the same flaw one layer up. The console took its user's address from the three headers, from anyone, first entry first, and passed it to the S3 API over loopback, which now trusted it. Any console user could again claim any address. Instead of copying the trust rules into the console, the server now rewrites the three headers in front of it with the address it resolves itself ([`6b6b6df9d`](https://github.com/aursu/minio/commit/6b6b6df9d59ce3bc43bd2686978b9f0535423689)).

The review caught what that rewrite cost. It wrote `Forwarded` as `for=<address>` and dropped `proto=https`. The console builds its single sign-on callback URL from that scheme. Behind a TLS proxy that reports the scheme only in `Forwarded`, the callback became `http://`, and an identity provider checking the redirect URI would refuse the login. I reproduced it with [Keycloak](https://www.keycloak.org/) and kept the scheme in [`e733c67dd`](https://github.com/aursu/minio/commit/e733c67dd89d15549722df9d4b9894089f7154db). Both fixes went out together in `aursu.7`, so no release carried the broken callback.

The reasoning and every live check are in notes [26](https://github.com/aursu/minio/blob/master/fork/notes/26-trusted-proxies.md), [33](https://github.com/aursu/minio/blob/master/fork/notes/33-trusted-internal-proxies.md), [74](https://github.com/aursu/minio/blob/master/fork/notes/74-console-client-address.md) and [77](https://github.com/aursu/minio/blob/master/fork/notes/77-console-forwarded-proto.md).
