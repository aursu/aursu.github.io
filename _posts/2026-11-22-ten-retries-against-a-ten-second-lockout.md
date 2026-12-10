---
layout: post
title: "Ten Retries Against a Ten-Second Lockout"
date: 2026-11-22 14:00:00 +0100
series: minio-fork
categories: minio ci nginx
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A MinIO resiliency test failed before its first check on a dependency
  update. The cause was not the update but two defaults meeting: nginx locks
  out a failed upstream for ten seconds, and the setup script retried for
  exactly ten seconds.
---

The [MinIO](https://github.com/minio/minio) repository has a resiliency test suite: four nodes behind [nginx](https://nginx.org), and tests that stop nodes, corrupt data and check that the cluster heals. On the Prometheus update ([#31](https://github.com/aursu/minio/pull/31)) it failed before running a single test. The setup script could not even register the cluster with `mc`:

```
11:01:27.18  sleep to wait for MinIO Server to be ready prior mc commands
11:01:27.22  mc: <ERROR> Unable to initialize new alias … 502 Bad Gateway
             … nine more, one a second …
11:01:37.43  retry: timeout while running: mc alias set
```

A dependency update that breaks cluster startup would be serious. But the answer was `502 Bad Gateway`, from nginx, not an error from MinIO.

## Two ways to start

I timed the same start on my build host, master against the update, five rounds each, asking nginx for the cluster health every quarter of a second from the moment the containers were up. Both builds showed the same two patterns, at the same rate:

- **fast**, three rounds of five: MinIO answers `503` for two to four seconds while the nodes find each other, then `200`;
- **slow**, two rounds of five: nginx answers `502` for about ten seconds, then `200`.

So it was not a regression. Something in the test setup sometimes cost ten seconds.

## Where the ten seconds came from

The test's nginx configuration lists the four nodes in an upstream block with no options:

```
upstream minio {
    server minio1:9000;
    server minio2:9000;
    server minio3:9000;
    server minio4:9000;
}
```

That means nginx's defaults, [`max_fails=1` and `fail_timeout=10s`](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#server). If the first request arrives before the nodes listen on their port, every server fails once, nginx marks all four unavailable for ten seconds, and answers `502` to everything until then. The fast pattern is the other case: the nodes already listen when the first request comes, and the `503` is MinIO itself, up but not yet at quorum.

The setup script retried `mc alias set` ten times, one second apart. Its whole patience was exactly the length of the lockout. On #31 the tenth attempt came less than a second before the lockout ended.

## The fix, and the one I did not make

The script now retries for 60 seconds, with a comment saying why ([#32](https://github.com/aursu/minio/pull/32)). I ran the setup against a fresh cluster six times with each version: the old script failed all six, the new one passed all six. All 123 failed attempts in those rounds were nginx's `502`. The passing rounds got through once about ten seconds of refusals were over: the lockout ending, not the nodes being slow.

Setting `max_fails=0` would have removed the lockout instead. I left it alone: the nginx configuration is part of what the suite tests, and the later tests stop nodes behind this same upstream. Waiting longer changes how patient the setup is, not the system under test.

I did not run the full suite locally to check: its cleanup removes every container on the host and prunes all images and volumes. The test called only the setup script, in its own compose project. The details and the timing tables are in [the note on the fix](https://github.com/aursu/minio/blob/master/fork/notes/11-resiliency-init-window.md).

Earlier the same day the upgrade test had got the same treatment, for the same reason: when it times out, it now prints what the cluster answered and the last lines of every node's log ([#29](https://github.com/aursu/minio/pull/29), [note](https://github.com/aursu/minio/blob/master/fork/notes/09-upgrade-test-diagnostics.md)). A CI failure that does not say what the system answered can only be rerun, not judged.

With the CI quiet again, the step all these updates had prepared could go in: the server could embed the full console.
