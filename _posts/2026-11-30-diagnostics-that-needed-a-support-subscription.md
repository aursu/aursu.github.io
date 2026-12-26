---
layout: post
title: "Diagnostics That Needed a Support Subscription"
date: 2026-11-30 10:00:00 +0100
series: minio-fork
categories: minio mc
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The MinIO client shipped in the server image refused to run its own drive
  speedtest without a commercial support registration. Forking the client for
  its vulnerabilities was the first step; making its diagnostics work without
  the subscription was the second.
---

The server image ships the MinIO client, [`mc`](https://github.com/minio/mc), for administration from inside the container. Until this week it was upstream's last release, from August 2025. [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) found 12 vulnerabilities in it across five modules. Only one was reachable: [GO-2026-6865](https://pkg.go.dev/vuln/GO-2026-6865), a crafted zstd frame that makes the decoder panic. `mc` asks the server for zstd-compressed responses and decodes listings and admin replies, so a hostile endpoint, or anything in the path of a plain-HTTP connection, could kill it with one response. I reproduced the crash, so I forked `mc` as well. Its first release, `aursu.1`, updated `klauspost/compress` to 1.20.5 ([`e5ec60615`](https://github.com/aursu/mc/commit/e5ec60615f7a0ac479830795ec9fb0db82bc86b0)) and brought the count to zero.

## The check that found the gate

The same day, I ran the release checks of the server's `aursu.6` inside the published image. That release fixed a serial drive speedtest that had measured nothing at all. The tool to run it refused:

```
$ mc support perf drive l
Unable to reach https://subnet.min.io, please use --airgap
```

`mc support top drive` said "Please register the cluster first". [SUBNET](https://min.io/product/subnet) is MinIO's commercial support service, and `mc` gated its diagnostic commands behind a SUBNET registration. The old entry point, `mc admin speedtest`, now only points to `mc support perf`. Without a subscription, the only way through was a hidden development flag, `--dev`, together with `--airgap`. Nobody who uses this fork has a subscription.

## SUBNET only for those who have it

I set one rule: SUBNET is active only when credentials for it exist. That means an API key or a licence in the server's configuration, in `mc`'s alias configuration, or on the command line. These are the places `mc` already read them from. Without credentials, `mc` neither contacts SUBNET nor mentions it ([`8480f7a69`](https://github.com/aursu/mc/commit/8480f7a69b193bb423c358a14319909af13f9e0d)).

- **The report commands** (`perf`, `diag`, `profile`, `inspect`) behave as with `--airgap` and save the report locally. `inspect` used to encrypt its output with MinIO's public key, which only SUBNET can decrypt. Now the server encrypts with a key of its own, and `mc` prints that key next to the file.
- **`support top`** shows live data from the server and never talked to SUBNET. Its registration check was a commercial gate, and I removed it.
- **The SUBNET-only commands** (`license`, `support register`, `callhome`, `proxy`, `upload`) and the `--airgap` and `--api-key` flags are hidden from help and shell completion. They still run when typed, and with credentials everything works as upstream.

I did not remove the SUBNET code. Deleting it would be a large change that gains nothing over hiding it, and it would make every later merge from upstream harder. I also rejected documenting `--dev --airgap`: that would make every user pass a hidden development switch to use a built-in tool.

## Checked with no route out

I ran both clients against the `aursu.6` server on a Docker network with no route to the internet:

| command | `mc` `aursu.1` | `mc` `aursu.2` |
|---|---|---|
| `support perf drive` | "Unable to reach subnet.min.io" | 4 drives measured, report saved |
| `support top drive` | "Please register the cluster first" | live table of the 4 drives |
| `support diag` | connectivity error | report saved locally |
| `support inspect` | connectivity error | file plus its decryption key |
| help lines naming SUBNET, 7 screens | 26 | 0 |
| `support perf drive --api-key …` | — | tries SUBNET, as it should |

The smoke test of every `mc` release image now repeats this on an isolated network. It fails if any help screen mentions SUBNET or if `support diag` does not save locally. `aursu.2` shipped the same evening. The reasons and the full matrix are in [note 09](https://github.com/aursu/mc/blob/master/fork/notes/09-subnet-optional.md), and the zstd crash is in [note 05](https://github.com/aursu/mc/blob/master/fork/notes/05-klauspost-compress.md).
