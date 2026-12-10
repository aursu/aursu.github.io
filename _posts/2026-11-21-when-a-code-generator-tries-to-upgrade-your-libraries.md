---
layout: post
title: "When a Code Generator Tries to Upgrade Your Server's Libraries"
date: 2026-11-21 12:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Moving the MinIO server to Go 1.27 changed no library it links. Then a code
  generator failed, and the obvious fix would have upgraded the server's
  cryptography and networking libraries to repair a build tool.
---

The [MinIO](https://github.com/minio/minio) server was built with [Go](https://go.dev) 1.24.8. On that toolchain, [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) found 84 vulnerabilities reachable from the server's code, 43 of them in Go's standard library. As with the console, the plan was to change only the `toolchain` line of `go.mod` to Go 1.27.4 and leave every library where it was ([#24](https://github.com/aursu/minio/pull/24)).

That part worked. The 43 standard-library findings disappeared, and `go.sum`, the record of every library the server links, did not change. The new linter versions asked for a few small fixes in unchanged code. Then `go generate` failed:

```
stringer: internal error: package "context" without types was imported from "command-line-arguments"
cmd/api-errors.go:81: running "stringer": exit status 1
```

## Where the generator came from

[`stringer`](https://pkg.go.dev/golang.org/x/tools/cmd/stringer) writes the `String()` methods for Go constants; MinIO uses it in 19 places. Since an upstream change in April 2025 ([`f0137495`](https://github.com/aursu/minio/commit/f01374950ff17a661e5fb74b68b4637cf6cddafe)), it is installed through the `tool` block of `go.mod`, a Go 1.24 feature for tracking build tools with the module itself.

A tool listed there is built from the module's own dependency graph. For `stringer`, that meant the version of `golang.org/x/tools` the server already required, v0.32.0, from before Go 1.27 existed, and it cannot read Go 1.27's standard library. I tried each release: x/tools v0.32 to v0.44 fail, v0.45.0 and later work.

## The obvious fix, and what it would have moved

Raising x/tools in `go.mod` is one command. But that is the same graph the server is built from, and every working x/tools needs newer versions of the `golang.org/x` libraries the server links:

- v0.45.0, the smallest working version, pulls x/net 0.54, which does not compile here: under Go 1.27 it builds its old HTTP/2 code only with an opt-in tag, and the [gRPC](https://grpc.io) library in the server uses a constant from that code;
- v0.53.0 compiles, but moves x/crypto from 0.37 to 0.59, x/net from 0.39 to 0.63, x/text and four more, and raises the server's `go` line to 1.26.

The first version of the pull request did exactly that. It built, it passed the tests, and it closed 20 more findings. But it changed the cryptography and networking code of a storage server as a side effect of fixing a generator. A change like that deserves its own pull request and its own review, so I split it out.

## The fix: install the generator outside the module

`stringer` left the `tool` block. `main.go` already had upstream's line that installs the listed tools, and one line now follows it:

```go
//go:generate go install tool
//go:generate go install golang.org/x/tools/cmd/stringer@v0.53.0
```

`go install` with an explicit `@version` builds the program outside the current module, so x/tools v0.53.0 and everything it needs never enter the server's graph. `go.sum` stayed unchanged, and `go version -m` on the installed binary confirms which x/tools it was built from.

The new `stringer` writes its output slightly differently. All 19 generated files were regenerated and committed: the code differs, the result for every value is the same. The repository's own generated-code check compares only the [msgp](https://github.com/tinylib/msgp) output and `go.sum`, so it would not have noticed if they were left stale.

Every step and the numbers are in [the note on the toolchain](https://github.com/aursu/minio/blob/master/fork/notes/05-go-toolchain-1.27.md).

The library upgrade I had split out came as a pull request of its own the same afternoon, and its review found something a generator fix would have carried in without anyone looking: under Go 1.27, part of the networking library stops being its own code.
