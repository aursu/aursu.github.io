---
layout: page
title: MinIO Server
permalink: /downloads/minio/
lead: The minio server from aursu/minio, built for Linux on amd64 and arm64.
---

<div class="downloads" markdown="1">

## Container image

```sh
docker run -p 9000:9000 -p 9001:9001 \
  -v /srv/minio:/data \
  ghcr.io/aursu/minio server /data --console-address :9001
```

Pin a release tag (`RELEASE.<time>.aursu.<N>`) in production; the tags are on
the [package page](https://github.com/aursu/minio/pkgs/container/minio). The
image also contains `mc`.

## Binary

| Platform | File | Checksum |
|---|---|---|
| Linux amd64 | [minio-linux-amd64](https://github.com/aursu/minio/releases/latest/download/minio-linux-amd64) | [sha256](https://github.com/aursu/minio/releases/latest/download/minio-linux-amd64.sha256sum) |
| Linux arm64 | [minio-linux-arm64](https://github.com/aursu/minio/releases/latest/download/minio-linux-arm64) | [sha256](https://github.com/aursu/minio/releases/latest/download/minio-linux-arm64.sha256sum) |

The links always lead to the latest release. Install on amd64
(use `arm64` in the names on arm64):

```sh
curl -fLO https://github.com/aursu/minio/releases/latest/download/minio-linux-amd64
curl -fLO https://github.com/aursu/minio/releases/latest/download/minio-linux-amd64.minisig
minisign -Vm minio-linux-amd64 -P RWTvgOld+/06Lrk1N2l2Xl/dlFuXqfNFB94zvnrREww9vLNQix3OIt16
curl -fLO https://github.com/aursu/minio/releases/latest/download/minio-linux-amd64.sha256sum
mv minio-linux-amd64 minio
sha256sum -c minio-linux-amd64.sha256sum
chmod +x minio
sudo mv minio /usr/local/bin/
minio --version
```

Every binary has a [minisign](https://jedisct1.github.io/minisign/) signature
next to it, `minio-linux-<arch>.minisig`, made with the fork's release key
`RWTvgOld+/06Lrk1N2l2Xl/dlFuXqfNFB94zvnrREww9vLNQix3OIt16` (key ID
`2E3AFDFB5DE980EF`). It is the key the server checks when it updates itself
with `mc admin update` (`defaultMinisignPubkey` in
[cmd/update.go](https://github.com/aursu/minio/blob/master/cmd/update.go)).
The checksum only shows that the download is complete; the signature shows
that the binary is the fork's release. Without minisign, leave out the second
and third commands.

To run it as a service, follow
[the deployment guide](/minio/operations/deployments/baremetal-deploy-minio-server.html).

</div>

<p class="note">Release notes and older versions: <a href="https://github.com/aursu/minio/releases">aursu/minio releases</a>.</p>
