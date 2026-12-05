---
layout: page
title: Downloads
permalink: /downloads/
lead: Binaries and container images of the aursu/minio fork and its Operator. Binaries for Linux on amd64 and arm64, container images for linux/amd64.
---

| | Binary | Container image |
|---|---|---|
| **MinIO server** | [`minio`](/downloads/minio/) | `ghcr.io/aursu/minio` |
| **MinIO client** | [`mc`](/downloads/mc/) | `ghcr.io/aursu/mc` |
| **MinIO Operator** | none: installed from git | `ghcr.io/aursu/minio/operator`, `ghcr.io/aursu/minio/operator-sidecar` |

Every release is listed with its notes on GitHub:
[server releases](https://github.com/aursu/minio/releases),
[client releases](https://github.com/aursu/mc/releases).
The documentation is [here](/minio/).

## MinIO Operator

The Operator for Kubernetes comes from the fork
[aursu/operator](https://github.com/aursu/operator). Its releases are git tags
(`v7.1.1-aursu.<N>`, the newest is `v7.1.1-aursu.5`), not GitHub Releases, and
there is no binary to download: the Helm chart `helm/operator` is installed from
the repository at the tag, and it runs the images
`ghcr.io/aursu/minio/operator:v7.1.1-aursu.5` and
`ghcr.io/aursu/minio/operator-sidecar:v7.1.1-aursu.5`. The chart is not
published to a Helm or OCI registry.

- [Installing with Argo CD](https://github.com/aursu/operator/blob/master/fork/install.md)
- [Upgrading from the upstream Operator or an earlier release of the fork](https://github.com/aursu/operator/blob/master/fork/upgrade.md)
