---
layout: page
title: MinIO Client (mc)
permalink: /downloads/mc/
lead: The mc command-line client from aursu/mc, built for Linux on amd64 and arm64.
---

<div class="downloads" markdown="1">

## Binary

| Platform | File | Checksum |
|---|---|---|
| Linux amd64 | [mc-linux-amd64](https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64) | [sha256](https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64.sha256sum) |
| Linux arm64 | [mc-linux-arm64](https://github.com/aursu/mc/releases/latest/download/mc-linux-arm64) | [sha256](https://github.com/aursu/mc/releases/latest/download/mc-linux-arm64.sha256sum) |

The links always lead to the latest release. Install on amd64
(use `arm64` in the names on arm64):

```sh
curl -fLO https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64
curl -fLO https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64.sha256sum
mv mc-linux-amd64 mc
sha256sum -c mc-linux-amd64.sha256sum
chmod +x mc
sudo mv mc /usr/local/bin/
mc --version
```

## Container image

```sh
docker run --rm ghcr.io/aursu/mc --version
```

Pin a release tag rather than relying on the default one; the tags are on the
[package page](https://github.com/aursu/mc/pkgs/container/mc).

</div>

<p class="note">Release notes and older versions: <a href="https://github.com/aursu/mc/releases">aursu/mc releases</a>.</p>
