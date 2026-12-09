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
| [{{ v.cve }}](https://github.com/advisories/{{ v.ghsa }}) | {{ v.severity }} | {{ v.what | strip_newlines }} | {% if v.origin == "upstream" %}upstream, before the fork{% else %}{% for pr in v.prs %}[#{{ pr }}](https://github.com/aursu/minio/pull/{{ pr }}){% unless forloop.last %}, {% endunless %}{% endfor %}{% if v.origin == "granary" %}; a public fix from [relvo-labs/granary](https://github.com/relvo-labs/granary){% else %}; own code{% endif %}{% endif %} | {% if v.origin == "upstream" %}`{{ v.release | remove: "RELEASE." }}`, the last community release{% else %}[`{{ v.release | remove: "RELEASE." }}`](https://github.com/aursu/minio/releases/tag/{{ v.release }}){% endif %} |
{% endfor %}

All of these affect every community release up to the last one,
`RELEASE.2025-10-15T17-29-55Z` (except the last row, which it already fixes),
and are fixed upstream only in the closed-source AIStor. None of the fork's
fixes uses AIStor code.

Where a fix came from another community fork, the change carries that fork's
commits with their authors; where it is the fork's own code, the reasons are in
the development note linked from the pull request. Two more hardening changes
have no advisory of their own: storage calls between nodes are confined to the
drive (follows CVE-2026-42600, [#67](https://github.com/aursu/minio/pull/67))
and LDAP login limits are counted across all servers of a cluster.

**Checking a running server:** `mc admin info <alias>` shows each server's
version as a release time. A server at or after the time in the last column has
the fix.

New advisories against `github.com/minio/minio` are looked up in
[OSV](https://osv.dev/list?ecosystem=Go&q=github.com%2Fminio%2Fminio) before
every fork release; one that applies gets a row here in the change that fixes
it.
