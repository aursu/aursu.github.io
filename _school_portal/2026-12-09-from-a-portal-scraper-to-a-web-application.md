---
title: "From a Portal Scraper to a Web Application"
date: 2026-12-09 12:00:00 +0100
categories: [school-portal, architecture]
description: "Why a linked relational model beat Notion and self-hosted wikis, how responsibilities split between sync, web app, and AI, and the first minimalist stack proposal."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Once the portal scraper design was down to a small container and a `.env`
file, the real requirement came into focus. Printing homework into a chat
window was not enough on its own:

> How about running a small web application on my home server? It logs into
> the school portal, syncs the current lesson entries onto a page — like
> [Notion](https://www.notion.so/) — structures them, and lets me attach
> photos of textbook pages with a viewer.
>
> The main idea is that the AI pulls in all the information, builds an
> execution plan, and checks how it is carried out. I also need a visual
> interface: the AI puts the plan on a web page, I photograph the exercise
> books and textbooks, and the AI analyses what is done and what is not.
> And a study journal, so it is always clear where the student falls
> behind, what is left unfinished, and what was forgotten.

That changed the project from a command-line script into a small home
system with three distinct parts.

## Separation of Concerns: three roles, one data hub

Instead of cramming browser automation, web pages, and AI logic into one
service, the architecture applies **Separation of Concerns** and divides
the work into three pieces:

| Component | Runs where | Responsibility | Why kept separate |
|---|---|---|---|
| Sync worker | [Playwright](https://playwright.dev/) container on my home server | Logs into the school portal on demand and pushes lesson entries into the app | Keeps [Chromium](https://www.chromium.org/Home/) and browser dependencies out of the web app image |
| Web application | Container on my home server | Stores structured records and photos; exposes web UI and REST API; runs zero AI analysis | Acts as a reliable, inspectable source of truth |
| Analyst (the AI) | Invoked on demand from my Mac | Reads new entries and photos over the API; writes back plans, review verdicts, and journal notes | Keeps automation manual until it is clear what is worth scheduling |

<figure class="diagram">
{% include diagrams/school-portal-overview.svg %}
</figure>

The web application itself is deliberately passive: it stores and displays
state, nothing more. Its core views map directly to daily use:

- **Today / This week** — upcoming tasks and due dates.
- **Subject** — all synced lessons and work for one course.
- **Task** — original homework text, step-by-step plan, attached photos
  with a viewer, and the AI's review verdict.
- **Journal** — weekly notes and per-subject progress.

Uploading exercise-book photos from a phone does not require a native
mobile app. A standard HTML file input hints mobile browsers to open the
rear camera directly:

```html
<input type="file" name="photo" accept="image/*" capture="environment">
```

Running the AI loop on demand through the application's API keeps the
first version predictable. Scheduled passes — such as an evening check —
can be layered on later once the manual loop proves which checks are
actually useful.

## Why a custom application beats a wiki

My own phrase, "like Notion", pointed to the wrong data model. A wiki is a
tree of rich-text documents. What this workflow actually operates on is
**linked relational data**: a synced lesson entry produces a task, the task
receives photos as evidence, the photos receive a review verdict, and those
verdicts roll up into a weekly journal.

Six entities cover the entire domain:

| Entity | Holds |
|---|---|
| `Course` | Subject name, teacher |
| `Entry` | Raw lesson synced from the portal: date, topic, homework text, attached files |
| `Task` | Actionable work item: what to do, due date, status, plan steps |
| `Evidence` | Photo of an exercise-book or textbook page linked to a `Task` |
| `Review` | The AI's verdict on the photos: done, partly done, or not done, plus what is missing |
| `Journal` | Weekly notes and summaries per subject |

The question *"where is the student falling behind and what was
forgotten?"* is not a text search — it is a relational query. In
[SQLite](https://www.sqlite.org/), finding every task from the last four
weeks that still has no photo evidence is a straightforward join:

```sql
SELECT c.subject, t.title, t.due_date, t.status
FROM tasks t
JOIN entries e ON e.id = t.entry_id
JOIN courses c ON c.id = e.course_id
LEFT JOIN evidence ev ON ev.task_id = t.id
WHERE t.due_date >= date('now', '-28 days')
  AND ev.id IS NULL
ORDER BY c.subject, t.due_date;
```

No wiki can answer that reliably over free-form notes. Other wiki options
lost for additional reasons:

- **Hosted Notion:** student data leaves the home network onto third-party
  servers, and syncing from a local scraper adds external API
  authorisation plumbing.
- **Self-hosted wikis — [Outline](https://www.getoutline.com/),
  [AFFiNE](https://affine.pro/), [Docmost](https://docmost.com/):** heavy
  multi-service stacks for one household; Outline needs an external sign-in
  provider such as
  [OpenID Connect](https://openid.net/developers/how-connect-works/) just
  to log in; and none of them natively model a typed
  `task → photo evidence → review verdict` chain.

## Delivery in vertical slices

Rather than building every backend layer before any page exists, the plan
follows **Vertical Slices**: each stage delivers a working slice that is
immediately usable on its own.

1. **Sync worker:** build and verify the Playwright portal extractor first,
   because every downstream stage needs real lesson entries.
2. **Minimal read-only app and API:** *Today / This week* and *Subject*
   pages showing synced entries, deployed on my home server via
   [Ansible](https://www.ansible.com/) (as an always-on service, it belongs
   in declarative host configuration).
3. **Photos:** mobile camera upload and an in-browser photo viewer.
4. **AI loop:** API endpoints for reading entries and photos and writing
   back plans, verdicts, and task statuses.
5. **Journal:** weekly subject summaries, forgotten-work views, and trends.

## The initial stack proposal and open decisions

With the architecture shaped, four decisions remained before writing code:

- **Network reach:** keep the application on the home network only (since
  photographing exercise books happens at home), or also expose remote
  access over [WireGuard](https://www.wireguard.com/). Home-network-only
  was the proposed starting point.
- **Users and roles:** whether the student will log in directly — for
  example, to check the daily plan — which determines whether separate
  accounts and roles are needed, or whether one shared login is enough at
  first.
- **Application stack:** the first technical proposal was deliberately
  minimal — [Python](https://www.python.org/) with
  [FastAPI](https://fastapi.tiangolo.com/) (a typed API framework with
  built-in OpenAPI generation), SQLite, and server-rendered HTML templates
  enhanced with [HTMX](https://htmx.org/) (HTML attributes such as
  `hx-post` and `hx-swap` that update page fragments without a JavaScript
  build step). That would fit into one small container, with photos stored
  on a dedicated disk volume on my home server rather than adding my
  [MinIO fork](https://github.com/aursu/minio) right away.
- **Portal account:** student account versus parent account remained open.
  The earlier question about storing assignment history in the repository
  disappeared: the application's journal *is* that history.

That small Python-and-HTMX proposal was clean and pragmatic — and it was
the one piece of the design I immediately turned down.
