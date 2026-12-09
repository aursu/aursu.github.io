---
layout: post
title: "Running MinIO's Unit Tests in Docker (and Why /.dockerenv Hangs Them)"
date: 2026-11-19 14:00:00 +0100
series: minio-fork
categories: minio docker testing
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Before changing MinIO I needed its unit tests to pass on the untouched code.
  In a container they did not: seven failed as root, and one hung for good,
  because a file in the container's root told MinIO it was in production.
---

Before changing anything in [`aursu/minio`](https://github.com/aursu/minio), I needed its unit tests to pass on the untouched upstream code ([`7aac2a2c5`](https://github.com/aursu/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)). Every later change would be judged against that run. If the baseline itself failed, I could not tell a regression from noise.

So I ran `go test ./...` in the official [Go](https://go.dev) image in [Docker](https://www.docker.com). It failed twice, and neither failure was a bug in [MinIO](https://github.com/minio/minio).

## Root reads what it should not

Containers run as root by default. Seven storage tests take the permissions away from a directory with [`chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html) and expect an "access denied" error. Root ignores file permissions, reads the directory anyway, and the tests fail.

That one was easy: run the tests as an unprivileged user, `nobody` (uid 65534).

## A file that says "this is production"

As `nobody`, every library package passed. Then the run stopped inside `./cmd`, the server package, at about 1% CPU, and stayed there until `go test` gave up.

Sending the test binary `SIGQUIT` makes Go print every goroutine's stack. One test, `TestCreateServerEndpoints`, was waiting in a loop in [`cmd/endpoint.go`](https://github.com/aursu/minio/blob/master/cmd/endpoint.go), at a message it logs after the first second:

```go
if orchestrated && hostResolveToLocalhost(endpoints[i]) {
    // ...
    bootLogOnceIf(ctx, fmt.Errorf("%s resolves to localhost in a containerized deployment, waiting for it to resolve to a valid IP", ...))
    continue
}
```

`orchestrated` is true when MinIO finds `/.dockerenv`, the file Docker puts in the root of every container. MinIO reads it as "I am in a cluster, and DNS may not be ready yet". A host name that resolves to localhost then means "wait and try again", without a limit. The test uses exactly such host names on purpose. On a laptop it passes; in any Docker container it waits forever.

The fix is to delete `/.dockerenv` before the tests start. But only root can delete it, and the tests must not run as root. Docker's `--user` flag does not help: it drops root before anything runs.

## One command, run the same way every time

The container starts as root, removes the file, and then becomes `nobody` with [`setpriv`](https://man7.org/linux/man-pages/man1/setpriv.1.html) before it runs `go test` (the Go image has no `sudo`):

```sh
sh -c 'rm -f /.dockerenv && exec setpriv --reuid=65534 --regid=65534 --clear-groups go test ./...'
```

With that, every package of the unchanged tree passed. The command lives in a small script, [`fork/test/bin/unit-tests.sh`](https://github.com/aursu/minio/blob/master/fork/test/bin/unit-tests.sh) ([#3](https://github.com/aursu/minio/pull/3)), so that nobody runs the baseline differently by accident. Its flags, caches and the alternatives I rejected are in the [note on the harness](https://github.com/aursu/minio/blob/master/fork/notes/01-test-harness-unit.md).

[#3](https://github.com/aursu/minio/pull/3) was also the first pull request with code in it to go through [GitHub Actions](https://github.com/features/actions) in the fork. Eleven of fifteen workflows turned red, and only one of them because of my script.
