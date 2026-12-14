---
title: "MinIO on One Server and a Split Development Loop"
date: 2026-12-09 16:00:00 +0100
categories: [school-portal, storage, architecture]
description: "Q&A settling the remaining architecture questions: single-node single-drive MinIO, keeping heavy builds on the home server while running Vite locally, public DNS for a private LAN IP, and repository layout."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

After settling the database choice in
[SQLite or PostgreSQL](/school-portal/2026/12/09/sqlite-or-postgresql.html),
several practical questions from
[Choosing the Stack](/school-portal/2026/12/09/choosing-the-stack.html)
still needed concrete answers before writing any code: how
[MinIO](https://github.com/minio/minio) behaves on a single home server, where the
development loop should run, whether a public DNS record pointing to a
private IP is acceptable, and where the new code should live.

## Q: Can MinIO run on one server as a single Docker process?

Yes — **one process, one container, one volume**. MinIO calls this
**single-node single-drive (SNSD)** mode. My
[MinIO fork](https://github.com/aursu/minio) (`ghcr.io/aursu/minio`) was
already verified on my home server in this mode and is ready to serve
requests within 1–2 seconds of startup:

```bash
minio server /data --console-address :9001
```

### What is lost without a cluster

In multi-drive setups, MinIO protects objects with **erasure coding**: each
object is split into data and parity blocks spread across independent
disks, surviving drive loss and silent bit rot. On a single drive there is
no erasure coding — durability equals the durability of the underlying
logical volume.

Pointing MinIO at several directories on the same host would not fix that:
my home server only has two physical NVMe drives, so faking a multi-drive
pool on top of them would be self-deception. Real durability has to come
from **off-box backups** (for instance, mirroring buckets outside the
server with [`mc mirror`](https://github.com/aursu/mc)
or a dedicated backup tool).

### Why use MinIO at all for one user

For the **S3 protocol** — a clean **Storage Abstraction** boundary. The
[Java](https://dev.java/) API speaks S3 rather than local filesystem paths.
The phone uploads exercise-book photos directly to MinIO via presigned
URLs so megabytes of images never stream through the API process, and
moving to another S3-compatible store later changes only an endpoint URL.

## Q: Where should dev servers and builds run?

Keeping heavy workloads on my home server and light tooling on my Mac
splits the development loop down the middle:

| Machine | Runs | Why |
|---|---|---|
| Home server | [PostgreSQL](https://www.postgresql.org/), MinIO, [Spring Boot](https://spring.io/projects/spring-boot) API, [Gradle](https://gradle.org/) builds and tests | Keeps containers, databases, and JVM builds off the Mac |
| Mac | Editor, [Git](https://git-scm.com/), [Vite](https://vite.dev/) dev server ([Node.js](https://nodejs.org/) LTS 24 via [Homebrew](https://brew.sh/)) | Preserves instant hot reload when editing React components |

Three mechanics make that split workable without syncing a workspace folder
to the server:

- **Remote builds via Docker build context:** Gradle compilation and tests
  run inside `docker build`. The [Docker](https://www.docker.com/) CLI
  packs the local source tree as a build context and sends it over the
  Docker API, while a [BuildKit](https://docs.docker.com/build/buildkit/)
  cache mount keeps downloaded Gradle dependencies warm on the server so
  rebuilds should finish in tens of seconds (to be measured).
- **Local hot reload with a Dev Proxy:** Vite runs on the Mac (pinned to
  Node.js 24 LTS via `.node-version`) so saving a frontend file updates the
  browser in fractions of a second. Vite proxies `/api` over an
  [SSH](https://www.openssh.com/) tunnel to the Spring Boot container on
  the home server:

  ```typescript
  // vite.config.ts
  import { defineConfig } from "vite";
  import react from "@vitejs/plugin-react";

  export default defineConfig({
    plugins: [react()],
    server: {
      proxy: {
        "/api": "http://localhost:8080",
      },
    },
  });
  ```

- **Google sign-in works in development:** because Google permits
  `http://localhost` as an OAuth redirect URI, forwarding port `8080` over
  SSH lets the API on the server handle the login callback as if it ran
  locally during Vite runs.

## Q: Is a public DNS record pointing to a private LAN IP acceptable?

Yes. Publishing an `A` record such as `school.example.com → 192.168.x.x`
in public DNS is an accepted trade-off for a LAN-only home application. It
gives the application a real host name, which Google sign-in needs (it
refuses bare IP addresses), and a certificate from
[Let's Encrypt](https://letsencrypt.org/) through the DNS-01 challenge that
phones trust without any setup, all without exposing the application
outside the home network. The cost is that the record reveals one private
address of my home network, which tells an outsider very little.

## Q: Where should the sync worker live from day one?

In the dedicated private application repository right away, rather than
starting inside the home infrastructure repository and migrating it later.
The first commit in that repository starts with `sync/`:

- a `Dockerfile` pinned to a verified release tag of Microsoft's
  [Playwright MCP](https://github.com/microsoft/playwright-mcp) image
  (`mcr.microsoft.com/playwright/mcp`);
- a [Docker Compose](https://docs.docker.com/compose/) file defining the
  named volume for the persistent browser profile;
- `.env.example` and `.gitignore` so real portal credentials never enter
  Git.

With every open question from the initial architecture settled, two parts
of those answers immediately invited deeper dives of their own: how
off-box backups for PostgreSQL and MinIO should actually work, and how
Docker build contexts and BuildKit cache mounts move code to a remote
server without syncing anything.
