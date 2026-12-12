---
title: "Reusing a Browser Session with noVNC and Playwright MCP"
date: 2026-12-09 10:00:00 +0100
categories: [school-portal, automation, docker]
description: "Adapting a containerised Playwright MCP and noVNC setup so login happens by hand once, the password is stored nowhere, and MCP and scripts share one browser profile."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

The hardest open question in the first design was where to keep the school
portal password — in [macOS Keychain](https://support.apple.com/guide/keychain-access/welcome/mac)
or encrypted with [SOPS](https://github.com/getsops/sops) — and how to feed
it into a container without letting the AI see it. A tool I had already
built for a [Jira](https://www.atlassian.com/software/jira) portal at work
pointed to a different answer: do not store the password anywhere at all.

## Interactive login once, headless runs after

Instead of automating the login form, the container runs a minimal virtual
desktop stack so [Chromium](https://www.chromium.org/Home/) can be driven
by hand when a login is needed:

- **[Xvfb](https://www.x.org/releases/X11R7.7/doc/man/man1/Xvfb.1.xhtml)**
  (X Virtual Framebuffer) provides an in-memory X11 display inside a
  headless Linux container, so Chromium can render a full graphical window
  without a physical monitor.
- **[x11vnc](https://github.com/LibVNC/x11vnc)** exposes that virtual X11
  display over the VNC protocol.
- **[noVNC](https://novnc.com/)**, served through
  [websockify](https://github.com/novnc/websockify), bridges VNC to
  WebSockets and opens the virtual desktop in an ordinary browser tab.

When a login is needed, a separate login task launches Chromium headed on
that display. I open the noVNC tab, type the credentials myself into a real
Chromium window, and finish login by hand. Chromium writes the resulting
cookies and storage state into a persistent
[Docker](https://www.docker.com/) named volume mounted at `/profile`. Every
subsequent run is headless and reuses that profile.

The password never enters Keychain, SOPS, a wrapper script, container
memory after login, or the AI's context. If the student's portal account
ever requires two-factor authentication, manual login handles it without
any extra automation code.

## One official image instead of layering packages

The work tool runs on Microsoft's official
[Playwright MCP](https://github.com/microsoft/playwright-mcp) image
(`mcr.microsoft.com/playwright/mcp`), which ships the MCP server,
[Playwright](https://playwright.dev/), [Node.js](https://nodejs.org/), and
matching browser binaries as a single tested bundle.

There is a subtle trap when trying to assemble the same stack manually:
installing `@playwright/mcp` via [npm](https://www.npmjs.com/) on top of
Microsoft's `playwright:*-noble` base image leads to browser version
mismatches. The MCP package pins its own Playwright core version, which
often expects a different Chromium revision than the one baked into the
base image. Using the official MCP image directly avoids that drift.

Switching to that image also changes the scripting language in the design
from [Python](https://www.python.org/) to Node.js ESM (`.mjs`), because
Node.js and Playwright are already inside the image.

## Two modes sharing one profile

Once the password no longer passes through the AI, the earlier reason for
rejecting Playwright MCP disappears. The same `/profile` volume can serve
two distinct workflows:

- **Interactive exploration via MCP (`docker exec -i`).** The AI attaches
  to the MCP server inside the running container to inspect portal pages,
  discover enabled modules, or answer one-off questions such as what a
  teacher wrote in a specific lesson.
- **Repeatable scraping scripts.** Scheduled or on-demand extraction runs
  headless scripts that parse assignments into structured JSON on `stdout`.

Chromium stores profile state in [SQLite](https://www.sqlite.org/)
databases guarded by lock files (`SingletonLock`, `SingletonCookie`,
`SingletonSocket`), so two browser processes cannot open `/profile` at the
same time. To keep scripts from locking out MCP or mutating the saved
session, scripts mount `/profile` read-only (`:ro`) and never start Chromium on it
directly: each run copies `/profile` into a temporary directory, skips both
the `Singleton*` lock entries and bulky cache directories, launches
Chromium against the throwaway copy, and deletes it on exit.

```javascript
import { access, cp, mkdtemp, readdir, rm } from "node:fs/promises";
import { constants } from "node:fs";
import { tmpdir } from "node:os";
import { basename, join } from "node:path";
import { chromium } from "playwright";

const BROWSERS = process.env.PLAYWRIGHT_BROWSERS_PATH ?? "/ms-playwright";

// Copying the caches wastes time; copying the Singleton* entries makes
// Chromium believe the copy is already in use.
const SKIP = new Set([
  "Cache", "Code Cache", "GPUCache", "ShaderCache", "GrShaderCache",
  "DawnCache", "DawnGraphiteCache", "DawnWebGPUCache",
  "component_crx_cache", "extensions_crx_cache",
  "SingletonLock", "SingletonCookie", "SingletonSocket",
]);

// The image ships only the full Chromium build. Newer Playwright revisions
// use chrome-linux64, older ones chrome-linux.
export async function findFullChromium() {
  const entries = await readdir(BROWSERS, { withFileTypes: true });
  for (const entry of entries) {
    if (!entry.isDirectory() || !entry.name.startsWith("chromium-")) continue;
    for (const layout of ["chrome-linux64", "chrome-linux"]) {
      const candidate = join(BROWSERS, entry.name, layout, "chrome");
      try {
        await access(candidate, constants.X_OK);
        return candidate;
      } catch {
        // not this layout; try the next one
      }
    }
  }
  throw new Error(`No full Chromium under ${BROWSERS}`);
}

export async function withSession(profileDir, fn) {
  const workDir = await mkdtemp(join(tmpdir(), "profile-"));
  let context;

  try {
    // A filter that returns false prunes the whole subtree.
    await cp(profileDir, workDir, {
      recursive: true,
      filter: (src) => !SKIP.has(basename(src)),
    });

    context = await chromium.launchPersistentContext(workDir, {
      executablePath: await findFullChromium(),
      headless: true,
      args: ["--no-sandbox", "--disable-background-networking"],
    });

    const page = context.pages()[0] ?? (await context.newPage());
    return await fn(page);
  } finally {
    // Close before deleting, or Chromium may still be writing into workDir.
    if (context) await context.close().catch(() => {});
    await rm(workDir, { recursive: true, force: true }).catch(() => {});
  }
}
```

Two details in that helper come directly from real failures:

- **Skipping `Singleton*` and caches is mandatory.** Copying
  `SingletonLock` into `workDir` makes Chromium believe the throwaway copy
  is already locked by the running browser in the same container, causing
  the exact "profile in use" error the copy was meant to avoid. Dropping
  the cache directories cuts a ~40 MB profile down to a few megabytes per
  run. (Because SQLite writes are file-level, the copy is safest when MCP
  is idle, and the `:ro` mount ensures a script can never corrupt
  `/profile`.)
- **Explicit `executablePath` to the full Chromium binary.** With
  `headless: true`, Playwright defaults to looking for a
  `chromium_headless_shell` build. The official `playwright/mcp` image does
  not ship `chromium_headless_shell` — only the full Chromium binary under
  `/ms-playwright/chromium-*/` — so omitting `executablePath` causes a
  startup error telling you to run `npx playwright install`.
  That error suggests exactly the wrong fix: it would download a second set
  of browsers into an image that already has one.

One detail is a correction of the original. The work version passed
`force: false, errorOnExist: false` to `cp`, with a comment saying they
keep a single unreadable file from aborting the copy. They do not: both
options only decide what happens when a destination file already exists,
and a fresh `mkdtemp` directory has none. What keeps the copy clean is the
filter, which leaves the lock entries behind.

## Operational details worth keeping

Running a virtual display stack and a separate login browser inside
containers fails in predictable ways unless a few details are handled
explicitly:

- **`x11vnc -forever` and a pinned `-rfbport`.** By default, `x11vnc` exits
  as soon as the first VNC client disconnects; `-forever` keeps it running
  for later logins. Pinning `-rfbport` stops it from silently drifting to
  `5901` if `5900` is busy, which would break `websockify`'s target port.
- **Fail-fast display supervision with `wait -n -p`.** The container
  entrypoint owns only the three display services (`Xvfb`, `x11vnc`, and
  `websockify`), not the browser itself. In
  [Bash](https://www.gnu.org/software/bash/) 5.1+, `wait -n -p` blocks
  until *any* child exits and captures its PID, and `|| status=$?` stops
  `set -e` from aborting before the diagnostic line prints which service
  died. Any exit counts as a failure, even with status 0: none of the
  three should ever stop while the container runs. The `trap` is an
  addition to the work version: on `docker stop` it stops the three
  services and exits cleanly instead of reporting a crash. It also matters
  if the script ever runs as PID 1, which ignores `SIGTERM` unless it has a
  handler:

  ```bash
  #!/usr/bin/env bash
  set -euo pipefail

  declare -A SERVICE

  # docker stop: stop the services cleanly instead of reporting a failure
  trap 'kill -TERM "${!SERVICE[@]}" 2>/dev/null || true; wait; exit 0' TERM INT

  Xvfb "$DISPLAY" -screen 0 "$SCREEN" -nolisten tcp &
  SERVICE[$!]=Xvfb

  x11vnc -display "$DISPLAY" -rfbauth "$HOME/.vnc/passwd" -localhost \
         -rfbport "$VNC_PORT" -forever -quiet &
  SERVICE[$!]=x11vnc

  websockify --web "$NOVNC_WEB" "0.0.0.0:$WEB_PORT" "127.0.0.1:$VNC_PORT" &
  SERVICE[$!]=websockify

  dead_pid=""
  status=0
  wait -n -p dead_pid || status=$?

  echo "${SERVICE[$dead_pid]:-a service} (pid ${dead_pid:-?}) exited unexpectedly (status $status)" >&2
  exit 1
  ```

- **Graceful browser shutdown with `SIGTERM`, never `SIGKILL`.** Because
  the interactive login browser runs separately from the display
  entrypoint, a dedicated stop script closes it cleanly after login. It
  locates only the main Chromium process via `/proc/<pid>/comm` and
  `/proc/<pid>/cmdline` (the `chrome` / `chromium` process without
  `--type=`, leaving renderers to their parent and avoiding matching the
  script's own command line), sends `SIGTERM`, waits for exit, and refuses
  to escalate to `SIGKILL`. That gives Chromium time to flush cookies to
  `/profile` and remove its `Singleton*` lock files.

## Adapting the work setup for my home server

The Jira setup was built for Docker Desktop on Windows inside a corporate
network. Bringing it home requires changing how the container is hosted,
built, and started:

| Work setup | Home design |
|---|---|
| Docker Desktop on Windows | Home server; noVNC bound to `127.0.0.1:6080`, reached via SSH tunnel |
| Scripts mounted from host via bind mount | Scripts copied into the image via Docker build context; output to `stdout` |
| Always-on container (`restart: unless-stopped`) | Started on demand and stopped with `down` (without `-v`); `/profile` persists |
| Corporate CA layer, Jira scripts, private corporate registry | Stripped out; local image built directly on the home server |
| Older pinned MCP image tag | Pinned to a verified current release tag of `mcr.microsoft.com/playwright/mcp` |
| Node.js `.mjs` scripts | Node.js `.mjs` (replacing Python from the first design) |

Three of those changes are architectural rather than cosmetic:

- **Loopback-only noVNC over an [SSH](https://www.openssh.com/) tunnel.**
  Binding noVNC to `127.0.0.1:6080` on the home server keeps the VNC viewer
  off the home network. When a login is needed, I open a local port forward
  from my Mac:

  ```bash
  ssh -L 6080:127.0.0.1:6080 remote-server
  ```

  Local port `6080` on the Mac forwards over SSH to `127.0.0.1:6080` on the
  server, and disappears as soon as the SSH session closes.
- **Image-baked scripts instead of bind mounts.** When the Docker daemon
  runs on a remote server, host bind mounts (`-v`) resolve paths on the
  server, not on the Mac. Copying scripts into the image during
  `docker build` sends them through the Docker build context over the API
  with no workspace synchronisation required.
- **On-demand lifecycle instead of a permanent service.** Always-on
  services on the home server belong in declarative host configuration
  managed by [Ansible](https://www.ansible.com/). Running this container on
  demand with [Docker Compose](https://docs.docker.com/compose/) and
  stopping it with `docker compose down` (without `-v`) keeps the host
  clean while preserving the `/profile` volume between runs.

## The unknown: how long a session lives

The portal's login form has a "stay signed in" option, but its real
lifetime is unknown until the first login. If the session survives for days
or weeks, manual login over noVNC is rare. If it expires after a few hours,
every check requires opening the SSH tunnel and logging in by hand again —
annoying, even if the password stays completely unstored.

## What changes in the plan

With manual login and Playwright MCP in place, the rollout simplifies:

- **Secret storage drops out** and becomes a one-time interactive login
  through noVNC over SSH.
- **Page discovery moves to MCP:** instead of writing a separate script to
  dump raw pages, the AI inspects the homework section directly through
  Playwright MCP once the session is open.
- **Two decisions remain open:** whether to log in with the student's
  account or a parent account, and whether to keep assignment history in
  the repository.

Borrowing the Jira setup eliminated password storage completely — right up
until I asked whether a virtual display and an SSH tunnel made sense for a
school account with no two-factor login at all.
