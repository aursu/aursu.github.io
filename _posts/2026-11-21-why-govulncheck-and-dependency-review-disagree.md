---
layout: post
title: "Why govulncheck and GitHub's Dependency Review Disagree"
date: 2026-11-21 18:00:00 +0100
series: minio-fork
categories: minio go security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A dependency upgrade that cleared every govulncheck finding it targeted
  failed GitHub's Dependency Review twice. The two tools read different
  vulnerability databases, and one of them was missing a high-severity JWT
  advisory on MinIO's OpenID path.
---

Before the [MinIO](https://github.com/minio/minio) server could embed the full console, it had to catch up with the console's library versions, one group of libraries per pull request. The second group was [gRPC](https://grpc.io) and [OpenTelemetry](https://opentelemetry.io) ([#28](https://github.com/aursu/minio/pull/28)). gRPC 1.72 had two reachable findings, fixed in 1.83.1, and moving it changed 36 modules in `go.mod`. One of them was [go-jose](https://github.com/go-jose/go-jose), the library that parses signed JSON tokens and keys, which went from 4.1.0 to 4.1.4.

The fork's CI runs two checks on dependencies, and they answered differently.

[`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) reported what was expected: the gRPC, OpenTelemetry and go-jose findings it knew about were gone. [Dependency Review](https://github.com/actions/dependency-review-action), GitHub's check of every dependency a pull request changes, failed:

```
go.mod » github.com/go-jose/go-jose/v4@4.1.4 – Go JOSE: DoS when parsing JWKs that contain RSA keys (high severity)
  ↪ https://github.com/advisories/GHSA-mgcc-cww5-fp2q
go.mod » github.com/go-jose/go-jose/v4@4.1.4 – Go JOSE: Panic during CBC-HMAC processing (moderate severity)
go.mod » github.com/go-jose/go-jose/v4@4.1.4 – Go JOSE: Panics in JSON parsing (moderate severity)
```

## Two databases, not one

The tools do not share a source. `govulncheck` reads the [Go vulnerability database](https://pkg.go.dev/vuln/), and by default reports only vulnerable code that the program calls. Dependency Review reads the [GitHub Advisory Database](https://github.com/advisories), and matches version ranges, whether the code is called or not.

The three go-jose advisories had been published on GitHub almost a month earlier, on 27 and 28 October. The Go database had no entry for any of them. When I checked again for this post, weeks later, [OSV](https://osv.dev), which collects both databases, still listed only the three GitHub entries for go-jose 4.1.4.

So `govulncheck` had nothing to report. That does not mean the code was unreachable. go-jose reaches MinIO through the [`go-oidc`](https://github.com/coreos/go-oidc) library, which verifies OpenID Connect tokens by parsing the identity provider's signing keys, and the high-severity one is a denial of service in parsing exactly those keys. A second commit took go-jose 4.1.6, the first version with no known advisory.

## The second run, and an advisory the first run missed

The next run of Dependency Review flagged gRPC 1.83.1: a high-severity crash in gRPC's xDS *servers* on a request with no `:authority` or `Host` header. MinIO runs no gRPC server; it uses gRPC only as a client, through the etcd and Google Cloud libraries. That advisory was published on 8 September, months before the first run, and the first run had not reported it. I never found out why.

GitHub's dependency comparison for the pull request, the data the check uses, also listed an OpenTelemetry advisory for 1.45.0. Both fixes were patch releases, so I took gRPC 1.83.2 and OpenTelemetry 1.47.0 rather than argue about reachability. The third run was green.

## The check I run now

Dependency Review had missed an advisory once, so I stopped relying on its report alone. Before pushing, I now ask the GitHub database, with the [GitHub CLI](https://cli.github.com), about every module version the change touches:

```sh
gh api "/advisories?ecosystem=go&affects=<module>@<version>"
```

The query was first run against the three versions already known to be bad, and it reported all three; then against all 36 module versions the pull request changed, with no match. The later dependency changes do the same, each with one known-bad version as a positive control. The details are in [the note on the gRPC upgrade](https://github.com/aursu/minio/blob/master/fork/notes/08-grpc-otel.md).

The third group, [Prometheus](https://prometheus.io), cleared its own findings and passed Dependency Review on the first run. Its problem was one that no vulnerability check and no compiler could see.
