---
title: "How Code Reaches a Build Server Without Syncing Anything"
date: 2026-12-09 17:00:00 +0100
categories: [school-portal, docker, build]
description: "How a remote Docker CLI ships source code via build context instead of bind mounts, separates compile and runtime with multi-stage builds, and keeps Gradle fast with BuildKit cache mounts."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

In
[MinIO on One Server and a Split Development Loop](/school-portal/2026/12/09/minio-on-one-server-and-a-split-development-loop.html),
there was one sentence where I lost the thread:

> The Docker CLI packs the local source tree as a build context and sends
> it over the Docker API, while a BuildKit cache mount keeps downloaded
> Gradle dependencies warm on the server so rebuilds should finish in tens
> of seconds (to be measured).

Because that mechanism is the backbone of keeping heavy builds on my home
server without maintaining a synced copy of the repository there, it is
worth walking through piece by piece.

## 1. `docker` on my Mac is only a remote control

[Docker](https://www.docker.com/) uses a **Client–Daemon architecture**.
When I run `docker --context remote ...` on my Mac, the local `docker`
binary does not build images or start containers locally. It sends API
requests over the network — authenticated with mutual TLS on Docker's
standard port `2376` — to `dockerd` on my home server, and all actual work
runs there.

## 2. Bind mount vs. build context: two ways files enter Docker

Mixing these two mechanisms up is easy, and getting them backwards causes
silent failures on a remote Docker daemon.

- **Bind mount (`-v`) transfers nothing.** Running
  `docker --context remote run -v ~/project:/src ...` tells `dockerd` on
  the home server: *"take the directory at that path **on your own disk**
  and mount it into the container."* When the path does not exist on the
  server, Docker does not fail — it silently creates an empty directory.
  Using `-v` across machines would require copying or syncing the project
  folder onto the server first.
- **Build context (`docker build .`) transfers files automatically.** The
  trailing `.` is the *build context*. The Docker CLI on my Mac streams
  the local directory — skipping anything matched by `.dockerignore` —
  over the Docker API to
  [BuildKit](https://docs.docker.com/build/buildkit/) on the home server,
  which builds the image there.

On repeat builds, BuildKit synchronises only the files whose hashes or
metadata changed since the last build instead of resending the whole tree.
Nothing needs to be synced manually, no stale checkout sits on the home
server, and every build sees the exact current working tree on my Mac.

| Mechanism | Who resolves the path | Files sent over Docker API | Left on server | Needs workspace sync |
|---|---|---|---|---|
| Bind mount (`-v`) | Remote `dockerd` | No | Empty dir if path missing | Yes |
| Build context (`docker build .`) | Local `docker` CLI | Yes (delta on rebuilds) | Only the built image | No |

<figure class="diagram">
{% include diagrams/school-portal-remote-build.svg %}
<figcaption>Only the build context travels. The cache and the finished image stay on the server.</figcaption>
</figure>

A `.dockerignore` file next to the `Dockerfile` keeps bulky or sensitive
local directories out of the build context:

```dockerignore
.git
.env
node_modules
build
.gradle
```

## 3. Multi-stage builds with Gradle: the kitchen and the plate

[Gradle](https://gradle.org/) is the [Java](https://dev.java/) build tool:
it downloads dependencies, compiles source code, runs tests, and packages
an executable JAR. Rather than installing a JDK and Gradle on my Mac,
Gradle runs inside `docker build` using the **Multi-Stage Build** pattern
(separating the build environment from the runtime image):

```dockerfile
# syntax=docker/dockerfile:1

# Stage 1 ("the kitchen"): JDK and Gradle compile and test the code
FROM eclipse-temurin:25-jdk AS build
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew build

# Stage 2 ("the plate"): JRE and compiled JAR only
FROM eclipse-temurin:25-jre
COPY --from=build /src/build/libs/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

Both stages use [Eclipse Temurin](https://adoptium.net/) images, but with
different roles:

- **Stage 1 ("the kitchen")** has the full JDK, Gradle, source files, and
  test dependencies needed to compile and test the application.
- **Stage 2 ("the plate")** contains only the Java Runtime Environment
  (JRE) and the compiled `app.jar` copied across from Stage 1.

The final image keeps only Stage 2. The compiler, source tree, and test
libraries stay behind, keeping the runtime container small.

## 4. BuildKit cache mount: the pantry that stays stocked

Without caching, every `docker build` starts from a clean filesystem and
Gradle would re-download hundreds of megabytes of
[Spring Boot](https://spring.io/projects/spring-boot) and transitive
dependencies on every run.

The cache mount directive solves that:

```dockerfile
RUN --mount=type=cache,target=/root/.gradle ./gradlew build
```

It tells BuildKit to mount a persistent cache directory stored **on the
home server between builds**, exclusively for the duration of that `RUN`
step, **without ever baking it into the resulting image layer**. Gradle
stores downloaded dependencies and incremental build outputs there; on the
next build, it reuses them and recompiles only what changed.

Putting the whole kitchen analogy together:

- **Build context** — the parcel of fresh ingredients sent from my Mac on
  each build.
- **Cache mount** — the pantry in the kitchen: stays stocked between
  builds on the server, never ends up on the plate.
- **Final image** — the plate: just the JRE and `app.jar`.

## 5. Expected build times and what this gives me

- **First build:** takes minutes while Gradle downloads dependencies into
  the BuildKit cache mount for the first time.
- **Subsequent builds:** expected to take tens of seconds — an estimate to
  measure against real timings once the Spring Boot skeleton is built, not
  a verified benchmark yet.

Everything heavy (JDK, Gradle, compilation, tests, and the built image)
stays on my home server; my Mac holds only the editor and
[Git](https://git-scm.com/), and Docker handles file delivery on every
build automatically.

With remote builds clear, the other open question from the split setup was
durability: how nightly off-box backups for
[PostgreSQL](https://www.postgresql.org/) and single-drive
[MinIO](https://github.com/minio/minio) should work.
