---
layout: post
title: "Why I Forked MinIO (and Why the Full Console Still Compiled)"
date: 2026-11-19 10:00:00 +0100
series: minio-fork
categories: minio infrastructure engineering
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO archived its community repositories, stripped the web console, pulled
  public container images, and stopped shipping security fixes outside AIStor.
  Here is how I checked whether a fork was feasible and measured the starting
  baseline on Day 1.
---

In spring 2025 the web console built into [MinIO](https://github.com/minio/minio) shrank to an object browser. User and policy management, bucket settings, monitoring, server configuration and SSO login all left the UI. By autumn 2026 the rest had followed:

- the `minio/minio` and `minio/mc` images were gone from [Docker Hub](https://hub.docker.com) and [Quay](https://quay.io);
- `dl.min.io` answered every community download with `410 Gone`: *"These files are no longer served from this site"*;
- the repositories were archived, and seven published server vulnerabilities, two of them critical, were fixed only in the closed-source AIStor.

On November 19, 2026 I forked it: [`aursu/minio`](https://github.com/aursu/minio), with the [`console`](https://github.com/aursu/console) and its UI library [`mds`](https://github.com/aursu/mds). [`mc`](https://github.com/aursu/mc), the Kubernetes [`operator`](https://github.com/aursu/operator) and the [`docs`](https://github.com/aursu/docs) followed within weeks.

The first question was what it would cost to get the full console back. The stripped console had lost hundreds of files. If the server had been cut to match, restoring the UI would mean porting all of them forward.

## The server was never touched

The console is not in the server repository at all. It is a separate [Go](https://go.dev) module, `github.com/minio/console`, which carries a compiled [React](https://react.dev) bundle, and the server imports it in three files. So I compared the last release with the full console, `RELEASE.2025-04-22T22-12-26Z`, with the last community release, `RELEASE.2025-10-15T17-29-55Z`. The findings are in the [feasibility report](https://github.com/aursu/minio/blob/master/fork/reports/01-feasibility.md) and in a [note on where the console ends and the server begins](https://github.com/aursu/minio/blob/master/fork/memory/console-module-boundary.md):

| | April 2025, console `v1.7.6` | October 2025, stripped console |
|---|---|---|
| Console Go files | 795 | 231 |
| Console UI source files | 337 | 129 |
| Server imports and call sites | identical | identical |
| Admin, S3, STS routes removed | none | none |
| [`madmin-go`](https://github.com/minio/madmin-go) admin client | `v3.0.109` | `v3.0.109` |

Nothing on the server side had been removed. The server even still builds the OIDC provider configuration for the console, in `buildOpenIDConsoleConfig()`; the stripped console just ignores it.

That suggested an experiment on a copy of upstream `master` ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)):

```sh
go get github.com/minio/console@v1.7.6
go mod tidy
```

It compiled, with no change to the server code.

So the plan ran the other way round. Instead of porting the deleted files forward, I could start from the complete `v1.7.6` console and carry over the few fixes and dependency bumps made after it. Everything the server gained between April and October, fixes to OIDC, STS and LDAP among them, stays.

## What I was starting from

Forking also means owning what upstream left unfixed. Before changing anything, I measured that on the untouched tree:

- **Seven open server CVEs.** No community patch exists for any of them, and AIStor was off limits: its licence forbids reverse engineering, and I did not use it. Five I later closed with public fixes from another community fork, [`relvo-labs/granary`](https://github.com/relvo-labs/granary). The other two, in LDAP login and in a storage RPC, I fixed in my own code.
- **71 reachable vulnerabilities in Go dependencies**, according to [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck). Every one already had a fixed release: a newer Go toolchain and dependency bumps would clear them. Putting the old console back added none.
- **A noisy npm audit.** [`yarn npm audit`](https://yarnpkg.com/cli/npm/audit) found 278 advisories in the console's lockfile, 99 of them "in production". Most of those are build tooling that the project lists as a runtime dependency. Four packages actually reach the browser.

The numbers behind each line, CVE by CVE and module by module, are in the [baseline report](https://github.com/aursu/minio/blob/master/fork/reports/03-baseline.md). Where each CVE is fixed now, and since which release, is on the [security fixes page]({{ '/minio-fork/security/' | relative_url }}).

Next, I needed MinIO's unit tests to run in [Docker](https://www.docker.com) against that untouched baseline, and that had two traps of its own.
