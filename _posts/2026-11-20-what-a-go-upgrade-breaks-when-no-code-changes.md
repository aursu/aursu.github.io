---
layout: post
title: "What a Go Upgrade Breaks When No Code Changes"
date: 2026-11-20 18:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Moving the MinIO console and server to Go 1.27 changed no product code, yet
  the linter refused to start and two tests failed. Each failure was a test or
  a tool that had depended on how an older Go behaved.
---

Moving the [MinIO](https://github.com/minio/minio) console and server from Go 1.23 and 1.24 to [Go](https://go.dev) 1.27 changed one line in each `go.mod`. No product code changed. Even so, the linter would not start, and the test suites failed in two places. None of these was a bug in MinIO. Each was a tool or a test that had relied on how an older Go behaved.

## The linter refuses a newer Go

[golangci-lint](https://golangci-lint.run) checks which Go it was built with, and refuses a module that targets a newer one. The server's pinned version was built with Go 1.26:

```
can't load config: the Go language version (go1.26) used to build
golangci-lint is lower than the targeted Go version (1.27.4)
```

There is no flag to override this, so the linter had to move to v2.15.0 in both repositories ([console #23](https://github.com/aursu/console/pull/23), [server #24](https://github.com/aursu/minio/pull/24)). In the console that was also the jump from golangci-lint 1 to 2, whose `staticcheck` runs many more checks by default. I kept the lint scope the console had before. The 17 style suggestions the extra checks reported in upstream code were not part of a toolchain change.

## Tests that knew too much about Go

Both test failures came from changes made in Go 1.26, so they appeared the first time the code met a toolchain at or above it.

In the server, `TestTrackingResponseWriter` set the unusual status 123, a 1xx code, and then wrote a response body. Since Go 1.26 the test recorder in [`net/http/httptest`](https://pkg.go.dev/net/http/httptest) refuses a body after 1xx, 204 or 304, as a real HTTP server does. The test only checks that MinIO's wrapper passes both calls through, so it now uses 299, still unusual and allowed a body ([`28872e5d`](https://github.com/aursu/minio/commit/28872e5d1f1d7b63e052e210dea27ba338b001fb)).

In the console, a test compared the error from `time.ParseDuration` with `reflect.DeepEqual` against `errors.New` with the same text. Go 1.26 gave that error a type of its own:

| Go | `%T` of the error | Text |
|---|---|---|
| 1.25.0 | `*errors.errorString` | `time: invalid duration "invalid"` |
| 1.26.0 | `*time.parseDurationError` | the same |

The text is the same, so the test now compares the messages ([`ead1bae0`](https://github.com/aursu/console/commit/ead1bae066a4cdb244535e2feac1eded134bb65a)).

## What the newer checks found

The newer [staticcheck](https://staticcheck.dev) inside the linter also reported things that had been true for years:

- **Dead code in the server's tests.** Three times, a result was appended to a slice right before `t.Fatalf`. Staticcheck now knows `t.Fatalf` does not return, so the value is never used. A comment said the append was needed for cleanup, but the directories come from `t.TempDir()`, which the testing package removes ([`e888882e`](https://github.com/aursu/minio/commit/e888882e786df5d13b6d4f2c062af5f228bf3c62)).
- **Settings Go ignores.** In the console, `tls.Config.PreferServerCipherSuites` has done nothing since Go 1.18, and `net.Dialer.DualStack` has been the default since Go 1.12. Both went, with no change in behaviour ([`bcd87884`](https://github.com/aursu/console/commit/bcd878849102418c95a90f6083ce8baf4a922741)).
- **A deprecated field I kept.** The admin library marks the service-account field `Comment` as deprecated in favour of `Description`. The console sends both, and removing `Comment` would change the request the server receives, so it stays, with a comment that says why.

The server's formatter also dropped redundant parentheses in 12 files; the syntax tree is the same. The full list for each repository is in [the console's note](https://github.com/aursu/console/blob/master/fork/notes/13-go-toolchain-1.27.md) and [the server's note](https://github.com/aursu/minio/blob/master/fork/notes/05-go-toolchain-1.27.md) on the toolchain.

With the toolchain settled, the console still had 13 findings in third-party modules. Clearing them showed how far a `replace` line in `go.mod` reaches.
