---
layout: post
title: "The PNG Button Behind a Third of the Console's npm Advisories"
date: 2026-11-20 10:00:00 +0100
series: minio-fork
categories: minio javascript
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The restored MinIO console came with 99 npm advisories in its production
  dependencies. More than a third of them came from one package behind one
  menu item, and the PDF library it brought along had never been used.
---

The restored [MinIO](https://github.com/minio/minio) console came back with the dependencies of February 2025. Its CI has a job that fails on any known vulnerability in the production dependencies, and on that tree [`yarn npm audit`](https://yarnpkg.com/cli/npm/audit) reported 99 advisories, 4 of them critical.

The goal was zero, without removing a feature of the full console. That rules out the shortcut upstream took: deleting the screens that use the vulnerable code.

## One menu item, 36 advisories

The largest group did not come from anything central. The dashboard's chart widgets have a small menu, "Download as CSV" and "Download as PNG". The PNG option called `exportComponentAsPNG` from `react-component-export-image`, a package last released in 2021.

That package draws the widget with [html2canvas](https://html2canvas.hertzen.com) and saves the picture. It can also export PDF, and for that it depends on [jsPDF](https://github.com/parallax/jsPDF), which in turn brings DOMPurify, canvg and fflate. The console never offered PDF. Those four packages alone accounted for 36 of the 99 advisories.

Worse, pinning a newer jsPDF did not help. Upstream had tried exactly that, with a `resolutions` entry for jsPDF 3. It changed the lockfile, but the package ships a prebuilt bundle with its own copy of jsPDF 1.5.3 inside, and that copy is what ended up in the browser. Rebuilt with and without the resolution, the console's jsPDF chunk was byte-identical.

So the fix was to remove the package, not to patch around it. The PNG was always drawn by html2canvas, so the console now calls it directly, with the same options the package used: about 25 lines of its own code ([#13](https://github.com/aursu/console/pull/13)). Nothing the user sees changed, and the JavaScript the browser downloads got 262 KB smaller.

## The rest of the way to zero

| After | Advisories | Critical | High |
|---|---|---|---|
| the restored tree | 99 | 4 | 39 |
| removing the PNG package | 63 | 2 | 30 |
| updating direct dependencies | 50 | 1 | 27 |
| updating transitive ones | 4 | 0 | 0 |
| moving to [Node.js](https://nodejs.org) 26 | 2 | 0 | 0 |
| [react-router](https://reactrouter.com) 7 | 0 | 0 | 0 |

Two steps are worth a sentence each. The last critical one was `tar`, pulled in by a native PDF renderer that only runs in Node, never in the browser, through two build tools that pinned an old version ([#16](https://github.com/aursu/console/pull/16)). And the last two advisories were in react-router 6, fixed only in version 7. It sounded like a migration; a trial on a copy showed it was 62 changed import lines ([#21](https://github.com/aursu/console/pull/21)). Its first CI run still found one regression: a relative redirect to the login page that version 7 resolves differently, which looped `/buckets/login/login/…` until it was made absolute.

Why each version was chosen, and the alternatives, are in the console's notes, starting with [the one on the PNG export](https://github.com/aursu/console/blob/master/fork/notes/06-png-export-html2canvas.md).

The move to Node 26 also left Node 18 behind, and the same had to happen on the [Go](https://go.dev) side: the server was still built with Go 1.24, and the console with Go 1.23.
