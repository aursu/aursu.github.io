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

Between spring 2025 and autumn 2026, running community [MinIO](https://github.com/minio/minio) became untenable for three reasons:

1. **The web console was stripped down.** Between `RELEASE.2025-04-22T22-12-26Z` and `RELEASE.2025-10-15T17-29-55Z`, the embedded console dropped from `v1.7.6` to a minimal `v2.0.x` ("object-browser"). Account and policy management, bucket administration, monitoring, server configuration, and OIDC/SSO login were all removed from the UI.
2. **Public distribution channels shut down.** Pulling `minio/minio` or `minio/mc` from [Docker Hub](https://hub.docker.com) returned `404`; [Quay](https://quay.io) stopped serving them; `dl.min.io` answered community downloads with `HTTP 410 Gone` (*"These files are no longer served from this site"*).
3. **Security fixes moved to AIStor only.** Eight server CVEs were published after October 2025. One was already fixed in the last community code; the other seven — including two critical ones (`CVE-2026-33322`, OIDC JWT algorithm confusion, and `CVE-2026-33419`, user enumeration and unlimited password guessing through LDAP STS) — were fixed only in closed-source AIStor, while `minio/minio` and `minio/mc` were archived.

On **November 19, 2026**, I started maintaining my own open-source fork under [`github.com/aursu/minio`](https://github.com/aursu/minio), together with the console and its UI library ([`console`](https://github.com/aursu/console), [`mds`](https://github.com/aursu/mds)). Over the following weeks [`mc`](https://github.com/aursu/mc), the Kubernetes [`operator`](https://github.com/aursu/operator), and the [`docs`](https://github.com/aursu/docs) joined them.

Before changing any [Go](https://go.dev) code, I needed to know if bringing back the full console meant porting some 400 deleted files forward.

---

## The console was stripped outside the server

My first check was how much of the console removal had touched the MinIO server itself ([`fork/reports/01-feasibility.md`](https://github.com/aursu/minio/blob/master/fork/reports/01-feasibility.md)). The answer: none of it.

MinIO's web UI does not live in the server repository. It is a separate Go module — `github.com/minio/console` — that embeds a compiled [React](https://react.dev) bundle and is wired into the server in three files (`cmd/api-router.go`, `cmd/common-main.go`, `cmd/globals.go`).

Comparing `RELEASE.2025-04-22T22-12-26Z` (the last full-console server) with `RELEASE.2025-10-15T17-29-55Z` (the last community release before archiving):

| Dimension | `RELEASE.2025-04-22` (`console v1.7.6`) | `RELEASE.2025-10-15` (`object-browser v2.0.4`) |
|---|---|---|
| Console Go files | 795 | 231 |
| Console UI source files | 337 | 129 |
| Server import set & call sites | Identical | Identical |
| Admin / S3 / STS routes removed | None | None |
| [`madmin-go/v3`](https://github.com/minio/madmin-go) version | `v3.0.109` | `v3.0.109` |

The October server pins the stripped console by a pseudo-version, `v1.7.7-0.20250905210349-2017f33b26e1`, which is the code released as `object-browser v2.0.4`. Even `buildOpenIDConsoleConfig()` in `cmd/common-main.go` was still there, building OIDC provider configs that the minimal console ignored.

Swapping `github.com/minio/console` back to `v1.7.6` in a scratch copy of upstream `master` ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)) — a `go get` and a `go mod tidy` — compiled with zero server code changes.

That made the plan much simpler. Instead of porting ~420 deleted files forward into `v2.0.4`, I could start from the complete `v1.7.6` console and carry forward only the small set of post-`v1.7.6` bug fixes and dependency bumps. Meanwhile, every server fix shipped between April and October 2025 (OIDC, STS, LDAP) stayed in place.

---

## The baseline

Before changing any code, I scanned the untouched upstream tree ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)) to see what I was starting from ([`fork/reports/03-baseline.md`](https://github.com/aursu/minio/blob/master/fork/reports/03-baseline.md)):

- **Go dependencies ([`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) under [Go 1.24.13](https://go.dev/doc/devel/release#go1.24.minor)):** 71 reachable vulnerabilities in the standard library and third-party modules such as `x/crypto`, `x/net`, `amqp091-go`, `prometheus` and `grpc`. Every one had a fixed version: a newer Go toolchain or a dependency bump. Downgrading the console back to `v1.7.6` added zero new reachable Go findings.
- **Server CVEs:** 7 open advisories (`CVE-2026-33322`, `CVE-2026-33419`, `CVE-2026-40344`, `CVE-2026-41145`, `CVE-2026-34204`, `CVE-2026-39414`, `CVE-2026-42600`) with no upstream community patches. `govulncheck` does not report them, because it skips the module it scans; they come from the advisories. Each needed a fix and tests in the fork, and none could come from AIStor: its licence forbids reverse engineering, and I did not use it. Five of them I later closed by cherry-picking public fixes from another community fork, [`relvo-labs/granary`](https://github.com/relvo-labs/granary), after comparing the candidates; the LDAP and storage RPC ones I fixed in my own code.
- **Console UI ([`yarn npm audit`](https://yarnpkg.com/cli/npm/audit) on `v1.7.6`, [Node.js](https://nodejs.org) 18, [Yarn](https://yarnpkg.com) 4.4.0):** 278 advisories in the lockfile. Yarn counted 99 of them, 4 critical and 39 high, in the production tree, but that count is inflated: the project lists its build tool, `react-scripts`, as a runtime dependency, which drags `tar`, `glob` and `minimatch` along. What actually reaches the browser bundle came down to four packages: `react-router`, `jspdf` with `canvg`, `lodash`, and `decode-uri-component`.

I also copied the reference test images into `ghcr.io/aursu/minio/*`: [Dex](https://dexidp.io) (`dex:latest`) and [OpenLDAP](https://www.openldap.org) (`openldap:latest`), needed by IAM/SSO integration tests and still served from Quay, plus the last official community `minio` and `mc` images. The server image is `RELEASE.2025-03-12T18-04-18Z`, not the April release: it is the last server image MinIO published at all. It still embeds `console v1.7.6`, so it shows how the restored console should behave. The `mc` image is `RELEASE.2025-08-13T08-35-41Z`. I pushed all 523 upstream tags to `aursu/minio` as well, so historical commits stayed addressable by tag.

Next, I needed a reliable way to run MinIO's unit tests in [Docker](https://www.docker.com) against that untouched baseline — which turned out to have two traps of its own.
