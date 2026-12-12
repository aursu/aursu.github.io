---
layout: post
title: "Publish the Image You Tested, Not a Rebuild"
date: 2026-11-23 22:00:00 +0100
series: minio-fork
categories: minio ci docker
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The release workflow for the MinIO fork builds the image once, checks the
  version stamped into it and a console login through Keycloak, and pushes
  that same image. I checked when a second build would have produced the same
  image: only when every step comes from the cache.
---

With a Dockerfile that builds the server from source, the fork needed a workflow to publish its image to `ghcr.io/aursu/minio`. Upstream's release pipeline was never in the repository, so I wrote one: [`release-image.yml`](https://github.com/aursu/minio/blob/master/.github/workflows/release-image.yml), a single [GitHub Actions](https://docs.github.com/en/actions) job ([#42](https://github.com/aursu/minio/pull/42)).

## One build, two checks, one push

| Step | What it does |
|---|---|
| Release name | for a tag, checks the form `RELEASE.<YYYY-MM-DDTHH-MM-SSZ>.aursu.<N>`; anything else is a development build |
| Build | `Dockerfile.release` for linux/amd64, loaded into the runner's Docker |
| Version stamp | for a tag, `minio --version` must print exactly `minio version <tag> (commit-id=<tagged commit>)` |
| Console login through Keycloak | a full console sign-in against a real identity provider |
| Publish | for a tag only: the checked image gets `:<tag>` and `:latest` and is pushed |

A release is an annotated tag on a master commit. Pull requests that touch the image's inputs run the same job without the push.

The login check is the one I care about most. A script starts [Keycloak](https://www.keycloak.org/) 26.8.2 and the new image configured for OpenID, then walks the console's sign-in as a browser would: the login form, the callback with code and state, the session cookie. It signs in twice, once with a token claim granting `consoleAdmin` and once with `readonly`. The admin API calls must answer 200 for the first and 403 for the second. The second sign-in is the control: it proves the rights come from the identity provider's claim, not from a default. A copy of the script with the expectation reversed failed, as it should. The check costs about a minute, and an image that cannot sign anyone in is never published.

## Why the push uses the checked image

The obvious way to publish with [`docker/build-push-action`](https://github.com/docker/build-push-action) is a second step with `push: true`. It finds every layer in the cache, the reasoning goes, so it pushes the same thing. My first draft did that. I replaced it with `docker tag` and `docker push` of the image the checks ran against, and wrote in the note that the second build "produces a new image even with every layer from the cache".

When I came back to this workflow on 12 December to write it up, I tested that sentence, and it was wrong. With the same [buildx](https://github.com/docker/buildx) driver the workflow uses (`docker-container`, buildx 0.38.1), I built a small image with `--load`, then built the same Dockerfile again into an OCI archive:

| Second build | Config digest | Layers |
|---|---|---|
| from the cache | the same as the loaded image | the same |
| with `--no-cache` | different (new `created` time) | the `RUN` layer differs |

When every step hits the cache, the second build gives back the image that was checked. The rule still holds, but for a narrower reason: a second build is the same image only as long as every step is found in the cache, and the [GitHub Actions cache](https://docs.docker.com/build/cache/backends/gha/) evicts entries and promises nothing. After a miss, the push is a binary nobody ran. Tagging the checked image costs nothing and makes the question go away. I corrected the note with a dated block ([#205](https://github.com/aursu/minio/pull/205)).

## Pinned by commit

The other workflows in the repository use actions by major tag, like `actions/checkout@v4`. This job has `packages: write`, so a moved tag would let someone else's code push to the fork's registry. Here every action is pinned to a commit SHA, with the version in a comment:

```yaml
uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
```

## The first tag

The first release was tagged the next morning, `RELEASE.2026-11-24T06-24-34Z.aursu.1`. The [run](https://github.com/aursu/minio/actions/runs/45340238924) took five minutes. The version step printed:

```
minio version RELEASE.2026-11-24T06-24-34Z.aursu.1 (commit-id=37fa04ea4e9d23431e9eb508b31dfde390fdc144)
```

That is the tagged commit, [`37fa04ea4`](https://github.com/aursu/minio/commit/37fa04ea4e9d23431e9eb508b31dfde390fdc144). Both tags were pushed with one digest, `sha256:9fadef64…`, and [the release report](https://github.com/aursu/minio/blob/master/fork/reports/06-release-aursu.1.md) confirmed that both pull anonymously. For the first time since `dl.min.io` went away, there was a MinIO server image with the full console that anyone could pull.

The details are in [the note on the workflow](https://github.com/aursu/minio/blob/master/fork/notes/18-release-workflow.md): the trigger paths, the tag check's test cases, and what was left for later (GitHub Release objects, signing, arm64).
