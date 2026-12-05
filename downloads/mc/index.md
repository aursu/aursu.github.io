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
curl -fLO https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64.minisig
minisign -Vm mc-linux-amd64 -P RWTvgOld+/06Lrk1N2l2Xl/dlFuXqfNFB94zvnrREww9vLNQix3OIt16
curl -fLO https://github.com/aursu/mc/releases/latest/download/mc-linux-amd64.sha256sum
mv mc-linux-amd64 mc
sha256sum -c mc-linux-amd64.sha256sum
chmod +x mc
sudo mv mc /usr/local/bin/
mc --version
```

Every binary has a [minisign](https://jedisct1.github.io/minisign/) signature
next to it, `mc-linux-<arch>.minisig`, made with the fork's release key
`RWTvgOld+/06Lrk1N2l2Xl/dlFuXqfNFB94zvnrREww9vLNQix3OIt16` (key ID
`2E3AFDFB5DE980EF`, shared with the server). It is the key `mc update` checks
(`defaultMinisignPubkey` in
[cmd/update-main.go](https://github.com/aursu/mc/blob/master/cmd/update-main.go);
also in the [README](https://github.com/aursu/mc#binary-download)).
The checksum only shows that the download is complete; the signature shows
that the binary is the fork's release. Without minisign, leave out the second
and third commands.

## Container image

```sh
docker run --rm ghcr.io/aursu/mc --version
```

Every binary has a [minisign](https://jedisct1.github.io/minisign/) signature
next to it, `mc-linux-<arch>.minisig`, made with the fork's release key
`RWTvgOld+/06Lrk1N2l2Xl/dlFuXqfNFB94zvnrREww9vLNQix3OIt16` (key ID
`2E3AFDFB5DE980EF`, shared with the server). It is the key `mc update` checks
(`defaultMinisignPubkey` in
[cmd/update-main.go](https://github.com/aursu/mc/blob/master/cmd/update-main.go);
also in the [README](https://github.com/aursu/mc#binary-download)).
The checksum only shows that the download is complete; the signature shows
that the binary is the fork's release. Without minisign, leave out the second
and third commands.

Pin a release tag rather than relying on the default one; the tags are on the
[package page](https://github.com/aursu/mc/pkgs/container/mc).

</div>

<p class="note">Release notes and older versions: <a href="https://github.com/aursu/mc/releases">aursu/mc releases</a>.</p>
