---
layout: post
title: "A Library Update That Panics at Runtime, and Proving MinIO Never Calls It"
date: 2026-11-22 10:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A minor release of a Prometheus library made a zero-value parser panic, and
  two modules in MinIO's dependency graph still create one. The compiler cannot
  see it. The linker's own dependency dump can show whether the code is ever
  reached.
---

The third group of library updates for the [MinIO](https://github.com/minio/minio) server was [Prometheus](https://prometheus.io) ([#31](https://github.com/aursu/minio/pull/31)). It closed four vulnerability findings and moved the Prometheus client libraries along, among them `prometheus/common` from 0.63 to 0.67.5. The build passed, the tests passed, Dependency Review passed, and the four Prometheus findings were gone from `govulncheck`.

Among that library's changes was one the compiler cannot check. Since `prometheus/common` 0.66.0, the zero value of `expfmt.TextParser`, the parser for the Prometheus text format, is no longer usable: callers must create it with `expfmt.NewTextParser`. Nothing stops code from declaring `var parser expfmt.TextParser` as before. It compiles, and fails only when it parses.

## Two lines to see it

```go
var p expfmt.TextParser
_, err := p.TextToMetricFamilies(strings.NewReader("up 1\n"))
```

| `prometheus/common` | Result |
|---|---|
| 0.65.0 | parses, `err` is nil |
| 0.66.0 | `panic: Invalid name validation scheme requested: unset` |

## Who still declares one

Two modules in the server's dependency graph still use the zero value: [`prom2json`](https://github.com/prometheus/prom2json), in its `ParseReader`, and MinIO's own admin client library, `madmin-go`, in `ParsePrometheusResults`. MinIO's code calls neither, and neither does the console. But that only says what MinIO calls directly. Libraries call each other, and a panic in a storage server's process is not a case to settle by reading imports.

## Asking the linker

The Go linker can print every reference between the symbols it keeps in the binary: `go build -ldflags=-dumpdep`. Anything not in that output is not in the binary at all. For the server built from this pull request, the dump has about 430,000 lines. What it says about the two functions:

- `prom2json.ParseReader` is not there. It was never linked.
- `ParsePrometheusResults` is linked, and has exactly one caller, which leads back to [`mc`](https://github.com/aursu/mc), MinIO's command-line client:

```
mc/cmd.init -> mc/cmd.adminPrometheusMetricsCmd
mc/cmd.mainSupportMetrics -> mc/cmd.printPrometheusMetricsV3
mc/cmd.prometheusMetricsReader.JSON -> madmin-go/v3.ParsePrometheusResults
```

That is the `mc admin prometheus metrics` command. It is in the server binary because the console imports `mc`'s command package, and with it mc's whole command tree. That tree runs only through `mc/cmd.Main`, and the dump shows nothing in the binary that calls `mc/cmd.Main`. The server's own command line runs MinIO's commands, not mc's. And nothing else in the binary calls `TextToMetricFamilies`.

So the update was safe for the server as it was built. The note on it records the condition under which that stops being true: if a later change calls madmin's metrics parser from the server or the console, it will panic, and the fix then is a `madmin-go` that uses `NewTextParser`. The console's own build already ran this combination of libraries without trouble.

## The rest of the check

A metrics library update could also change what the server reports. I built master and this branch, started both and scraped every metrics endpoint in three formats. The v2 cluster and node endpoints and the v3 endpoint returned the same metric families, with the same help texts and label sets: 42, 50 and 57 families on both builds.

The GitHub advisory check found one match, for Prometheus 0.311.3: a withdrawn 2019 advisory for the Prometheus server's web UI, which matched only because the Go module and the server are numbered differently. Every number is in [the note on the Prometheus update](https://github.com/aursu/minio/blob/master/fork/notes/10-prometheus.md).

The same day, the update's CI run failed in a place that had nothing to do with Prometheus.
