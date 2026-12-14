---
title: "Reading Homework from a School Portal"
date: 2026-12-09 09:00:00 +0100
categories: [school-portal, automation]
description: "The first design for reading homework from a school portal: Playwright in an ephemeral Docker container, credentials over stdin, and the open decisions before the first run."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Homework lives on a school portal. The first design for automating it was
small: extract the current assignments on request, let the AI summarize
deadlines, subjects, and anything new since the previous check, and build
study-support workflows on top of that data later.

## Why a real browser instead of an HTTP client

The login page takes a school-issued username and password and has no
CAPTCHA. On the surface that looks like a job for a plain HTTP client such
as [`curl`](https://curl.se/) or a [Python](https://www.python.org/)
[`requests`](https://requests.readthedocs.io/) script.

Inspecting the login page rules that out. The form is a JavaScript
application: a bundled script drives it and prepares the request before
anything is sent. An HTTP client does not execute JavaScript, so it would
have to reproduce whatever that script does, and keep up whenever the
portal's frontend changes.

[Playwright](https://playwright.dev/) drives a real
[Chromium](https://www.chromium.org/Home/) browser. It loads the page,
executes the login JavaScript as the portal expects, and submits the form
without needing to reverse-engineer the script. Which portal modules
are enabled at a given school only becomes visible after the first login,
so the browser approach also leaves room to inspect the rendered pages
before writing a parser.

## Ephemeral worker over stdin and stdout

The first design runs Python Playwright inside
[Microsoft's official Playwright container image](https://playwright.dev/python/docs/docker),
pinned to an exact version so browser binaries and Python bindings stay in
lockstep. Rather than running Chromium on my Mac, the container runs on my
home server via a remote [Docker](https://www.docker.com/) context:

```bash
docker --context remote run -i --rm \
  mcr.microsoft.com/playwright/python:<pinned-version>
```

Each flag plays a specific role:

- **`--context remote`** points the local `docker` CLI on my Mac at the
  Docker daemon on the home server instead of a local daemon.
- **`-i` (interactive)** keeps `stdin` open so data can be piped from the
  Mac straight into the container process.
- **`--rm`** deletes the container automatically as soon as the process
  exits.

This is the **Pipes and Filters** pattern, run in a throwaway container.
The container behaves like a pure filter: inputs enter
on `stdin`, structured JSON leaves on `stdout`, no bind mounts (`-v`) are
needed, and nothing remains on the server's filesystem once the run ends.

## Credential boundary: why Playwright MCP was rejected

An alternative was [Playwright MCP](https://github.com/microsoft/playwright-mcp),
a Model Context Protocol server that lets the AI drive a browser directly
through tool calls. The first design rejected it for how it handles the
password: with Playwright MCP, the browser runs on my Mac and the password
passes through the AI's context during login.

To prevent that, the design keeps the password on my side. A small
[Bash](https://www.gnu.org/software/bash/) wrapper on my Mac reads the
password locally and streams both the credentials and the scraper script
into the container over `stdin`:

```bash
#!/usr/bin/env bash
set -euo pipefail

password="$(security find-generic-password -s school-portal -a "$PORTAL_USER" -w)"

{
  printf '%s\n' "$PORTAL_USER"
  printf '%s\n' "$password"
  cat ./scraper.py
} | docker --context remote run -i --rm \
      mcr.microsoft.com/playwright/python:<pinned-version> \
      python3 -c '
import sys
user = sys.stdin.readline().rstrip("\n")
password = sys.stdin.readline().rstrip("\n")
exec(compile(sys.stdin.read(), "scraper.py", "exec"),
     {"__name__": "__main__", "PORTAL_USER": user, "PORTAL_PASS": password})
'
```

Passing the secret over `stdin` closes the common leak paths:

- **Command-line arguments** are visible in process listings (`ps`) and
  shell history.
- **Environment variables** (`-e PASSWORD=...`) remain readable through
  `docker inspect` while the container exists and are easy to dump into
  error logs.
- **Mounted files** leave credential copies on disk or require managing
  permissions across hosts.
- **MCP tool calls** place the password directly inside the AI's context.

With the wrapper in place, the AI only invokes the wrapper and reads the
JSON printed to `stdout`. The password stays inside the Mac-to-container
pipe and never enters arguments, environment variables, container logs,
server storage, or the AI's context.

| Approach | Runs the login script | Password in AI context | Host state |
|---|---|---|---|
| Plain HTTP client | No (must reimplement) | No | None |
| Playwright MCP | Yes | Yes | Runs locally on Mac |
| Ephemeral Docker container | Yes | No (`stdin` only) | None (`--rm`, no mounts) |

## Isolating portal HTML with an Adapter

Portal HTML changes over time and varies by school configuration. Coupling
reporting or study tracking directly to DOM selectors would spread fragile
parsing logic everywhere.

The **Adapter** pattern (used here as an anti-corruption layer) puts a
fixed JSON contract between the scraper and everything downstream. Each
lesson entry maps to seven fields:

```json
[
  {
    "subject": "Mathematics",
    "teacher": "...",
    "date": "2026-12-09",
    "topic": "...",
    "assignment": "...",
    "completed": false,
    "files": ["worksheet.pdf"]
  }
]
```

On request, the AI runs the wrapper, reads this JSON from `stdout`, and
writes a summary in a fixed order: upcoming deadlines first, then
assignments grouped by subject, and finally what changed since the previous
run.

To build the parser in the first place, full portal pages have to be saved
and inspected once. Those page captures stay inside a temporary session
directory only and are never committed to the repository.

## Staged rollout

Because the enabled portal modules were unknown before the first login, the
work was broken into small diffs, each checked before starting the next:

1. **Project skeleton and secret store.** Set up the repository layout and
   wire up credential storage.
2. **Login probe.** Confirm that authentication succeeds and list which
   modules are enabled, without reading any lesson content.
3. **One-time section dump.** Export the homework section once — keeping
   full portal pages only in a temporary session directory — to inspect the
   page structure and write the parser.
4. **JSON extractor and browser check.** Build the parser and verify its
   JSON output directly against what appears in a normal browser.
5. **On-demand reporting.** Run the wrapper on request and format the
   summary.
6. **Study-support plan.** Design how to assist with the studies once the
   homework feed is reliable.

## Open decisions before the first run

Three questions needed answers before writing the login probe.

### Which account to use

Logging in with the student's portal account versus a parent account may
expose different modules and different views of the homework list.

### Where to store the password: macOS Keychain vs SOPS

- **[macOS Keychain](https://support.apple.com/guide/keychain-access/welcome/mac)**
  is macOS's built-in encrypted credential store, queried from shell
  scripts with `security find-generic-password`. Everything stays local to
  one Mac; not even an encrypted copy of the password enters git.
- **[SOPS](https://github.com/getsops/sops)** (Secrets OPerationS) encrypts
  values inside YAML, JSON, or `.env` files using keys such as
  [age](https://age-encryption.org/) or [OpenPGP](https://www.openpgp.org/),
  while keeping key names in plain text so diffs stay readable. That makes
  it safe to commit the encrypted file to a repository and decrypt it on
  another machine.

| Option | Where the secret lives | Stored in git | Multi-machine use |
|---|---|---|---|
| macOS Keychain | Local Mac only | No | Single Mac |
| SOPS | Encrypted file in repo | Yes (ciphertext) | Yes, with decryption key |

Keychain is the simpler default while checks run from one Mac; SOPS only
pays for itself if checks also need to run from a laptop.

### Whether to keep assignment history in the repository

A stateless check is enough to answer "what is due next". Helping with the
studies later requires history: without saved snapshots over time, neither
weekly workload nor subjects where the student falls behind are visible.

Answering those questions — starting with how much ceremony a school portal
password really deserves — soon turned this one-shot script into a very
different design.
