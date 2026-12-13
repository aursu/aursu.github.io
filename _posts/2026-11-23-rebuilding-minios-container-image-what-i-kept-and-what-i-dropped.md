---
layout: post
title: "Rebuilding MinIO's Container Image: What I Kept and What I Dropped"
date: 2026-11-23 16:00:00 +0100
series: minio-fork
categories: minio docker security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's release Dockerfile downloads its binaries from a server that now
  answers 410. Rebuilding the image from source, I copied the last community
  image wherever I had no reason not to, and dropped three things it carried:
  a world-writable /usr/bin, MinIO's signing key, and an unpinned curl.
---

The server was ready for a release, and the fork had no image to put it in. [MinIO](https://github.com/minio/minio)'s `Dockerfile.release` doesn't build anything. It downloads `minio` and `mc` from `dl.min.io`, checks them with [minisign](https://jedisct1.github.io/minisign/), and copies them into a [Red Hat UBI micro](https://catalog.redhat.com/software/containers/ubi9/ubi-micro/615bdf943f6014fa45ae1b58) image. `dl.min.io` now answers `410 Gone`, and the `minio/minio` images are no longer published. So I rewrote the file to build both binaries from source ([#41](https://github.com/aursu/minio/pull/41)).

## A reference instead of a design

A new image raises a dozen small questions: which user, which ports, which environment, which file modes. I didn't want to answer them from taste. Anyone moving to the fork is running the community image today, and every difference is something that can break for them. So the rule was: I decide the security questions, and the old image decides everything else.

The old image to copy was the one from the last releases that still had the full console, up to `RELEASE.2025-04-22T22-12-26Z`. That image is gone from every registry I checked. Between `RELEASE.2025-03-12T18-04-18Z` and it, the upstream Dockerfile changed only the Go version of the build stage ([`2b34e5b9a`](https://github.com/minio/minio/commit/2b34e5b9ae62390a4ba3e19fefd9c55b2dbd6c7c)). So my copy of the 2025-03-12 image has the same runtime layout and served as the reference.

That is why the image still runs as root. My first draft had `USER 1000:1000` and a `/data` owned by that user. Volumes written by the community image belong to root, and a deployment moving to the fork should not have to re-own its data first, so the draft went.

## Three things I dropped

**A world-writable `/usr/bin`.** In September 2024 upstream added `chmod 1777 /usr/bin` ([`f05641c3c`](https://github.com/minio/minio/commit/f05641c3c6dffcefe05080e151be352e9f0ee263)), then changed it to `chmod -R 777 /usr/bin` ([`229f04ab7`](https://github.com/minio/minio/commit/229f04ab7911f4bef7e0029d759f5e22e05e8a8b)). The second commit links [an Operator issue](https://github.com/minio/operator/issues/2319): when the Kubernetes Operator changed a tenant's image, it asked each server to update itself in place, and a server not running as root failed with `rename /usr/bin/minio /usr/bin/.minio.old: operation not permitted`. When I checked this for the write-up on 12 December, I listed the reference image's files with `docker export`:

| Path | Mode |
|---|---|
| `/usr/bin` | `0777`, no sticky bit |
| 135 files from the base image (`bash`, `ls`, …) | `0777` |
| `minio`, `mc`, `curl` (copied after the `chmod`) | `0755` |

The binaries themselves were not writable. Without the sticky bit, though, anyone who can write to the directory can delete or rename the files in it, so any user in the container could replace `minio`. An in-place update inside a container is lost when the container is re-created anyway. In the fork's image `/usr/bin` keeps the base image's `0555`, and no file in it is writable by others.

**MinIO's signing key.** The image sets `MINIO_UPDATE_MINISIGN_PUBKEY` to MinIO's key, which the server uses to verify a self-update. The fork's binaries are not signed with that key, so it went, together with the `.minisig` files.

**An unpinned curl.** A helper script downloaded a static curl from `releases/latest` of [a third-party repository](https://github.com/moparisthebest/static-curl). That means a different binary on any day the repository publishes, with nothing checked. For a health check, `mc ready local` inside the container does the job; I ran it as part of the tests.

The labels naming MinIO, Inc. as vendor went too, since this image is not theirs. I added the [OCI](https://github.com/opencontainers/image-spec/blob/main/annotations.md) `source`, `licenses` and `version` labels. The base is [Rocky Linux](https://rockylinux.org/)'s build of UBI micro, with Rocky's CA bundle. I diffed the configuration and the file modes of both images: apart from the base, the changes above are the only differences.

## `COPY --chmod` and the directories it creates

The reference has `/licenses` at `0755` with the files in it at `0664`. My first version wrote `COPY --chmod=0664 LICENSE /licenses/LICENSE`, and `/licenses` came out `0664` too. On 12 December I reproduced it with [buildx](https://github.com/docker/buildx) 0.38.1 on a [busybox](https://hub.docker.com/_/busybox) image:

```
COPY --chmod=0664 CREDITS /licenses/CREDITS
COPY --chmod=0644 CREDITS /etc/ssl/certs/ca.crt
```

```
drw-rw-r--  /licenses
drw-r--r--  /etc/ssl
drw-r--r--  /etc/ssl/certs
```

Every directory the `COPY` creates gets the file's mode, the grandparent `/etc/ssl` included. Without the `x` bit, nobody but root can enter them. The fix is to set the modes in the build stage with `install -D -m`, then copy whole directories into the final image.

The rest of the file is in [the note on the release image](https://github.com/aursu/minio/blob/master/fork/notes/17-release-image.md): how a tag like `RELEASE.<time>.aursu.N` gets into the binary, and why the build needs `.git` while the root `.dockerignore` excludes it. The Dockerfile could now build a release. What remained was a workflow that publishes only an image that has passed its checks.
