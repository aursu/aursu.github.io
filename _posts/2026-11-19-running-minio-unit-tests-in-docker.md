---
layout: post
title: "Running MinIO's Unit Tests in Docker (and Why /.dockerenv Hangs Them)"
date: 2026-11-19 14:00:00 +0100
series: minio-fork
categories: minio docker testing
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The first change landed in aursu/minio was a Docker wrapper for Go unit tests.
  Running go test ./... in a container failed in two ways: root broke 7 storage
  permission tests, and /.dockerenv made TestCreateServerEndpoints hang forever.
---

Before modifying anything in [`aursu/minio`](https://github.com/aursu/minio), I needed one repeatable local command to run the [Go](https://go.dev) unit tests on the unchanged upstream tree ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)) so every later PR could be judged against a clean baseline.

Running `go test ./...` inside a [Docker](https://www.docker.com) `golang:1.24` container failed in two ways, neither of them a bug in [MinIO](https://github.com/minio/minio).

## 1. Running as root breaks 7 storage tests

Containers default to `uid 0`. MinIO's storage layer has seven tests (`TestReadDirFail` and six `TestXLStorage*` cases) that use [`chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html) to strip permissions from a test directory and verify that the server gets an "access denied" error (`EACCES`). Root bypasses filesystem permission checks and reads the directory anyway, causing 7 false failures on an unchanged tree.

Dropping privileges to `uid 65534` (`nobody`) fixes those.

## 2. `/.dockerenv` hangs `TestCreateServerEndpoints`

Running `go test ./...` as `uid 65534` got past those permission failures — every internal library package passed — and then the test run silently hung inside `./cmd` (MinIO's main server package), idling at ~1% CPU until `go test` hit its timeout and aborted.

Sending `SIGQUIT` (`kill -QUIT <pid>`) to the hung test binary forced Go to dump its goroutine stack traces, showing `TestCreateServerEndpoints` stuck inside `UpdateIsLocal` in [`cmd/endpoint.go`](https://github.com/aursu/minio/blob/master/cmd/endpoint.go):

```go
bootLogOnceIf(ctx, fmt.Errorf(
    "%s resolves to localhost in a containerized deployment, waiting for it to resolve to a valid IP",
    endpoints[i].Hostname()), endpoints[i].Hostname(), logger.ErrorKind)
continue
```

What happens inside `UpdateIsLocal`:

1. `IsDocker()` checks whether `/.dockerenv` exists.
2. When it does, MinIO assumes it is running in an orchestrated container environment ([Docker Compose](https://docs.docker.com/compose/), Swarm, or [Kubernetes](https://kubernetes.io)).
3. In that mode, if an endpoint hostname resolves to `localhost`, MinIO assumes container DNS is not ready yet and loops waiting for a non-loopback IP.
4. `TestCreateServerEndpoints` intentionally uses local endpoints that resolve to `localhost`. Inside Docker with `/.dockerenv` present, it loops until the test timeout kills it.

That clashes with the first issue: if you pass `docker run --user 65534`, the process no longer has permission to delete `/.dockerenv`.

## The Day-1 fix (`PR #3`)

The wrapper script in [`aursu/minio#3`](https://github.com/aursu/minio/pull/3) ([`fork/notes/01-test-harness-unit.md`](https://github.com/aursu/minio/blob/master/fork/notes/01-test-harness-unit.md)) starts the container as root only long enough to remove `/.dockerenv`, then drops privileges via [`setpriv`](https://man7.org/linux/man-pages/man1/setpriv.1.html) (the `golang` image has no `sudo`) before `exec`-ing `go test`:

```bash
# fork/test/bin/unit-tests.sh
"${container[@]}" \
    -v "$GO_MODULE_CACHE_VOLUME:/go/pkg/mod:ro" \
    -v "$GO_BUILD_CACHE_VOLUME:/gocache" \
    -e HOME=/tmp \
    -e GOCACHE=/gocache \
    -e MINIO_API_REQUESTS_MAX=10000 \
    "$GO_IMAGE" \
    sh -c 'rm -f /.dockerenv && exec setpriv --reuid="$0" --regid="$0" --clear-groups "$@"' \
    "$UNPRIVILEGED_UID" \
    go test -count=1 -timeout 60m -tags kqueue,dev "${packages[@]}"
```

Module downloads run in a prior step into a shared cache volume, which is mounted read-only during tests so a test run cannot alter dependencies. Flags match `make test` (`-tags kqueue,dev`, `MINIO_API_REQUESTS_MAX=10000`).

With that script, the entire upstream Go test suite passed cleanly — all 46 packages, with `./cmd` finishing in under 5 minutes.

## Next

[`PR #3`](https://github.com/aursu/minio/pull/3) was also the first pull request with code in it to go through [GitHub Actions](https://github.com/features/actions) in the fork. Eleven of fifteen workflows turned red, and only one of them because of a 76-line [Bash](https://www.gnu.org/software/bash/) script. The rest is what breaks in CI once an upstream project is archived, including a job that saved an `HTTP 410` error page as an executable MinIO binary and then waited three hours for it to start.
