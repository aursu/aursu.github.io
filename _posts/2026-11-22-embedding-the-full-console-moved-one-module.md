---
layout: post
title: "Embedding the Full MinIO Console Moved One Module"
date: 2026-11-22 18:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The change that put the full admin console back into the MinIO server was a
  single replace line. A first trial of that line moved about ninety
  dependency requirements; by the time it went in, it moved none.
---

The reason for the fork was the console. Upstream [MinIO](https://github.com/minio/minio) had replaced the admin console embedded in its server with a simplified one, without the pages for users, groups, policies and configuration. The full console had been restored as [`aursu/console`](https://github.com/aursu/console) and brought up to date. What remained was to make the server embed it ([#33](https://github.com/aursu/minio/pull/33)).

The change itself is one line in the server's `go.mod`:

```
replace github.com/minio/console => github.com/aursu/console v1.7.7-0.20261120232317-7832665c91d3
```

## The first trial moved ninety lines

When I first tried that line, a day earlier, `go mod tidy` changed about ninety requirement lines in the server's `go.mod`. Go's version selection takes the highest version any module in the graph asks for. The restored console required newer versions of libraries the server also uses: gRPC, Prometheus, the compression library, the OpenAPI stack and more. Pointing the server at the console would have raised all of them at once, several on the server's runtime path, inside a pull request whose title said "console".

So the console went in last. Before it, three pull requests raised the server to the console's versions, one group of libraries each, each with its own tests and notes: [compression](https://github.com/aursu/minio/pull/27), [gRPC and OpenTelemetry](https://github.com/aursu/minio/pull/28), and [Prometheus with the OpenAPI stack](https://github.com/aursu/minio/pull/31). Earlier posts in this series are about what those turned up.

## The second time, it moved nothing

When the replace line finally went in, version selection had nothing left to raise. The whole change to `go.sum`, the record of every module the server links, is two lines out and two lines in:

```diff
-github.com/minio/console v1.7.7-0.20250905210349-2017f33b26e1 h1:…
-github.com/minio/console v1.7.7-0.20250905210349-2017f33b26e1/go.mod h1:…
+github.com/aursu/console v1.7.7-0.20261120232317-7832665c91d3 h1:…
+github.com/aursu/console v1.7.7-0.20261120232317-7832665c91d3/go.mod h1:…
```

No server code changed, and no other module moved. The review of this pull request was the console itself, not a dependency cascade.

## Why a replace, and why a commit

The console's module path is still `github.com/minio/console`, and the server imports that path. A `replace` keeps every import as it is; renaming the module would touch both repositories for nothing. The `require` line keeps upstream's version, because changing it to a made-up `minio/console` version would claim a release that never existed.

The replace names a commit, not a branch. `go.sum` pins its content, so a later console change reaches the server only through a pull request that moves this line. And because `aursu/console` is public, the Go module proxy serves it: CI needs no credentials and no private-module settings.

One thing had to happen first. Two of the console's own CI jobs build the server with the console under test, and they did it by appending a second `replace` for the console to the server's `go.mod`. With this change in place, that becomes "conflicting replacements". Those jobs now overwrite the line with `go mod edit -replace` instead ([console #29](https://github.com/aursu/console/pull/29)), merged two minutes before this one.

## What the server serves now

I started a one-drive server from master and from this branch, logged in through the embedded console's API, and asked for the admin pages:

| `GET /api/v1/…` | simplified console | full console |
|---|---|---|
| `users` | 404 | 200 |
| `groups` | 404 | 200 |
| `policies` | 404 | 200 |
| `configs` | 404 | 200 |
| `admin/info` | 501 | 200 |

The details are in [the note on embedding the console](https://github.com/aursu/minio/blob/master/fork/notes/12-full-console.md).

The vulnerability scan was unchanged by this step: eleven reachable findings, all in two libraries that deliver MinIO's bucket notifications.
