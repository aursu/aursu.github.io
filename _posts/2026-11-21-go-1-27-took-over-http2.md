---
layout: post
title: "Go 1.27 Took Over HTTP/2. Which of MinIO's Clients Noticed?"
date: 2026-11-21 14:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A routine update of golang.org/x/net replaced its HTTP/2 client and server
  with the standard library's, but only under Go 1.27. Tracing who in MinIO
  uses that package found two clients affected, both on a path no test covers.
---

Updating [`golang.org/x/net`](https://pkg.go.dev/golang.org/x/net) in the [MinIO](https://github.com/minio/minio) server looked routine. Together with x/crypto and x/text it closed 20 of the server's reachable vulnerability findings, and it required one more change: the module's `go` line had to rise to 1.26 ([#25](https://github.com/aursu/minio/pull/25)). The build passed, and so did all 46 unit-test packages.

What the tests could not show was in the package's build constraints. From the x/net version I took, compiled with [Go](https://go.dev) 1.27, `golang.org/x/net/http2` is no longer its own HTTP/2 implementation.

## Two files instead of nine

The HTTP/2 client and server in x/net now come in two forms, chosen at build time. Two new files, `server_wrap.go` and `transport_wrap.go`, start with:

```go
//go:build go1.27 && !http2legacy
```

They turn `http2.Server` and `http2.Transport` into thin wrappers around the HTTP/2 that ships inside Go's own `net/http`. The old implementation, nine files including `server.go`, `transport.go` and the connection pool, now carries the opposite constraint and is compiled only when a program is built with `-tags http2legacy`. The low-level part of the package, the frame reader and writer, error codes and settings, has no constraint and is the same code as before.

So the question was not whether the update compiled, but who in MinIO calls which half.

## Who uses which half

I traced every user of the package in the server's build, in the source of the exact library versions it linked:

| User | What it uses | Affected |
|---|---|---|
| MinIO's own code | nothing; its S3 server and clients use `net/http` | no |
| [gRPC](https://grpc.io), for the etcd client (IAM on etcd, DNS federation) | frames, error codes, settings | no |
| Google Cloud Storage SDK | `http2.ConfigureTransports`, then a 31 s idle ping | yes |
| Azure SDK | `http2.ConfigureTransports`, then a 10 s idle ping and a 5 s ping timeout | yes |

In MinIO, the two affected SDKs have one job: ILM tiering, moving objects to a remote tier on Google Cloud Storage or Azure. Their HTTP/2 connections are now made by the standard library.

The settings they rely on survive the change. The wrapper translates the old fields into the standard library's configuration:

```go
SendPingTimeout:             t.t.ReadIdleTimeout,
PingTimeout:                 t.t.PingTimeout,
```

A connection that falls silent is still pinged after the same time, and dropped if the ping is not answered.

## Untested, and said so

No test in the repository tiers to Google Cloud or Azure, and none of the CI workflows do; I looked for one and found none. The risk is low: the standard library's HTTP/2 is the maintained successor of the x/net code, and the keepalive settings carry over. But it is a change on a path that nothing here exercises, so [the note on this update](https://github.com/aursu/minio/blob/master/fork/notes/06-golang-x-family.md) says so in its own section and asks anyone who tiers to either cloud to check one transition and one restore.

I also took the latest x/net rather than the first fixed one, for a reason in the same files. An in-between version, 0.54, compiles its old HTTP/2 server only under the legacy tag with Go 1.27, while the gRPC version the server used then needs a constant from that file, so 0.54 does not build at all. The latest keeps that constant in a file without a constraint.

That left 21 reachable findings. The next library on the list, a compression package, could change what MinIO writes to disk, and a cluster being upgraded runs old and new versions side by side.
