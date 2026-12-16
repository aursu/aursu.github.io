---
title: "A Section with One Door"
date: 2026-12-10 10:00:00 +0100
categories: [school-portal, jekyll, site]
description: "How the School Portal section on aursu.github.io stays reachable only through its card on the home page using data-driven configuration (standalone: true) and a dedicated Jekyll collection."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Keeping design decisions inside a long chat history is impractical. Once a
project grows beyond a handful of messages, looking anything up means
scrolling through raw transcripts. Putting the notes on
[aursu.github.io](https://aursu.github.io/) solves that, even while the
application repository itself stays private.

## Different rules for a personal notebook section

The rest of this site — such as the MinIO Fork engineering log — is written
for outside readers: short 400–700 word stories with detailed evidence
pushed behind links. This section serves a different purpose, so it follows
its own editorial rules on top of the site defaults:

| Rule | Public engineering log | School Portal section |
|---|---|---|
| Length | 400–700 words | As long as the topic needs |
| Technology explanations | Behind external links | Inline in the post, with examples |
| Design patterns | Mentioned in passing | Named, shown on code, and justified |
| Privacy boundary | Public repos and facts only | No region, portal, school, module names, or personal details — only "a school portal" and "the student" |

## The "one door" requirement

I did not want this section mixed into the global navigation or feeds of
the rest of the site. The rule was simple:

- **One entry point:** the **School Portal** card on `/` is the only door
  into the section.
- **No global drawer link:** outside `/school-portal/`, the collapsible
  left drawer does not list it.
- **Section-scoped navigation inside:** once you follow the card into
  `/school-portal/` or any of its posts, the left drawer switches modes and
  shows only `← Notebook` plus this section's links.
- **No accidental leaks elsewhere:** posts stay out of the home page's
  recent-posts feed, the `/blog/` archive and its filter chips, the RSS
  feed, and `sitemap.xml`.

## Pattern 1: Data-Driven Configuration (`standalone: true`)

Both the home-page project cards and the left navigation drawer are
rendered by [Jekyll](https://jekyllrb.com/) from a single
[YAML](https://yaml.org/) data file, `_data/projects.yml`. Instead of
hardcoding project names inside templates (`if proj.id == "school-portal"`),
the section uses **Data-Driven Configuration**: a boolean flag
`standalone: true` declares the behaviour in data, and the templates react
to the flag with zero JavaScript changes.

In `_data/projects.yml`:

```yaml
- id: school-portal
  title: School Portal
  url: /school-portal/
  series: school-portal
  icon: school
  standalone: true
  description: >-
    A web application on my home server for school work: lessons synced from
    a school portal, plans, photos of exercise books, and a journal.
  links:
    - title: Development log
      url: /school-portal/#log
      icon: article
```

The home page (`index.html`) needs no changes at all — it already renders
a card for every entry in `_data/projects.yml` (adding only the `school`
icon from [Material Symbols](https://fonts.google.com/icons) to
`_includes/icon.html`).

The drawer template (`_includes/subprojects-drawer.html`) inspects
`proj.standalone` in [Liquid](https://shopify.github.io/liquid/) and runs
in two modes. With the markup trimmed to comments, its logic is:

{% raw %}
```liquid
{%- assign current_standalone = nil %}
{%- for proj in site.data.projects %}
  {%- if proj.standalone %}
    {%- if page.url contains proj.url or page.series == proj.series %}
      {% assign current_standalone = proj %}
    {% endif %}
  {%- endif %}
{%- endfor %}

{%- if current_standalone %}
  <!-- Inside a standalone section: show "<- Notebook" + only this section -->
  {%- include drawer-project.html proj=current_standalone %}
{%- else %}
  <!-- Everywhere else: list all non-standalone subprojects -->
  {%- for proj in site.data.projects %}
    {%- unless proj.standalone %}
      {%- include drawer-project.html proj=proj %}
    {%- endunless %}
  {%- endfor %}
{%- endif %}
```
{% endraw %}

Hardcoding `if proj.id == "school-portal"` works until the second
standalone section appears, after which special cases accumulate across
every include. With `standalone: true`, another isolated section takes one
YAML block and zero template edits.

## Pattern 2: Structural Isolation via a Jekyll Collection

Putting these posts into the standard `_posts/` directory would mean
chasing down every place Jekyll exposes `site.posts` automatically:

| Surface | Default with `_posts/` | With `_school_portal/` collection |
|---|---|---|
| Home page recent posts | Lists every post | Never sees the collection |
| `/blog/` archive & filter chips | Lists every post and series | Never sees the collection |
| RSS (`feed.xml` via [`jekyll-feed`](https://github.com/jekyll/jekyll-feed)) | Includes all of `site.posts` | Never sees the collection (`jekyll-feed` reads only `site.posts`) |
| `sitemap.xml` (via [`jekyll-sitemap`](https://github.com/jekyll/jekyll-sitemap)) | Includes every output collection | Excluded via `sitemap: false` in `_config.yml` defaults |

Rather than scattering `where_exp` exclusion filters across templates and
fighting `jekyll-feed`, moving the posts into a dedicated Jekyll collection
(`_school_portal/`, implemented in
[`aursu/aursu.github.io#19`](https://github.com/aursu/aursu.github.io/pull/19))
solves three of the four surfaces structurally in `_config.yml`:

```yaml
collections:
  school_portal:
    output: true
    permalink: /school-portal/:year/:month/:day/:title:output_ext

defaults:
  - scope:
      path: ""
      type: school_portal
    values:
      layout: post
      series: school-portal
      sitemap: false
```

Because `site.posts` never contains `_school_portal/` documents, the home
feed, `/blog/`, and `feed.xml` stay untouched automatically. The one plugin
that crawls custom output collections — `jekyll-sitemap` — respects
`sitemap: false`, which `defaults:` applies to every post in the collection
automatically (the `/school-portal/` hub sets it in its own front matter).

The result is a section that stays open by direct URL and reachable through
its card on `/`, while staying invisible to the site's global feeds,
drawer, RSS, and search-engine sitemap.
