---
title: "rclone vs. MinIO mc, and Choosing OneDrive for Business"
date: 2026-12-10 16:00:00 +0100
categories: [school-portal, backups, storage, security]
description: "Comparing rclone against MinIO's mc client, splitting responsibilities between the two, and choosing OneDrive for Business with a dedicated Entra ID app registration and least-privilege permissions."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Looking at [rclone](https://rclone.org/) in
[How rclone Works, and Personal vs. Business OneDrive](/school-portal/2026/12/10/how-rclone-works-and-personal-vs-business-onedrive.html),
the command set immediately looked familiar — it felt very close to
[MinIO](https://github.com/minio/minio)'s own
[`mc`](https://github.com/aursu/mc) client. At the same time, even though
a personal [OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/online-cloud-storage)
account was simpler on paper, I leaned toward my own
[Microsoft 365](https://www.microsoft.com/en-us/microsoft-365) Business
tenant instead.

## rclone vs. MinIO `mc`: cousins with different jobs

The resemblance is not a coincidence. Both tools are written in
[Go](https://go.dev/), both follow Unix-style CLI conventions for remote
storage, and both build around named connection profiles:

| Aspect | MinIO `mc` | `rclone` |
|---|---|---|
| Named connection | `alias` (`mc alias set local http://... key secret`) | `remote` in `rclone.conf` |
| Copy | `mc cp` | `rclone copy` |
| Mirror / sync | `mc mirror` | `rclone sync` |
| Compare | `mc diff` | `rclone check` |
| Supported backends | **S3 and local disk only** | **Dozens:** S3, OneDrive, Google Drive, SFTP, and more |
| MinIO administration | `mc admin` (users, policies, buckets, heal) | Not supported |

The backend row decides it. `mc` does not speak OneDrive. Trying to build
cloud backups around `mc` would require a two-step pipeline — `mc mirror`
from a MinIO bucket onto my home server's disk, followed by a second tool
to upload from disk to OneDrive — creating an unnecessary staging copy and
two tools to maintain. `rclone` talks to both S3 and OneDrive directly in
one streaming pass.

That leaves a clean **Single Responsibility** split between the two tools:

- **`mc`** (from my public [`aursu/mc`](https://github.com/aursu/mc) fork)
  handles **MinIO administration** — creating buckets, application users,
  and S3 access policies.
- **`rclone`** handles **cloud backup delivery** — streaming buckets and
  database dumps straight to OneDrive.

## Choosing OneDrive for Business

A personal Microsoft 365 subscription would have been faster to wire up,
but choosing my own Microsoft 365 Business tenant brings the setup in line
with how service integrations are actually configured in enterprise
environments:

- **Dedicated app registration in
  [Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)**
  (formerly Azure AD) instead of relying on `rclone`'s shared OAuth client.
- **Explicit tenant admin consent** — approving permissions centrally at
  the tenant level the way an IT team does.
- **Principle of Least Privilege** via
  [Microsoft Graph](https://learn.microsoft.com/en-us/graph/overview)
  permissions. Two models are available:

| Permission | Type | Scope of access | Auth model |
|---|---|---|---|
| `Files.ReadWrite` | Delegated | Acts as a signed-in user and can access that user's entire OneDrive | Interactive user OAuth flow + refresh token |
| `Sites.Selected` | Application | Runs unattended without a user and sees only one explicitly granted [SharePoint](https://www.microsoft.com/en-us/microsoft-365/sharepoint/collaboration) site | App-only credentials (secret or certificate) |

`Sites.Selected` is the stronger pattern for automated background jobs
because a leaked credential cannot read unrelated drives or sites across
the tenant. Which of the two works cleanly with `rclone` in practice will
be verified directly against the tenant when backups are configured rather
than assumed in advance.

The main trade-off of a business tenant is that if the Microsoft 365
Business subscription ever lapses, tenant data is removed after the grace
period. In practice that risk is small: the same tenant already carries my
primary email, so it is not a subscription that is going away, and the
primary database and MinIO volume remain on my home server.

## One site rule settled at the same time

In the same pass, I confirmed that posts in this section stay out of both
the RSS feed and `sitemap.xml` — kept reachable only through the card on
`/` via the `_school_portal/` collection and `sitemap: false` described in
[A Section with One Door](/school-portal/2026/12/10/a-section-with-one-door.html).

With the stack, database, storage, backups, site structure, and
development loop all settled on paper, the design phase was finally
complete.
