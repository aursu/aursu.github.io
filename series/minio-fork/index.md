---
layout: page
title: Maintaining a MinIO Fork
lead: >-
  A chronological engineering log of maintaining the aursu/minio fork —
  restoring the full web console, closing CVEs, hardening protocols, and
  operating MinIO on Kubernetes.
permalink: /series/minio-fork/
---

Each post covers one standalone problem, fix, or design decision across
[`aursu/minio`](https://github.com/aursu/minio),
[`aursu/console`](https://github.com/aursu/console),
[`aursu/mc`](https://github.com/aursu/mc),
[`aursu/operator`](https://github.com/aursu/operator),
[`aursu/msgp`](https://github.com/aursu/msgp), and
[`aursu/docs`](https://github.com/aursu/docs), ordered chronologically from Day 1.

{% assign series_posts = site.posts | where: "series", "minio-fork" | reverse %}
<ol class="series-list">
  {%- for post in series_posts %}
  <li>
    <span class="series-part">Part {{ forloop.index }}</span>
    <div>
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <span class="series-date"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %-d, %Y' }}</time></span>
      <p>{{ post.description | default: post.excerpt | strip_html | truncatewords: 40 }}</p>
    </div>
  </li>
  {%- endfor %}
</ol>
