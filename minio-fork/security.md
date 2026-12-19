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
| [{{ v.cve }}]({% if v.url %}{{ v.url }}{% else %}https://github.com/advisories/{{ v.ghsa }}{% endif %}) | {{ v.severity }} | {{ v.what | strip_newlines }} | {% if v.upstream %}upstream, before the fork{% else %}{% for pr in v.prs %}[#{{ pr }}](https://github.com/aursu/minio/pull/{{ pr }}){% unless forloop.last %}, {% endunless %}{% endfor %};{% if v.forks %} public fixes from {% for f in v.forks %}[{{ f }}](https://github.com/{{ f }}){% unless forloop.last %} and {% endunless %}{% endfor %}{% if v.own %}, with own code{% endif %}{% else %} own code{% endif %}{% endif %} | {% if v.upstream %}`{{ v.release | remove: "RELEASE." }}`, the last community release{% else %}[`{{ v.release | remove: "RELEASE." }}`](https://github.com/aursu/minio/releases/tag/{{ v.release }}){% endif %} |
{% endfor %}

All rows but the last affect every community release up to the last one,
`RELEASE.2025-10-15T17-29-55Z`, and none is fixed in a community release. The
last row is already fixed in that release. None of the fork's fixes uses
AIStor code.

Where a fix came from another community fork, the change carries that fork's
commits with their authors; where it is the fork's own code, the reasons are in
the development note linked from the pull request. More hardening changes
have no advisory of their own:

- storage calls between nodes are confined to the drive (follows
  CVE-2026-42600, [#67](https://github.com/aursu/minio/pull/67));
- login limits, for LDAP and for the SFTP and FTP logins of built-in
  accounts ([#124](https://github.com/aursu/minio/pull/124)), are counted
  across all servers of a cluster
  ([#137](https://github.com/aursu/minio/pull/137));
- the other request parts a Signature V4 does not cover are refused too, in
  the class of CVE-2026-97731
  ([#248](https://github.com/aursu/minio/pull/248), `RELEASE.2026-12-18T14-49-06Z.aursu.18`);
- four issues that the community fork
  [relvo-labs/granary](https://github.com/relvo-labs/granary) labels
  CVE-2026-55800, CVE-2026-55801, CVE-2026-55802 and CVE-2026-55815; no CVE
  record is published for them, so they have no row. A replica status set
  without the replication right
  ([#196](https://github.com/aursu/minio/pull/196)), OpenID keys kept per
  provider with the issuer checked
  ([#197](https://github.com/aursu/minio/pull/197)) and site-replication
  netperf without authentication
  ([#193](https://github.com/aursu/minio/pull/193)) are fixed since
  `RELEASE.2026-12-11T23-52-10Z.aursu.14`; POST fan-out entries authorized as
  the uploads they are ([#246](https://github.com/aursu/minio/pull/246)) since
  `RELEASE.2026-12-18T14-49-06Z.aursu.18`.

**Checking a running server:** `mc admin info <alias>` shows each server's
version as a release time. A server at or after the time in the last column has
the fix.

Before every fork release, new advisories against MinIO are looked up in
[OSV](https://osv.dev/list?ecosystem=Go&q=github.com%2Fminio%2Fminio), in NVD,
in GitHub's advisory database (reviewed and unreviewed), in the advisories of
the community forks' repositories and in VulDB. One that applies gets a row
here with the release that fixes it.
