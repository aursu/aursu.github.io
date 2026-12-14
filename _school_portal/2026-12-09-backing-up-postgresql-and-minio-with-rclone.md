---
title: "Backing Up PostgreSQL and MinIO with rclone"
date: 2026-12-09 18:00:00 +0100
categories: [school-portal, backups, storage]
description: "Designing nightly off-box backups for PostgreSQL and single-drive MinIO using rclone, pg_dump -Fc, --backup-dir, systemd timers, and comparing OneDrive against Google Drive."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

Running [MinIO](https://github.com/minio/minio) in single-node single-drive
mode — as settled in
[MinIO on One Server and a Split Development Loop](/school-portal/2026/12/09/minio-on-one-server-and-a-split-development-loop.html)
— leaves one clear gap: on a single volume, durability is only as good as
that volume. Rather than trying to fake disk redundancy on one host, the
plan is to get durability from nightly off-box backups of both
[PostgreSQL](https://www.postgresql.org/) and the MinIO photo buckets to
cloud storage.

## One tool for every backend: rclone

Everything runs through a single tool: [rclone](https://rclone.org/).
rclone is an adapter: it speaks S3 (MinIO),
[OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/online-cloud-storage),
[Google Drive](https://workspace.google.com/products/drive/), and dozens
of other backends through the same named `remote` abstraction.

Because rclone talks directly to both S3 and the target cloud drive,
photos copy straight from a MinIO bucket to cloud storage without writing
an intermediate staging archive to the home server's disk.

## Database backups: logical dumps with `pg_dump -Fc`

Every night, [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html)
takes a **logical dump** in PostgreSQL's custom compressed format (`-Fc`)
and uploads it to the cloud, retaining the last *N* days:

```bash
set -euo pipefail
umask 077

backup_file="$(mktemp /tmp/school-db-XXXXXX.dump)"
trap 'rm -f "$backup_file"' EXIT

pg_dump -Fc -h 127.0.0.1 -U app school > "$backup_file"
rclone copyto "$backup_file" "cloud:school-backups/db/school-db-$(date +%F).dump"
rclone delete --min-age 30d cloud:school-backups/db/
```

The distinction between a **logical dump** and a **physical backup**
matters here:

- A **physical backup** copies raw PostgreSQL data directory files. It is
  fast for multi-terabyte databases, but tied to the exact PostgreSQL
  major version and CPU architecture, and unsafe if copied naively while
  the engine is writing.
- A **logical dump** (`pg_dump -Fc`) captures a transactionally consistent
  snapshot of the schema and data in a portable archive that
  [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html)
  can restore cleanly on another machine or onto a newer PostgreSQL major
  version.

For a database measured in megabytes, a logical dump is both fast and
portable.

## Photo backups: `rclone sync` with `--backup-dir`

Bucket mirroring uses `rclone sync`, but plain `sync` carries a well-known
trap: it mirrors deletions too. If a photo is deleted by mistake in the
application, the next nightly `sync` erases the backup copy in the cloud
as well.

Adding `--backup-dir` changes that: whenever `rclone sync` is about to delete
or overwrite a file at the destination, it moves the previous version into
a dated archive folder instead of discarding it:

```bash
rclone sync minio:photos cloud:school-backups/photos \
  --backup-dir "cloud:school-backups/photos-old/$(date +%F)"
```

Current photos stay cleanly mirrored under `photos/`, while accidental
deletions or overwrites remain recoverable under `photos-old/<date>/`.

## Scheduling and restore drills

- **Declarative scheduling:** nightly runs are driven by a
  [systemd](https://systemd.io/) timer on my home server, deployed by the
  same [Ansible](https://www.ansible.com/) playbook that runs the
  application:

  ```ini
  [Unit]
  Description=Nightly backup of school database and photos

  [Timer]
  OnCalendar=03:15
  Persistent=true

  [Install]
  WantedBy=timers.target
  ```

  Setting `Persistent=true` ensures that if the home server was powered
  down at `03:15`, systemd runs the missed backup automatically after the
  next boot.
- **Staged rollout:** database backups start as soon as the application is
  deployed to the home server with real data; photo bucket sync joins
  when MinIO uploads are added.
- **Restore drills:** a backup that has never been restored is only a
  hope. Each backup layer gets a live restore check — loading a
  `pg_dump -Fc` archive into a fresh empty PostgreSQL database with
  `pg_restore`, and fetching a photo back from the cloud remote to verify
  it opens cleanly.

## Cloud target: OneDrive vs. Google Drive

Choosing where the backups land comes down to operational friction and
available storage (exercise-book photos over a school year should come to a
few gigabytes).

| Criterion | OneDrive | Google Drive |
|---|---|---|
| Setup in `rclone` | Built-in client works out of the box; one browser authorisation | Requires creating your own [Google Cloud](https://cloud.google.com/) OAuth client (shared client is rate-limited) |
| Token renewal | Refreshes automatically while nightly backups use it | **7-day trap:** while a Google Cloud app stays in *Testing* status, refresh tokens expire after 7 days and backups break silently |
| Synergy with the app | Separate Microsoft account | Can reuse the Google Cloud project already created for Google sign-in |

On operational simplicity alone, **OneDrive** wins cleanly: authorise
once, let nightly runs keep the token alive, and avoid the 7-day OAuth
testing expiry trap.

Picking between Google Drive and OneDrive looked like a quick choice —
until I looked closer at how `rclone` compares with MinIO's own
[`mc`](https://github.com/aursu/mc), and which OneDrive account to use.
