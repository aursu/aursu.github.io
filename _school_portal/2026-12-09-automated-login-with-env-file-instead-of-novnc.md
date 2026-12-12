---
title: "Automated Login with a .env File Instead of noVNC"
date: 2026-12-09 11:00:00 +0100
categories: [school-portal, automation, security]
description: "Why I dropped Xvfb and noVNC for a git-ignored .env file and an automated login script, keeping security proportional to what is at stake."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Adapting the virtual-desktop setup from work solved password storage
completely, but it came with real machinery:
[Xvfb](https://www.x.org/releases/X11R7.7/doc/man/man1/Xvfb.1.xhtml),
[x11vnc](https://github.com/LibVNC/x11vnc),
[noVNC](https://novnc.com/),
[websockify](https://github.com/novnc/websockify), an [SSH](https://www.openssh.com/) tunnel, and a
manual browser login every time the session expires. Looking at the plan
side by side with what was actually being protected, I pushed back:

> That setup exists because the [Jira](https://www.atlassian.com/software/jira)
> and [Confluence](https://www.atlassian.com/software/confluence) portal at
> work has a complicated two-factor login, and that is how I get around it.
> Here, putting the password in [SOPS](https://github.com/getsops/sops), or
> even just in a `.env`, is completely fine. Don't overdo the security.

That single remark simplified the entire design and set a standing rule for
everything that follows.

## Security proportional to the stakes

Security controls are not free. Every extra barrier adds moving parts,
failure modes, and friction during day-to-day use. The principle is
plain threat modelling: match the protection to the actual blast radius and login
constraints of the account, rather than copying corporate workarounds
where they do not belong.

- **Low-stakes home credentials** (such as a school portal with a plain
  username and password): a git-ignored `.env` file next to the tool is
  enough. Use SOPS only when the encrypted file genuinely needs to live in
  the repository.
- **Interactive virtual-display side doors** (`Xvfb` + `x11vnc` + `noVNC`):
  keep these for SSO with multi-factor authentication that cannot be
  completed by a script.
- **Hard line that never moves:** secrets are never committed to
  [Git](https://git-scm.com/) in plaintext, and high-value infrastructure
  credentials (private keys, CA certificates, wide-scope tokens) keep
  their stricter handling.

## What stays and what gets cut

Dropping manual login removes the entire GUI stack (`Xvfb`, `x11vnc`,
`noVNC`, `websockify`, VNC password files, the shared X11 socket volume,
and the SSH tunnel for logging in). What remains is the leanest parts of
the work tool:

- **Official MCP image:** Microsoft's
  [Playwright MCP](https://github.com/microsoft/playwright-mcp) image
  (`mcr.microsoft.com/playwright/mcp`), pinned to an exact version,
  preserving the lesson that layering `@playwright/mcp` on top of
  `playwright:*-noble` causes browser version mismatches.
- **Scripts baked into the image:** [Node.js](https://nodejs.org/) `.mjs`
  scripts copied in during `docker build`, with no host bind mounts.
- **On-demand execution on my home server:** the container starts only when
  needed, keeping browser state in a [Docker](https://www.docker.com/)
  named volume (`/profile`).
- **Dual mode over one profile:** Playwright MCP attached over
  `docker --context remote exec -i` for inspecting pages and answering
  one-off questions, alongside a repeatable `homework.mjs` script that
  prints structured JSON to `stdout`.

Comparing all three iterations shows how the design converged:

| Aspect | Iteration 1 (Python + stdin) | Iteration 2 (noVNC hand login) | Iteration 3 (`.env` + `login.mjs`) |
|---|---|---|---|
| Runtime | [Python](https://www.python.org/) Playwright | Node.js + Playwright MCP | Node.js + Playwright MCP |
| Password storage | [macOS Keychain](https://support.apple.com/guide/keychain-access/welcome/mac) or SOPS | Nowhere (manual entry) | Git-ignored `.env` (`--env-file`) |
| Virtual desktop stack | None | Xvfb + x11vnc + noVNC | None |
| Session renewal | Every run logs in | Manual over SSH + noVNC | Automatic via `login.mjs` |
| Interactive MCP | Rejected (password leak) | Enabled | Enabled |

## Passing credentials with `--env-file`

The credentials sit in a local `.env` file excluded by `.gitignore`:

```dotenv
PORTAL_URL=https://portal.example/login
PORTAL_USER=student-login
PORTAL_PASSWORD=secret-password
```

When the container runs, Docker reads that file via `--env-file`:

```bash
docker --context remote run --rm --env-file .env \
  -v school-profile:/profile \
  school-playwright:local node /app/scripts/homework.mjs
```

Using `--env-file` with a remote Docker context has two practical
properties worth noting:

- **The CLI resolves `.env` locally on my Mac.** The file never needs to be
  copied onto the home server, and the password does not appear in shell
  history or local `ps` arguments the way `-e PORTAL_PASSWORD=...` would.
- **Trade-off accepted knowingly:** while the container is running, those
  values exist in its environment and are visible to anyone who can run
  `docker inspect` on the home server. For a production cluster key that
  would be unacceptable; for a school portal account inside a short-lived
  container on a private home server, it is proportionate.

## Self-healing sessions: Lazy Re-Authentication

With credentials available to the container, session expiration stops
being an operational interruption. A small `login.mjs` script opens the
portal in [Chromium](https://www.chromium.org/Home/) via
[Playwright](https://playwright.dev/), fills in `PORTAL_USER` and
`PORTAL_PASSWORD`, ticks the "stay signed in" box, submits the form, and
closes cleanly so the session lands in `/profile`:

```javascript
import { chromium } from "playwright";

export async function login(profileDir) {
  const url = process.env.PORTAL_URL;
  const user = process.env.PORTAL_USER;
  const password = process.env.PORTAL_PASSWORD;
  if (!url || !user || !password) {
    throw new Error("PORTAL_URL, PORTAL_USER, and PORTAL_PASSWORD must be set");
  }

  const context = await chromium.launchPersistentContext(profileDir, {
    executablePath: await findFullChromium(),
    headless: true,
    args: ["--no-sandbox", "--disable-background-networking"],
  });

  try {
    const page = context.pages()[0] ?? (await context.newPage());
    await page.goto(url, { waitUntil: "networkidle" });
    // Placeholder selectors: the real ones come from inspecting the form through MCP.
    await page.fill('input[name="username"]', user);
    await page.fill('input[name="password"]', password);
    await page.check('input[type="checkbox"]'); // "stay signed in"
    await page.click('button[type="submit"]');
    await page.waitForLoadState("networkidle");
  } finally {
    await context.close();
  }
}
```

Downstream scripts like `homework.mjs` re-authenticate lazily:
try reading with the cached
profile first, re-run `login()` only if the portal redirects back to the
login screen, and retry once so a bad password fails fast instead of
looping forever.

```javascript
async function fetchHomework(profileDir) {
  let result = await readHomework(profileDir);

  if (result.sessionExpired) {
    // Re-authenticate once against /profile, then retry the read
    await login(profileDir);
    result = await readHomework(profileDir);
    if (result.sessionExpired) {
      throw new Error("Portal session still invalid after login");
    }
  }

  return result.entries;
}
```

One constraint carries over from the profile layout: writing a fresh
session requires read-write access to `/profile` while MCP is not holding
the profile lock. Regular reads without re-authentication can still run on
a disposable copy.

This also turns the session-lifetime question from a blocker into a simple
measurement. If "stay signed in" lasts weeks, `login.mjs` rarely runs; if
it expires after a few hours, `homework.mjs` renews the session on its own
without human intervention.

## Where the plan stands

With password storage settled, the rollout drops down to a straight path:

1. **Build the image** from `mcr.microsoft.com/playwright/mcp` with
   `login.mjs` and `homework.mjs` baked in.
2. **Run the first login** through `login.mjs` and observe how long the
   session actually lasts.
3. **Inspect the homework section** through Playwright MCP over
   `docker --context remote exec -i` to map its DOM structure.
4. **Verify `homework.mjs`** by comparing its JSON output against what
   appears in a regular browser.

Two questions remained open before writing code: whether to log in with
the student's account or a parent account, and whether to keep assignment
history in the repository so weekly workload and weak subjects stay
visible over time.

At that point the scraper design was finally simple enough to build — and
that was when I realised that dumping homework into a chat window was not
actually what I wanted.
