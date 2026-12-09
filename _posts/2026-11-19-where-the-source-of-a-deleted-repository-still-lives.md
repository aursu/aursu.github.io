---
layout: post
title: "Where the Source of a Deleted GitHub Repository Still Lives"
date: 2026-11-19 20:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO deleted the repositories of its web console. The code survived in a
  former developer's mirror, and I did not have to trust the mirror: the Go
  module proxy had kept enough to prove every commit original.
---

The [first post]({% post_url 2026-11-19-why-i-forked-minio %}) showed that the full [MinIO](https://github.com/minio/minio) console still compiles: a `go get` of its last full version, `v1.7.6`, and the server builds. That `go get` works because the [Go module proxy](https://proxy.golang.org) keeps every module version it has ever served. But a zip of the code is not something I can maintain. I needed the repository: its history, its tags, and the UI component library the console is built from.

Both repositories were gone. The console's, under its old name `github.com/minio/console` and its new one `minio/object-browser`, and that of the component library, `minio/mds`, answered `404`.

## A mirror I did not have to trust

The history had survived in two mirrors kept by a former MinIO console developer, [`bexsoft/console`](https://github.com/bexsoft/console) and [`bexsoft/mds`](https://github.com/bexsoft/mds). A stranger's copy of deleted code is exactly what I should not build on unchecked: anyone can push a commit and call it `v1.7.6`.

It turned out I could check it without trusting anyone. When the proxy first fetched `v1.7.6`, it recorded where the version came from, and it still answers:

```
$ curl https://proxy.golang.org/github.com/minio/console/@v/v1.7.6.info
{"Version":"v1.7.6","Time":"2025-02-11T03:41:20Z",
 "Origin":{"VCS":"git","URL":"https://github.com/minio/console",
           "Hash":"f4a08fc0af8f776aa667677fb943aad137808f7c","Ref":"refs/tags/v1.7.6"}}
```

That `Hash` is the commit the tag pointed at in MinIO's own repository. A git commit id is a hash of the commit's entire tree and of its history, so a commit with that id is that code, whoever hosts it. The mirror's `v1.7.6` is [`f4a08fc0`](https://github.com/aursu/console/commit/f4a08fc0af8f776aa667677fb943aad137808f7c).

Two more checks say the same from another side:

- the proxy's zip of `v1.7.6` and a `git archive` of the mirror's commit hold the same 1,583 files, byte for byte;
- the checksum of that zip is the one in MinIO server's own `go.sum` for the April 2025 release.

## The UI library, pinned the same way

The component library is not a [Go](https://go.dev) module, so the proxy has nothing of it. But the console's original [`yarn.lock`](https://github.com/yarnpkg/berry) pins it by commit, [`027fb7f9`](https://github.com/aursu/mds/commit/027fb7f9834e2bd6daba7f62a9d04d9a3606fbe1), and the mirror has that commit. The same argument holds: a commit named by the original lockfile is original content.

One thing was missing: the console asks for `mds` by the tag `v1.0.4`, and that tag was not in the mirror. Another former developer's copy, [`dvaldivia/mds`](https://github.com/dvaldivia/mds), still had it, pointing at the same commit. Only that tag was taken.

I used the mirrors for the original commits and tags only. Anything their owners added later, and community forks that continued development, stayed out: the point was to restore MinIO's own code, not to choose someone's continuation of it. Every check is in the fork's [record of where the console source came from](https://github.com/aursu/minio/blob/master/fork/memory/console-source-go-proxy.md).

The fork now has [`aursu/console`](https://github.com/aursu/console) and [`aursu/mds`](https://github.com/aursu/mds), with the original history and tags. The console at `v1.7.6` builds again from source. Its dependencies were still those of February 2025, and that is the next post.
