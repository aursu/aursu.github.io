---
layout: post
title: "A replace in go.mod Only Works for You"
date: 2026-11-21 10:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Clearing the MinIO console's last vulnerability findings broke go mod tidy.
  Prometheus ships a one-line workaround for exactly that error, and it worked
  for the console. It would have broken every module that imports the console,
  starting with the MinIO server.
---

After the move to [Go](https://go.dev) 1.27 and two smaller library updates, the [MinIO](https://github.com/minio/minio) console had seven reachable vulnerability findings left, in three modules: [Prometheus](https://prometheus.io), [gRPC](https://grpc.io) and a compression library. The fix for all three was one `go get` of the fixed versions ([#28](https://github.com/aursu/console/pull/28)). Then `go mod tidy` failed:

```
github.com/go-openapi/swag/loading.test imports
  github.com/go-openapi/testify/enable/yaml/v2 imports
  github.com/go-openapi/testify/v2/assert/yaml: module github.com/go-openapi/testify/v2@latest
  found (v2.8.1), but does not contain package github.com/go-openapi/testify/v2/assert/yaml
```

## How Prometheus pulled in a broken test

The console does not use Prometheus directly. It reaches one small Prometheus package through `prom2json`, a metrics converter that two MinIO libraries pull in, so Prometheus is an indirect dependency. The four Prometheus advisories are about the Prometheus *server*, which the console never runs, but they name no specific functions, so [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) counts any call into the module as reachable. Updating it was the only way to a clean scan without a list of exceptions.

Prometheus 0.311.3 requires newer versions of the [go-openapi](https://github.com/go-openapi) libraries, which the console's REST API is generated with. Go's version selection then chose `go-openapi/swag` 0.25.4. That version's tests use a small helper module, `testify/enable/yaml/v2`, at a version that imports a package of `go-openapi/testify/v2`. Other go-openapi modules require a newer `testify/v2`, so Go selected that one, and the newer releases no longer have the package. `go mod tidy` also loads the tests of dependencies, so it failed, although nothing the console builds needs that test.

## The workaround that only works at home

Prometheus hit the same error and fixed it in its own `go.mod`:

```
// Pin github.com/go-openapi/testify/v2 to v2.0.2 because newer versions no
// longer provide assert/yaml. This is still required by
// github.com/go-openapi/testify/enable/yaml/v2.
replace github.com/go-openapi/testify/v2 => github.com/go-openapi/testify/v2 v2.0.2
```

I copied the line into the console's `go.mod`, and tidy, the build and the tests passed.

But a [`replace` directive](https://go.dev/ref/mod#go-mod-file-replace) applies only in the main module, the one being built. When another module imports the console, the console's `replace` lines are ignored. The console is imported by exactly such a module: the MinIO server, which embeds it. Two of the console's own CI jobs build the server with the console under test, so I did locally what they do: the server's master, a `replace` pointing at this branch, `go mod tidy`. It failed with the same error.

So the workaround would have broken those two jobs at once. Later, the server would have needed the same `replace` to embed the console, and so would every other module that ever imports it. A fix that has to be copied into every consumer is not a fix for the library.

## The fix that travels

The helper module had already been fixed upstream: its v2.7.0 imports a different package, one that newer `testify/v2` releases have. `swag` 0.29.2 asks for that version. Requesting swag 0.29.2 in the same `go get` made tidy pass with no `replace` at all, and the same reproduction against the server tidied and built.

It had a price. swag 0.25 and later deprecate the helper functions in its root package, and the linter fails on deprecated calls. The rewrite was mechanical, `gofmt -r` over 17 hand-written files and 96 call sites, mostly `swag.String(x)` becoming `conv.Pointer(x)` ([`ceeb0566`](https://github.com/aursu/console/commit/ceeb0566fa90abe057218a6e0fa207bff88c31d5)). One detail needed care: `conv.Pointer` is generic, and with an untyped constant it infers `*int`, so the sites that wanted `*int32` or `*uint` carry the type explicitly.

After #28 the console's vulnerability scan reported zero reachable findings, and its CI was green. Every version and the rejected variant are in [the note on that change](https://github.com/aursu/console/blob/master/fork/notes/16-prometheus-grpc-compress.md).

The server was next, and its first obstacle was not a dependency but a code generator.
