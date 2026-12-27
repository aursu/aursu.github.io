---
layout: post
title: "Secrets Handed Out by Trace, Server Info and Batch Jobs"
date: 2026-12-12 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's built-in diagnostics policy is meant for watching a server. It also
  showed other users' issued secret keys, webhook tokens and database
  passwords. Batch job descriptions, encrypted zip indexes and policy
  wildcards had problems of their own.
---

The [items in AIStor's release notes](/minio-fork/2026/12/11/finding-bugs-in-my-fork-through-other-peoples-fixes.html) that I rechecked on 12 December turned up five fixes. Four are leaks: credentials shown to accounts that should only watch the server, or stored where nobody should read them. The fifth let one bucket policy burn the server's CPU. All five went out the same day in aursu.15, and all of them were open in upstream MinIO too.

## What a diagnostics account could read

MinIO ships a built-in `diagnostics` policy. It includes `admin:ServerTrace` and `admin:ServerInfo`, meant for support staff and monitoring.

**The trace.** A `diagnostics` user running `mc admin trace --all -v` got the `SecretAccessKey` and `SessionToken` that STS had just issued to another user, in the response body. It also got that user's session token in every request it signed later, and every `Authorization` signature. Presigned URLs appeared with their signatures, and such a URL rebuilt from the trace can be replayed for as long as it is valid, up to seven days. By the code, LDAP passwords and identity tokens sent in STS form bodies were traced as well. Only an LDAP password in the query string had been redacted.

STS calls are now traced without their bodies, except errors ([`abe0c77`](https://github.com/aursu/minio/commit/abe0c775739a96991816d2361dc407f5cc8154b6)). Signatures, session tokens, passwords, identity tokens and the SSE-C key headers show as `*REDACTED*`. An `Authorization` header keeps its scheme, access key and signed header names, which is what support needs.

**Server info.** `mc admin info` listed every `MINIO*` environment variable. It redacted a fixed list of names and anything containing `password` or ending in `key`. A `diagnostics` user saw, in clear, the auth tokens of audit and logger webhooks, the NATS token, and a Postgres connection string with its password. The MinIO Operator passes a Tenant's configuration as environment variables, so these values are there in any Operator deployment that configures notifications this way. With `_MINIO_SERVER_DEBUG=on`, the start-up log printed the same values, and logs are read by more people than the environment.

Every value is now `*** EXISTS, REDACTED ***`, and the debug log prints names only ([`a26b5b0`](https://github.com/aursu/minio/commit/a26b5b01c09fc812bacb6cdab73fcc4f6f78e098)). Redacting by each setting's "secret" flag would have been more code, and it fails open for any variable the flags do not describe.

## Batch jobs and zip indexes

**Batch job descriptions.** A user allowed to describe batch jobs got a replication job's source and target secret keys, its session token and the notification token in clear. For key rotation jobs nothing was redacted at all. These fields are now redacted, while access keys and endpoints stay ([`cefaf06`](https://github.com/aursu/minio/commit/cefaf06ea4dac1293e8aa4d87f9ff1194e4a4c00)).

**Encrypted zip archives.** For the zip extension, the server keeps an index of an archive's entries, with their names, sizes and offsets, next to the object on every drive. GET and HEAD stored it encrypted. Listing inside an SSE-S3 or SSE-KMS archive, or uploading one with `x-minio-extract`, stored it in clear. One listing put both entry names of a test archive in clear on all four drives, and they stayed there until the object was rewritten. The content was encrypted, but its table of contents was not.

The index is now encrypted on every path, inside the one function every path calls ([`dd42e41`](https://github.com/aursu/minio/commit/dd42e413ffa1bdd7ab7e9a2e18c5c6743a26f48a)). With SSE-C, where the server has no key, it is not stored. A clear index left by an older release is replaced the next time the archive is read.

## One policy that burned the CPU

The fifth fix was not a leak. Policy wildcards were matched by trying every way to place the stars. A user allowed to set a policy on its own bucket could allow anonymous reads of a resource like `bucket/*a*a…*a*b` with ten stars. An anonymous GET of a 40-byte key never matched, and took about 20 seconds to say so. The server kept matching after the client gave up: four GETs dropped after three seconds still kept both CPUs busy 20 seconds later. The policy is stored with the bucket, so a restart does not end it.

The last upstream release of `minio/pkg` still has the same recursion. My fork of it, [aursu/minio-pkg](https://github.com/aursu/minio-pkg), matches in time proportional to the key length times the pattern length, with the same answers. The same GET is refused in 0.005 seconds ([`a0782ca`](https://github.com/aursu/minio/commit/a0782ca788cf7827afd92490a35cd76f97a9883e)). Capping the number of stars when a policy is saved would not have helped policies already stored.

Details are in the fork's notes 141 to 145, starting with [142](https://github.com/aursu/minio/blob/master/fork/notes/142-trace-credentials.md).
