---
title: "How rclone Works, and Personal vs. Business OneDrive"
date: 2026-12-10 14:00:00 +0100
categories: [school-portal, backups, storage]
description: "How rclone's remote abstraction streams MinIO buckets directly to cloud storage, how OAuth refresh tokens stay alive on a headless server, and comparing personal vs. business OneDrive."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

After drafting the nightly backup flow in
[Backing Up PostgreSQL and MinIO with rclone](/school-portal/2026/12/09/backing-up-postgresql-and-minio-with-rclone.html),
two practical questions came up right away: what
[rclone](https://rclone.org/) actually does under the hood, and whether to
point it at a personal [OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/online-cloud-storage)
account or a [Microsoft 365](https://www.microsoft.com/en-us/microsoft-365)
Business tenant.

## What rclone is and how remotes work

Rclone is an open-source command-line tool written in [Go](https://go.dev/),
often described as "[`rsync`](https://rsync.samba.org/) for cloud storage".
It implements the APIs of dozens of storage backends —
[Google Drive](https://workspace.google.com/products/drive/), OneDrive,
Dropbox, S3 (including [MinIO](https://github.com/minio/minio)), SFTP, and
local disks — behind one consistent command set.

The core abstraction is the **Adapter** pattern expressed as a named
**remote** inside `rclone.conf`:

```ini
[minio]
type = s3
provider = Minio
endpoint = http://minio:9000
access_key_id = ...
secret_access_key = ...

[onedrive]
type = onedrive
token = {"access_token":"...","refresh_token":"..."}
drive_type = personal
```

Once both remotes are defined, every operation uses the same
`source → destination` grammar:

```bash
# Local database dump -> cloud
rclone copy ./db/2026-12-10.dump onedrive:school-backups/db/

# MinIO bucket -> cloud directly, archiving deleted or overwritten objects
rclone sync minio:photos onedrive:school-backups/photos \
  --backup-dir onedrive:school-backups/photos-old/2026-12-10

# Verify that source and destination match
rclone check minio:photos onedrive:school-backups/photos

# List what is stored in the cloud
rclone ls onedrive:school-backups
```

Photos never have to be downloaded from MinIO onto the home server's disk
before uploading: rclone reads objects from the S3 API and streams them
straight into the OneDrive API. `rclone check` compares the two sides: by
size, and by checksum where both use the same hash. MinIO (MD5) and
OneDrive (QuickXorHash) do not, so for photos it compares sizes only;
`rclone check --download` reads both copies and compares the content
itself, which is slower but fits a periodic restore check.

## Authorising a headless server

Running `rclone config` opens a browser, completes the Microsoft OAuth
sign-in once, and writes a **refresh token** into `rclone.conf`. On every
later run, rclone exchanges that refresh token for a short-lived access
token automatically. Because Microsoft keeps refresh tokens alive while
they remain in active use, nightly backup runs renew the session on their
own.

On a headless home server with no browser, the initial browser
authorisation runs on my Mac, and the generated `rclone.conf` is copied to
the server.

## Personal OneDrive vs. OneDrive for Business

Both a personal Microsoft 365 subscription and a Microsoft 365 Business
tenant include OneDrive storage, but they behave differently for
unattended backups:

| Criterion | Personal OneDrive (Microsoft 365 Personal / Family) | OneDrive for Business (Microsoft 365 Business) |
|---|---|---|
| Setup in `rclone` | Built-in `rclone` OAuth client; one browser sign-in | Tenant may require admin consent for `rclone`'s client or a dedicated app registration in [Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id) |
| If the subscription lapses | Drops to the 5 GB free tier: over the limit the account turns read-only, and files may be deleted if it stays over for about six months | After the grace period, tenant data is deleted |
| Data boundary | Personal data under a personal subscription | Personal data inside a business tenant (and off-limits altogether if the tenant belongs to an employer) |
| Extra features | Recycle bin + `--backup-dir` | Retention policies and extended file restore |

On paper, the first two rows made the personal account the straightforward
recommendation: zero tenant administration to wire up, and graceful
degradation if a subscription ever expires. Enterprise retention policies
looked unnecessary when `--backup-dir` and OneDrive's recycle bin already
guard against accidental deletion — assuming any business tenant under
consideration is my own rather than an employer's.

My next decision went the other way, and the same look at `rclone` raised
the question of where it ends and MinIO's own
[`mc`](https://github.com/aursu/mc) begins.
