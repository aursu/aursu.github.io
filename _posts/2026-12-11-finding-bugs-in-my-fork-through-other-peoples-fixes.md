---
layout: post
title: "Finding Bugs in My Fork Through Other People's Fixes"
date: 2026-12-11 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's closed product publishes release notes, and three open forks publish
  their fixes. Read against my fork's code, they led to a dozen security fixes
  in two releases. How the items were sorted, and what the numbers were.
---

Upstream MinIO no longer fixes its open-source server. Its fixes now go into AIStor, the closed product. When I [forked MinIO](/minio-fork/2026/11/19/why-i-forked-minio.html), I treated AIStor as off limits. Its licence forbids reverse engineering, and I did not use it. That still holds for its code and its binaries.

On 10 December I drew the line more precisely. AIStor's public release notes and advisories are leads, like a bug report from anyone else. No AIStor code is copied, every fix is my own code, and each fix names its lead.

## Seventeen sets of release notes

AIStor publishes its release notes on [dl.min.io](https://dl.min.io/aistor/minio/release/notes/). Of its 59 releases, 17 came after RELEASE.2025-10-15T17-29-55Z, the last community release and the base of my fork. They run from October 2025 to September 2026.

Their security and bug-fix sections hold 598 items. The section names differ between releases ("Security Updates" in most, "Security Hardening" in one), and my first count missed a whole section because of that. I dropped 133 items about areas only AIStor has, such as RDMA, Iceberg tables and licensing. That left 465: 83 from security sections and 382 bug fixes.

Each item was checked against the fork's code. The verdicts: 185 present, 66 absent, 123 not applicable, 67 unclear, and 31 already fixed in the fork. Not every present bug needs a fix. I fix one only when it has a realistic trigger and a consequence that does not heal by itself.

One question needed settling first: was AIStor's new console the old MinIO console under a new name? Their public SBOM answered it without touching a binary. The console is `github.com/miniohq/aistor-console`, and 24 of its 38 direct dependencies are also direct dependencies of [my console fork](https://github.com/aursu/console). AIStor itself calls it "Legacy Console". So its console fixes are leads too.

## What the notes led to

The first three I confirmed by measurement held on the fork's latest release, aursu.13. Each was also open in upstream MinIO:

- a request could set the values its own policy conditions compared, which is the subject of the next post;
- a user allowed to copy from any bucket could copy objects out of `.minio.sys`, the server's internal bucket, which holds other users' secret keys in clear when there is no KMS;
- two site replication test endpoints answered anonymous requests, so with site replication set up, anyone could make every site send traffic to its peers.

They were fixed in aursu.14 on 11 December ([`2763430`](https://github.com/aursu/minio/commit/27634308c8e5f3d58aef4d1dd21b7226907548b8), [`6c66dab`](https://github.com/aursu/minio/commit/6c66dab7aedb9b24e89956fc608050d0adf7da42)). The fixes closed eleven of the notes' items. A recheck of the rest the next day put six more above the bar. They became five fixes in aursu.15: credentials shown by trace, server info and batch job descriptions, policy wildcards that cost exponential CPU, and encrypted zip indexes written in clear.

## The forks

The second source is the open forks that kept fixing MinIO: [pgsty/silo](https://github.com/pgsty/silo), [relvo-labs/granary](https://github.com/relvo-labs/granary) and [chainguard-forks/minio](https://github.com/chainguard-forks/minio). At first I cherry-picked their fixes. From late November I analysed each problem in my own code first, and used their fixes as a checklist. I took their code only where a piece was better, and the fork's notes say why.

A fix published for code I run makes the bug public, whether or not a CVE follows. So I go through all of the forks' commits, not a sample. Before aursu.19, on 18 December, that meant 475 pgsty/silo commits from 4 to 16 December. 228 of them touched code my fork shares and had a security-like title, and each of those was read against my code, with nine granary pull requests and two Chainguard commits.

Each one got a verdict. It was either "fixed here", with the note that fixed it, or "not affected", with the reason. Otherwise it got a priority from three questions: who can trigger it, what it gives them, and whether it is public.

Most were already fixed or did not apply. Four groups became fixes in aursu.19 on 20 December. One example: the server only ever added keys from an OpenID provider's key set, so a signing key the provider removed was accepted until the server restarted. pgsty fixed that in [`f983ffc`](https://github.com/pgsty/silo/commit/f983ffc872840e1231eebe300999afa37eb4eff7). My fix ([`c2b5131`](https://github.com/aursu/minio/commit/c2b51310fa7ee452a9e44298aeee64b1cba92c1f)) replaces the key set on each fetch. It keeps the last good set when the provider is down or sends a key that does not decode.
