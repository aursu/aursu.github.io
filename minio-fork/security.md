---
layout: page
title: Security fixes
permalink: /minio-fork/security/
wide: true
description: >-
  Which MinIO server vulnerabilities published after the last community
  release are fixed in the aursu/minio fork, by which change, and since which
  release.
lead: >-
  MinIO's community server stopped receiving security fixes in October 2025.
  This page lists the advisories against its own code published since then,
  and where each is fixed in this fork.
---

| CVE | Severity | What | Fix | Fixed since |
|---|---|---|---|---|
{% for v in site.data.minio_cves -%}
| [{{ v.cve }}](https://github.com/advisories/{{ v.ghsa }}) | {{ v.severity }} | {{ v.what | strip_newlines }} | {% if v.upstream %}upstream, before the fork{% else %}{% for pr in v.prs %}[#{{ pr }}](https://github.com/aursu/minio/pull/{{ pr }}){% unless forloop.last %}, {% endunless %}{% endfor %};{% if v.forks %} public fixes from {% for f in v.forks %}[{{ f }}](https://github.com/{{ f }}){% unless forloop.last %} and {% endunless %}{% endfor %}{% if v.own %}, with own code{% endif %}{% else %} own code{% endif %}{% endif %} | {% if v.upstream %}`{{ v.release | remove: "RELEASE." }}`, the last community release{% else %}[`{{ v.release | remove: "RELEASE." }}`](https://github.com/aursu/minio/releases/tag/{{ v.release }}){% endif %} |
{% endfor %}

The first seven affect every community release up to the last one,
`RELEASE.2025-10-15T17-29-55Z`, and are fixed upstream only in the
closed-source AIStor. The last row is already fixed in that release. None of
the fork's fixes uses AIStor code.

Where a fix came from another community fork, the change carries that fork's
commits with their authors; where it is the fork's own code, the reasons are in
the development note linked from the pull request. Two more hardening changes
have no advisory of their own: storage calls between nodes are confined to the
drive (follows CVE-2026-42600, [#67](https://github.com/aursu/minio/pull/67))
and login limits, for LDAP and for the SFTP and FTP logins of built-in
accounts ([#124](https://github.com/aursu/minio/pull/124)), are counted across
all servers of a cluster ([#137](https://github.com/aursu/minio/pull/137)).

**Checking a running server:** `mc admin info <alias>` shows each server's
version as a release time. A server at or after the time in the last column has
the fix.

New advisories against `github.com/minio/minio` are looked up in
[OSV](https://osv.dev/list?ecosystem=Go&q=github.com%2Fminio%2Fminio) before
every fork release; one that applies gets a row here in the change that fixes
it.
