---
layout: post
title: "Signed, but Not Meant for This Server: Self-Update in a Fork"
date: 2026-12-01 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO can update itself from a signed release feed, but its feed now answers
  410. Pointing it at the fork took GitHub Releases, a few files on GitHub
  Pages and a minisign key. Two weeks later an advisory showed that a valid
  signature was not enough.
---

A MinIO server checks for a newer release when it starts, and `mc admin update` replaces the binary on every node of a cluster at once. Both read a small file from `dl.min.io`. That host now answers HTTP 410, so on every server of the fork the start-up check failed silently and `mc admin update` could not work.

## A feed without a download server

The fork's binaries are attached to its GitHub Releases. At about 120 MB each, they would weigh on GitHub Pages' size and traffic limits, so Pages holds only the pointer files, in the same format as `dl.min.io`: a [checksum and a release tag](https://aursu.github.io/server/minio/release/linux-amd64/minio.sha256sum). The site's build writes them for the newest release that carries both checksums and signatures. The server reads the pointer, downloads the release asset from GitHub and checks its signature ([`7fe81e76e`](https://github.com/aursu/minio/commit/7fe81e76e4fb4942fb48c7bbff27d89b65ab673f)).

The signature is what makes this safe. The checksum comes from the same place as the pointer, so anyone who can change one can change the other. The release workflow builds both Linux binaries, requires the amd64 one to be byte-identical to `/usr/bin/minio` in the published image, and only then signs them with the fork's [minisign](https://jedisct1.github.io/minisign/) key. The server checks that key in place of MinIO Inc.'s.

I tested it with a server built from the branch and stamped with an older version. It updated itself to the real `aursu.6` binary from a local mirror, and with another file's signature in the mirror it stopped at `signature verification failed` and kept running its own version. It shipped in `aursu.8`; servers on older releases need one manual replacement to reach it.

## A valid signature for the wrong binary

On 12 December, [GHSA-h868-cr9g-qmhj](https://github.com/advisories/GHSA-h868-cr9g-qmhj) (CVE-2026-150417, rated low) described insufficient verification of authenticity in MinIO's update handler and the update URL an admin passes to it. The fork's update path had inherited the gap. The signature was checked over the bytes only. Every binary the fork had ever signed passed, for any release and any architecture: an older release, which is a downgrade, or the arm64 binary on an amd64 server. My release workflow writes a signed comment that names the asset and the tag, `minio-linux-amd64 <tag>`, and nothing ever compared it.

Around that hole, the update path had a few more:

- a key variable set to a single space turned signature checking off;
- the update URL could name any scheme and host, and every redirect was followed;
- `MINIO_UPDATE=off` was checked on the admin routes, not on the routes nodes use to verify and commit for each other;
- a commit installed whatever staged binary a node had, even one left from a failed or dry-run attempt.

The fix ([`9c6816d17`](https://github.com/aursu/minio/commit/9c6816d1718f430e4d388b12ae214bc3b22f8653)) came from a contributor, [OxCom](https://github.com/OxCom), in [#251](https://github.com/aursu/minio/pull/251). The signed comment must name this asset and the tag from the release information, and that release must be newer than the running one. A source other than the default feed must be an HTTPS mirror listed in `MINIO_UPDATE_MIRROR_URLS` on every node. Each update carries an operation ID, so a node commits only what it verified for that update. If any node fails verification, no node commits. On the old code its regression tests had 41 failures, one per test case.

I checked the published `aursu.18` against downgrade attempts:

| attempt | result on `aursu.18` |
|---|---|
| HTTP mirror announcing a fake 2099 release that serves `aursu.16` | refused: the update URL must be HTTPS (`aursu.17` installed it) |
| listed HTTPS mirror announcing `aursu.16` as 2099 | refused: the signature does not name this release asset |
| `aursu.17` → `aursu.18` through the default feed | updated, binary on disk equals the release |

A review before the tag caught one false claim in my release text: it said an update commits on all nodes or none. Only the verification is all-or-none. If a commit fails on one node after others succeeded, those keep the new binary on disk and run it at their next restart. The release text was corrected before the tag. The design is in notes [78](https://github.com/aursu/minio/blob/master/fork/notes/78-self-update.md) and [186](https://github.com/aursu/minio/blob/master/fork/notes/186-signed-update-bound-to-release.md).
