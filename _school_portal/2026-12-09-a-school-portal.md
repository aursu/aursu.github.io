---
title: "A School Portal"
date: 2026-12-09 08:00:00 +0100
categories: [school-portal, planning]
description: "It started as a script to read homework from a school portal. One conversation later it was a web application on my home server."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Homework lives on a school portal. To see what was assigned, someone has to
log in, open each course and read the latest entry. I wanted to stop doing
that by hand, and the request I started with was small:

> Set up a workspace here. Use [Playwright](https://playwright.dev/) to
> check the homework when I ask, and tell me what was assigned. Then we
> can think about ways to help with the studies.

By the end of the same conversation the plan was a web application on my
home server.

## Why a real browser

The first step was a look at the portal's login page, without logging
in. The form has a user name and a password field, and the page is
a JavaScript application: the form is driven by a bundled `app.js`. A plain
HTTP client would have to reproduce whatever that script does before the
request is sent. A real browser does not care. That is the case for
Playwright: it drives an actual Chromium, so the portal sees an ordinary
visitor.

The first plan was a script in a [Docker](https://www.docker.com/)
container on the home server, printing the homework as JSON. Then came the
question every scraper has: where does the password live?

## The password detour

The first design was careful. The password would be read on my Mac and
handed to the container on standard input, never as an environment
variable, because those show up in `docker inspect`. Keychain or an
encrypted file in the repository as the store.

Then there was a tool I had already built at work: a containerised
[Playwright MCP](https://github.com/microsoft/playwright-mcp) server for a
Jira portal. That one has [noVNC](https://novnc.com/) inside. I log in once,
by hand, in a real browser shown in a browser tab; the session stays in a
Docker volume; every later run is headless and reuses it. Borrowing it was
tempting, because then the password is stored nowhere at all. But:

> That setup exists because the Jira portal has a complicated two-factor
> login, and that is how I get around it. Here, putting the password in
> SOPS, or even just in a `.env`, is absolutely fine. Don't overdo the
> security.

The protection should match what is at stake. A side door with a virtual
display is the right tool for single sign-on with a second factor; for a
school account with a user name and a password it is ceremony. The plan
became a git-ignored `.env` and a login script, and the useful parts of the
Jira tool stayed: Microsoft's official Playwright MCP image, and the idea
of one browser profile shared by interactive exploration through MCP and
the repeatable scripts.

## The turn: a web application

Reading homework into the chat was not the real need, and I said what I had
in mind:

> Could we run a small web application on the home server? It logs into
> the school portal and syncs the current lesson entries onto a page, like
> Notion, and structures them. I can attach photos of textbook pages, with
> a viewer.
>
> The main idea is that the AI pulls in all the information, builds a plan
> for doing the work, and can check how the plan is carried out. But it
> also needs something to look at: the AI puts the plan on a web page, I
> photograph the exercise books and the textbooks, and the AI works out
> what is done and what is not. And a journal of the studies, so we can
> always see where the student falls behind, what is left unfinished, what
> was forgotten.

Split into who does what:

<figure class="diagram">
{% include diagrams/school-portal-overview.svg %}
</figure>

The application stores and shows. It does not analyse anything. The
analysis is done by the AI, through the application's API, on request.
Automating that comes later, once it is clear what is worth automating.

My own word, "like Notion", was the wrong model. A wiki is pages of text.
What I described is linked data: a lesson entry produces a task, the task
gets photos as evidence, the photos get a verdict, and verdicts add up to a
journal. "Which weeks of maths have no photo at all" is a query over that
chain, and a wiki cannot answer it. So the core is six things:

| Thing | Holds |
|---|---|
| Course | subject, teacher |
| Entry | a lesson as the portal shows it: date, topic, homework, files |
| Task | what to do, due date, status, steps |
| Evidence | a photo of an exercise-book or textbook page, attached to a task |
| Review | the verdict on the photos: done, partly done, not done, what is missing |
| Journal note | per subject and week |

Self-hosted wikis lost for the same reason, and the hosted one for another:
the data is about a student, and it should stay at home.

## The second turn: the stack

The first technical proposal was deliberately small: Python,
[FastAPI](https://fastapi.tiangolo.com/), SQLite, server-rendered templates,
no frontend build at all. One little container. I turned it down:

> I want this to be a full, modern web application. I don't know — React
> with all the bells and whistles on the front. The backend: I want Java.

So the application is built on [React](https://react.dev/) and
[Java](https://dev.java/) with [Spring Boot](https://spring.io/projects/spring-boot),
step by step, with the reasoning for each choice written down in this
series.

## What was decided on the first day

- **Reach:** the home network only, for now.
- **Accounts:** accounts and roles from the start, sign-in with a Google
  account. I am the only user until the application shows real benefit;
  then the student gets an account too.
- **Portal access:** with the student's own portal account.
- **Approach:** small steps. Each piece is a diff I read before the next
  one starts.

The next posts go back over that day one step at a time, starting with the
first design for reading the homework.
