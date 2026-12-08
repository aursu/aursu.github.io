---
layout: post
title: "What Breaks in CI When an Upstream Project Gets Archived"
date: 2026-11-19 16:00:00 +0100
series: minio-fork
categories: minio ci
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  My first pull request with code in it failed 11 of 15 CI workflows on an
  untouched MinIO tree. Almost all of it came from one habit of the pipeline:
  it took the newest version of everything.
---

The first pull request with any code in it was the test wrapper from the [previous post]({% post_url 2026-11-19-running-minio-unit-tests-in-docker %}): one shell script, nothing the server runs. [GitHub Actions](https://github.com/features/actions) answered with 11 red workflows out of 15.

One of the eleven was mine: the formatter wanted tabs in the script. The rest ran against upstream's last commit, which nobody had changed. So what had changed? For most of them, whatever the pipeline did not pin.

## A divide by zero that started in `shred`

The strangest failure came from the functional tests. They died inside [`mc`](https://github.com/minio/mc), [MinIO](https://github.com/minio/minio)'s command-line client:

```
panic: runtime error: integer divide by zero

goroutine 1 [running]:
github.com/minio/mc/cmd.odCopy(...)
        .../cmd/od-stream.go:175 +0x94f
```

`mc od` uploads a file in parts. When no part size is given, it takes the size of the file and divides by it. The file was empty. The test script creates it like this:

```sh
shred -n 1 -s 1M - 1>"$FILE_1_MB" 2>/dev/null
```

That asks [`shred`](https://man7.org/linux/man-pages/man1/shred.1.html) to write one megabyte of random data to standard output, which [GNU coreutils](https://www.gnu.org/software/coreutils/) does. But the workflows run on `ubuntu-latest`, and that label had moved to Ubuntu 26.04, where coreutils is the [Rust](https://www.rust-lang.org) rewrite, [uutils](https://github.com/uutils/coreutils). Its `shred` does not accept `-`:

```
$ shred -n 1 -s 1M - > /tmp/f
shred: -: No such file or directory
```

The script discards that message with `2>/dev/null` and keeps the empty file. The panic surfaces later, in another program, with nothing pointing back at `shred`.

I could have replaced that one line. Instead I pinned every workflow to `ubuntu-24.04` ([#8](https://github.com/aursu/minio/pull/8)): these scripts were written against GNU tools, other lines may depend on them too, and `ubuntu-latest` will move again.

## The same cause, twice more

- **The spell checker** ran [`typos`](https://github.com/crate-ci/typos) from its `master` branch. A newer dictionary found misspellings in files no pull request had touched. Pinned to a release, by commit ([#6](https://github.com/aursu/minio/pull/6)).
- **The linter never started.** The Makefile installed the newest [golangci-lint](https://golangci-lint.run). Since v2.12 each release lists one more file in its checksums, the install script's `grep` matches two lines, and its checksum step fails. Pinned to the last release that script can install ([#7](https://github.com/aursu/minio/pull/7)).

None of these is a bug in MinIO. A pipeline that takes the newest of everything keeps changing after its maintainers have stopped, and nobody is left to notice.

The remaining failures came from deleted distribution channels: container images pulled from [Docker Hub](https://hub.docker.com) (`FROM minio/minio:latest`, [#11](https://github.com/aursu/minio/pull/11)) and a download server that now answers `410 Gone`. Once `mc` worked again, one of those download jobs did not fail at all. It hung, and that is the next post. The list, cause by cause, is in the [CI repair report](https://github.com/aursu/minio/blob/master/fork/reports/05-ci-gate-repair.md).
