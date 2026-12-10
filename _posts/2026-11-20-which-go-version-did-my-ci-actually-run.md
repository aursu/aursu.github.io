---
layout: post
title: "Which Go Version Did My CI Actually Run?"
date: 2026-11-20 14:00:00 +0100
series: minio-fork
categories: minio go ci
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Moving the MinIO console to Go 1.27 was meant to be a one-line change in
  go.mod. Twice, CI ran a different Go than the one that line named, and the
  second time almost every job passed anyway.
---

The restored [MinIO](https://github.com/minio/minio) console was built with [Go](https://go.dev) 1.23. On that toolchain, [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) reported 65 vulnerabilities that the console's code actually reaches, 52 of them in Go's own standard library. Built with Go 1.27, the standard library had none left.

A Go module names its Go version in two lines of `go.mod`. `go 1.23` is the oldest language version the code needs; every module that imports the console inherits it as a minimum, and the MinIO server is one of them. `toolchain go1.23.6` is the Go the module prefers to be built with. Only the second line had to move, so the change was meant to be one line: `toolchain go1.27.4` ([#23](https://github.com/aursu/console/pull/23)).

On my machine everything passed. CI disagreed, and the reason took two pull requests to get right.

## The first surprise: the vulnerability scan could not start

The scan job did not report the 13 remaining findings in third-party modules. It failed while loading packages, with errors inside Go 1.27's own source:

```
src/math/rand/v2/rand.go:213:17: method must have no type parameters
src/net/url/url.go:1348:8: new(*u) requires go1.26 or later
```

The job log showed why. [`actions/setup-go`](https://github.com/actions/setup-go) v5, told to read `go.mod`, installed the *language* line: `Acquiring 1.23.12`. The `go` command then saw `toolchain go1.27.4`, downloaded that release and switched to it. That is Go's default behaviour, `GOTOOLCHAIN=auto`. The build steps ran on 1.27, but the `go` that other tools found on `PATH` was still 1.23, and `govulncheck` asked it to type-check the standard library of Go 1.27.

On my machine the checks ran in the official `golang:1.27.4` image. Those images set `GOTOOLCHAIN=local`, which turns the switching off, so the mismatch could not happen there. #23 fixed the scan job by putting the toolchain's own `go` first on `PATH`.

## The second surprise: green on the wrong Go

The real fix was setup-go v6, which installs the toolchain line directly from the runner's cache and sets `GOTOOLCHAIN=local` for the rest of the job ([#24](https://github.com/aursu/console/pull/24)). Ten jobs without setup-go still downloaded Go 1.27: the Makefile asks `go env GOPATH`, and the runner's preinstalled Go switched toolchains just to print a path.

Its first run also showed the cost of two Go versions in one pipeline. The integration jobs took their Go from the MinIO server's `go.mod`, because they build the server too. Under v5 the console's toolchain line had switched them to 1.27 anyway; under v6 nothing switched, and they ran the console's tests on Go 1.24.8 while the unit tests ran on 1.27.4. The coverage job merges the profiles of all of them, and it stopped on the first file where the two compilers had counted the code differently:

```
OVERLAP BEFORE: github.com/minio/console/api/admin_arns.go {33 17 35 4 1 0} {34 4 35 1 1 1}
```

Those jobs now take Go from the console's `go.mod`, and Go 1.27 builds the server just as well.

My first version set `GOTOOLCHAIN=local` for the whole workflow, to stop those downloads. With that variable already set, setup-go v6 ignores the toolchain line and installs the language line. Twelve jobs ran on Go 1.23.12. Ten of them passed: lint, both unit-test jobs, two builds and five cross-compiles. Nothing in the console needs Go 1.27; the toolchain line was a choice, not a requirement.

The other two failed only because of a side task. They build the MinIO server next to the console, and the server's `go.mod` uses a directive that Go 1.23 does not know:

```
go.mod:8: unknown block type: tool
```

Without the server build in those two jobs, the run would have gone green on Go 1.23.

The fix was to set the variable only on the ten jobs that have no setup-go. The final run has no `go: downloading go1` line anywhere, the console's jobs print `go version go1.27.4`, and the job that builds MinIO uses Go 1.24.8, the version the server's own `go.mod` asked for at the time. Each run of [#24](https://github.com/aursu/console/pull/24) is described in [the note on setup-go v6](https://github.com/aursu/console/blob/master/fork/notes/14-setup-go-v6.md), and the scan failure in [the note on the toolchain](https://github.com/aursu/console/blob/master/fork/notes/13-go-toolchain-1.27.md).

Since then I read the `go version` line of a job, not its colour. With the right Go in every job, the next question was what the new Go and its tools would refuse in code that had not changed.
