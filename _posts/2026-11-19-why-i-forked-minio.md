---
layout: post
title: "Why I Forked MinIO (and Why the Full Console Still Compiled)"
date: 2026-11-19 10:00:00 +0100
series: minio-fork
categories: minio infrastructure engineering
description: >-
  MinIO archived its community repositories, stripped the web console, pulled
  public container images, and stopped shipping security fixes outside AIStor.
  Here is how I checked whether a fork was feasible and measured the starting
  baseline on Day 1.
---

Between spring 2025 and autumn 2026, running community [MinIO](https://github.com/minio/minio) became untenable for three reasons:

1. **The web console was stripped down.** Between `RELEASE.2025-04-22T22-12-26Z` and `RELEASE.2025-10-15T17-29-55Z`, the embedded console dropped from `v1.7.6` to a minimal `v2.0.x` ("object-browser"). Account and policy management, bucket administration, monitoring, server configuration, and OIDC/SSO login were all removed from the UI.
2. **Public distribution channels shut down.** Pulling `minio/minio` or `minio/mc` from [Docker Hub](https://hub.docker.com) returned `404`; [Quay](https://quay.io) stopped serving them; `dl.min.io` answered community downloads with `HTTP 410 Gone` (*"These files are no longer served from this site"*).
3. **Security fixes moved to AIStor only.** Seven server CVEs disclosed after October 2025 — including two critical ones (`CVE-2026-33322` OIDC JWT algorithm confusion and `CVE-2026-33419` LDAP authentication hardening) — were fixed only in closed-source AIStor, while `minio/minio` and `minio/mc` were archived.

On **November 19, 2026**, I started maintaining my own open-source fork under [`github.com/aursu/minio`](https://github.com/aursu/minio) and its companion repositories ([`console`](https://github.com/aursu/console), [`mds`](https://github.com/aursu/mds), [`mc`](https://github.com/aursu/mc), [`operator`](https://github.com/aursu/operator), and [`docs`](https://github.com/aursu/docs)).

Before changing any [Go](https://go.dev) code, I needed to know if bringing back the full console meant fighting a 400-file merge conflict.

---

## The console was stripped outside the server

My first check was how much of the console removal had touched the MinIO server itself ([`fork/reports/01-feasibility.md`](https://github.com/aursu/minio/blob/master/fork/reports/01-feasibility.md)). The answer: none of it.

MinIO's web UI does not live in the server repository. It is a separate Go module — `github.com/minio/console` — that embeds a compiled [React](https://react.dev) bundle and is wired into the server in three files (`cmd/api-router.go`, `cmd/common-main.go`, `cmd/globals.go`).

Comparing `RELEASE.2025-04-22T22-12-26Z` (the last full-console server) with `RELEASE.2025-10-15T17-29-55Z` (the last community release before archiving):

| Dimension | `RELEASE.2025-04-22` (`console v1.7.6`) | `RELEASE.2025-10-15` (`console v2.0.4`) |
|---|---|---|
| Console Go files | 795 | 231 |
| Console UI source files | 337 | 129 |
| Server import set & call sites | Identical | Identical |
| Admin / S3 / STS routes removed | None | None |
| `madmin-go/v3` version | `v3.0.109` | `v3.0.109` |

Even `buildOpenIDConsoleConfig()` in `cmd/common-main.go` was still there, building OIDC provider configs that the minimal console ignored.

Swapping `github.com/minio/console` back to `v1.7.6` in a scratch copy of upstream `master` ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)) compiled with zero server code changes within 3 minutes.

That made the plan much simpler. Instead of porting ~420 deleted files forward into `v2.0.4`, I could start from the complete `v1.7.6` console and carry forward only the small set of post-`v1.7.6` bug fixes and dependency bumps. Meanwhile, every server fix shipped between April and October 2025 (OIDC, STS, LDAP) stayed in place.

---

## The baseline

Before changing any code, I scanned the untouched upstream tree ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)) to see what I was starting from ([`fork/reports/03-baseline.md`](https://github.com/aursu/minio/blob/master/fork/reports/03-baseline.md)):

- **Go dependencies ([`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) under [Go 1.24.13](https://go.dev/doc/devel/release#go1.24.0)):** 71 reachable vulnerabilities across the standard library (~33) and 9 modules (`x/crypto`, `amqp091-go`, `x/net`, `prometheus`, `grpc`, `otel`, `x/text`, `go-jose`, `paho.mqtt`, `klauspost/compress`). Downgrading the console back to `v1.7.6` added zero new reachable Go findings.
- **Server CVEs:** 7 open advisories (`CVE-2026-33322`, `CVE-2026-33419`, `CVE-2026-40344`, `CVE-2026-41145`, `CVE-2026-34204`, `CVE-2026-39414`, `CVE-2026-42600`) with no upstream community patches. Each one needed its own fix and tests, written from scratch without using or reverse-engineering AIStor.
- **Console UI ([`yarn npm audit`](https://yarnpkg.com/cli/npm/audit) on `v1.7.6`):** 278 advisories in the lockfile (99 in the production tree, including 4 critical and 39 high, pinned to [Node.js](https://nodejs.org) 18 and [Yarn](https://yarnpkg.com) 4.4.0).

I also mirrored the reference test images into `ghcr.io/aursu/minio/*` while they could still be pulled and verified: [Dex](https://dexidp.io) (`dex:latest`) and [OpenLDAP](https://www.openldap.org) (`openldap:latest`), needed by IAM/SSO integration tests, plus copies of the last official community `minio` (`RELEASE.2025-03-12T18-04-18Z`, embedding `console v1.7.6`) and `mc` (`RELEASE.2025-08-13T08-35-41Z`). I pushed all 523 upstream release tags to `aursu/minio` as well, so historical commits stayed addressable by tag.

Next, I needed a reliable way to run MinIO's unit tests in [Docker](https://www.docker.com) against that untouched baseline — which turned out to have two traps of its own.
