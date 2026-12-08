---
layout: post
title: "The CI Job That Tried to Run an HTTP Error Page"
date: 2026-11-19 18:00:00 +0100
series: minio-fork
categories: minio ci
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's download server now answers 410 Gone. One test saved that answer as
  an old MinIO release, made it executable, started it, and waited three hours
  for it to become a server.
---

Many of [MinIO](https://github.com/minio/minio)'s test scripts begin by downloading something: the [`mc`](https://github.com/minio/mc) client, or an old server release to upgrade from. They get it from MinIO's download server, which now answers every community download with `410 Gone`.

Most of those scripts failed at once, which is the good case. One did not.

## Three hours of `connection refused`

`rewrite-old-new.sh` checks that data written by a 2020 release can still be read and healed by the current server. It writes objects with the old release, then starts the new one on the same drives. This is how it gets the old release:

```sh
curl --silent -O https://dl.minio.io/server/minio/release/linux-amd64/archive/minio.RELEASE.2020-10-28T08-16-50Z
chmod a+x minio.RELEASE.2020-10-28T08-16-50Z
```

[`curl`](https://curl.se/docs/manpage.html) without `--fail` does not treat a 410 as an error. It saves the body of the answer under the name of the binary, and [`chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html) makes it executable. The job's log shows the rest:

```
+ curl --silent -O https://dl.minio.io/.../minio.RELEASE.2020-10-28T08-16-50Z
+ chmod a+x minio.RELEASE.2020-10-28T08-16-50Z
+ .../minio.RELEASE.2020-10-28T08-16-50Z --config-dir ... server --address :59580 ...
+ .../mc ready minio/
The cluster 'minio/' is unreachable: ... dial tcp 127.0.0.1:59580: connect: connection refused
The cluster 'minio/' is unreachable: ... dial tcp 127.0.0.1:59580: connect: connection refused
```

The "old release" it started is a few lines of text:

```
410 Gone

The open-source MinIO Server, MinIO Client (mc) and MinIO KES projects are
archived and no longer maintained. [...]

These files are no longer served from this site.
```

The script started it in the background and checked whether the process was still alive only after `mc ready` returned, so it never noticed it had exited. `mc ready` waits for a cluster to come up and has no time limit. The job printed `connection refused` every five seconds, on four pull requests in a row, until I cancelled them. The first had been waiting for three hours.

Nothing in it had failed: the download "worked", the file existed, the server was "started". A download that cannot fail turns a missing dependency into a job that waits.

## Building what can no longer be downloaded

The binaries are gone, but the source is not: the fork carries upstream's release tags. So the tests now build what they used to download, from a commit pinned at the call site.

- **The client.** Eleven scripts got `mc` in three different ways, and each way took whatever was newest that day. They moved to one helper, [`install-mc.sh`](https://github.com/aursu/minio/blob/master/buildscripts/install-mc.sh), which at that point built [`aursu/mc`](https://github.com/aursu/mc) at its last community release ([#9](https://github.com/aursu/minio/pull/9)).
- **Old servers.** [`install-minio-release.sh`](https://github.com/aursu/minio/blob/master/buildscripts/install-minio-release.sh) builds a release from its tag. The tests needed three, from 2019, 2020 and 2024. All three still compiled with [Go](https://go.dev) 1.24, although the oldest was written for Go 1.13 ([#13](https://github.com/aursu/minio/pull/13)).

I did not store prebuilt binaries instead: a binary in a registry says nothing about where it came from, and a build from a pinned commit can be repeated by anyone.

With the second change the healing workflow passed for the first time in the fork, and this time the 2020 server it starts is a 2020 server. Why each choice was made is in the notes on [the client](https://github.com/aursu/minio/blob/master/fork/notes/03-mc-pinned-release.md) and on [the old releases](https://github.com/aursu/minio/blob/master/fork/notes/04-old-server-releases.md).

With CI answering for the code again, I could start on what the fork was for: bringing the full console back.
