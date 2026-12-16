---
title: "A Fast Loop, and Whether an IDE Is Worth US$20 a Month"
date: 2026-12-10 12:00:00 +0100
categories: [school-portal, tooling, workflow]
description: "Moving the IDE, JDK, Node.js, and running Spring Boot app onto my Mac for fast feedback while keeping databases and Testcontainers on the home server, and evaluating IntelliJ IDEA Ultimate against JetBrains' free options."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

In
[MinIO on One Server and a Split Development Loop](/school-portal/2026/12/09/minio-on-one-server-and-a-split-development-loop.html),
the plan kept [Java](https://dev.java/),
[Spring Boot](https://spring.io/projects/spring-boot), and builds inside
[Docker](https://www.docker.com/) on my home server so my Mac ran only
[Vite](https://vite.dev/). Once I thought about actually writing backend
code day to day, the priority flipped: **a fast edit–compile–run loop
matters more than keeping the JVM off my Mac.**

## Hybrid local–remote development loop

Waiting tens of seconds for a remote `docker build` after every small Java
change breaks focus. Running Spring Boot directly from an IDE on the Mac
with
[Spring Boot DevTools](https://docs.spring.io/spring-boot/reference/using/devtools.html)
restarts the backend in a couple of seconds after a save, while Vite
reloads React components in fractions of a second.

The revised split puts the interactive tools on my Mac (16 GB RAM) and
leaves stateful services and heavy container work on my home server:

| Machine | Runs | Footprint & role |
|---|---|---|
| Mac | IntelliJ IDEA, [VS Code](https://code.visualstudio.com/), JDK 25, [Node.js](https://nodejs.org/) LTS, Spring Boot with DevTools (0.5–1 GB), Vite dev server (<0.5 GB) | Roughly 4–4.5 GB total (IDE 2–3 GB) — comfortable inside 16 GB RAM, with near-instant reload on both frontend and backend |
| Home server | [PostgreSQL](https://www.postgresql.org/) and [MinIO](https://github.com/aursu/minio) for development, [Testcontainers](https://testcontainers.com/), full builds, release images, and the portal sync container | Keeps databases, test containers, and full Docker builds off the Mac |

Two pieces wire the Mac cleanly to the home server without syncing any
files:

- **Database and object storage over [SSH](https://www.openssh.com/):**
  the locally running Spring Boot app talks to PostgreSQL and MinIO on my
  home server through an SSH local port forward.
- **Remote Testcontainers via `DOCKER_HOST`:** Testcontainers does not
  require a local Docker daemon on the Mac. Pointing `DOCKER_HOST` at the
  home server's mutual-TLS Docker API lets `./gradlew test` on the Mac
  spin up real PostgreSQL containers remotely on the server:

  ```bash
  export DOCKER_HOST=tcp://remote-server:2376
  export DOCKER_TLS_VERIFY=1
  export DOCKER_CERT_PATH="$HOME/.docker/remote-certs"
  ./gradlew test
  ```

## IntelliJ IDEA: free tier vs. Ultimate (~US$20/month)

Moving Java development onto the Mac raised the next practical question:
is paying around US$20/month for IntelliJ IDEA Ultimate worth it, or is a
free setup enough?

Starting with
[IntelliJ IDEA 2025.3](https://blog.jetbrains.com/idea/2025/12/intellij-idea-unified-release/),
[JetBrains](https://www.jetbrains.com/) merged Community and Ultimate into a
[single unified distribution](https://lp.jetbrains.com/intellij-idea-unified-faq/):

- **Included in the free tier:** Java, [Gradle](https://gradle.org/),
  [Git](https://git-scm.com/), refactoring, debugger, basic Spring syntax
  highlighting, the Spring Boot project wizard, and database connections.
- **Behind the Ultimate subscription** (US$19.90/month plus VAT, rising to
  US$21.90/month from February 1, 2027): full Spring Boot 4 tooling (bean dependency graph,
  endpoint explorer, built-in HTTP client) plus full
  [TypeScript](https://www.typescriptlang.org/) and JavaScript support in
  the same window.

Paying around US$20 a month plus VAT for an IDE whose day-to-day usage is still
unproven makes little sense when free setups cover both halves of the
stack:

- **IntelliJ IDEA (free tier)** for the Java and Spring Boot backend;
- **VS Code** for the React and TypeScript frontend (already my daily
  editor, with strong TypeScript and React tooling), or
  **[WebStorm](https://blog.jetbrains.com/blog/2024/10/24/webstorm-and-rider-are-now-free-for-non-commercial-use/)**,
  which has been free for personal, non-commercial, and open-source use
  since October 2024 with the full paid feature set (with mandatory
  anonymous usage telemetry).

Ultimate's real advantage over that pair is convenience and Spring depth:
one IDE for both languages, plus the Spring bean graph, endpoint view, and
HTTP client. Rather than paying up front, the unified IntelliJ IDEA
installer includes a **30-day Ultimate trial**. Turning that trial on once
Spring Boot work actually starts makes it easy to judge whether the extra
tools justify a monthly subscription — which can be cancelled at any time.

## Checking JetBrains' free licence categories

JetBrains lists several free licence tracks under *Students, Teachers &
Community*. Walking through them honestly rules each one out for this
application:

| Category | Applies here? | Why |
|---|---|---|
| Students and teachers | No | Requires a university/college email or ISIC card and belongs to the student personally — not mine to claim for my own project |
| Open Source projects | Not for this app | Covers active OSI-licensed open-source repositories (typically requiring 3–6 months of history and a core-maintainer role). My public [MinIO fork](https://github.com/aursu/minio) (started November 19, 2026) may qualify later, but an open-source licence does not cover a private application |
| Classroom assistance, non-academic educators, Developer Recognition, developer communities | No | Reserved for accredited schools, course instructors, recognised community champions (MVPs, Java Champions, Docker Captains, and similar), or active meetup organisers |
| Content creators | Not yet | Aimed at technical publishers with an established audience, not a newly launched notebook |

## Decision

- **Fast local loop:** run IntelliJ IDEA, VS Code, JDK 25, Node.js LTS,
  Spring Boot (with DevTools), and Vite on my Mac; keep PostgreSQL, MinIO,
  remote Testcontainers, and full builds on my home server.
- **No paid IDE up front:** use IntelliJ IDEA's free tier for Java and
  VS Code for the frontend, keeping the built-in 30-day Ultimate trial
  (no card required) in reserve for when Spring Boot work gets underway.

With the development loop settled on paper, one last infrastructure choice
remained before writing code: picking the cloud target for backups — and
deciding between a personal [OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/online-cloud-storage)
account and a business tenant.
