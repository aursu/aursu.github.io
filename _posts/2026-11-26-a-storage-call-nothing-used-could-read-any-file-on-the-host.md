---
layout: post
title: "A Storage Call Nothing Used Could Read Any File on the Host"
date: 2026-11-26 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  An internode storage call that no MinIO code had used since 2024 still read
  any file the server could open. Removing it fixed the advisory; the same
  missing check in every other storage call allowed writes and deletes outside
  the drive as well.
---

In a distributed MinIO deployment, each node reaches the drives of the others through an internal storage API. [GHSA-xh8f-g2qw-gcm7](https://github.com/advisories/GHSA-xh8f-g2qw-gcm7) (CVE-2026-42600, rated moderate) concerns one call of that API, `ReadMultiple`.

## One call, any file

`ReadMultiple` takes a bucket, a prefix and a list of file names from its request body and joins them to the drive path with MinIO's `pathJoin`. That function resolves `..` and confines nothing. The request validator checks the URL and the form, not the body. So a bucket of `../` reads any file the server process can open and returns it in the response. In a container running as root, that is the whole filesystem.

The caller needs the internode token: a JWT signed with the root secret key. Every node has it, and so does anyone who has the root credentials. That limits the attacker to a compromised node or a leaked root key, but it changes what they get. Data access ends when the root credentials are rotated. TLS private keys, key-management secrets and `/etc/shadow` read from the host stay valid after the rotation.

## Remove it, don't validate it

Nothing in MinIO called `ReadMultiple` anymore. It arrived in 2022 with independent multipart uploads, and its last caller went away upstream in [`2e0fd2cba`](https://github.com/aursu/minio/commit/2e0fd2cba9fd96e75e98ce739ebc45674e89d543) in August 2024. The route, the handler, the client method and their types stayed behind: an attack surface with no use.

The public fixes split here. [pgsty/silo](https://github.com/pgsty/silo) removed the call. [relvo-labs/granary](https://github.com/relvo-labs/granary) kept it and checked its paths. I removed it as well ([`c08713634`](https://github.com/aursu/minio/commit/c08713634a501398e21f263f27127227c487ebe6)), with the helpers that only it used. Validating the paths would have kept dead code alive. And the obvious check to reuse, `getVolDir`, refused a volume only when it was exactly `""`, `.` or `..`. A volume of `bucket/../..` passed.

The regression test sends the old request by hand, so it does not depend on the removed types. On the old code it reads a file outside the drive; with the fix, the server answers that the call does not exist. That shipped in `aursu.2`.

## The same flaw in every other call

The weakness of `getVolDir` meant the advisory covered only one door. The storage calls over the internode websocket take volumes and paths from a message body as well, and no validator sees them. Several HTTP storage calls also read paths from the body. With the internode token, my tests on the old code read a file outside the drive, wrote new files and created directories there, moved a file out, and deleted it. A volume of `/` named the drive root itself, every bucket at once. No advisory covered any of this.

I checked it against a live two-node cluster, with the request sent through the real router and its middleware:

| `DeleteBulk` request | `aursu.2` | `aursu.3` |
|---|---|---|
| volume `.minio.sys`, path `../../victim` | file beside the drives deleted | `file access denied` |
| volume `/`, path `rootplant` | file in the drive root deleted | `volume access denied` |

The fix ([`4e157fea1`](https://github.com/aursu/minio/commit/4e157fea1edb33e0fab8ded8f4bf1ae3eeb69325), with the drive-root case in [`c5b291de4`](https://github.com/aursu/minio/commit/c5b291de40c841a7acea470204e80d0ae58c126a)) applies one rule: no `.` or `..` segment in any volume or path. It is the rule MinIO already applies to bucket and object names from clients, so it refuses nothing a node legitimately sends. granary's later fix for the same problem put checks in each handler as well. I put them only in the storage layer, the one place every route reaches, including local calls and any handler added later. granary's list of secondary paths, such as data directories and a walk's base directory, served as a checklist and matched mine.

This went out the same day in `aursu.3`. pgsty's fix refuses the drive-root alias too; the review of mine found it independently. The details are in notes [35](https://github.com/aursu/minio/blob/master/fork/notes/35-readmultiple-removed.md) and [36](https://github.com/aursu/minio/blob/master/fork/notes/36-storage-path-confinement.md).
