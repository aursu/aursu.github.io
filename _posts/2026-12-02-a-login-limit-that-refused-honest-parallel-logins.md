---
layout: post
title: "A Login Limit That Refused Honest Parallel Logins"
date: 2026-12-02 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  Extending MinIO's login limits to SFTP and FTP logins of built-in accounts,
  including root, turned up a flaw in the limits themselves: SFTP clients that
  open several connections at once were refused as if they were guessing.
---

The limits from the [previous post](/minio-fork/2026/12/02/an-ldap-login-that-named-its-users-and-never-stopped-a-guess.html) covered LDAP accounts. MinIO's SFTP and FTP servers also accept the accounts MinIO keeps itself: built-in users, service accounts and the root user. On `aursu.7`, five wrong passwords and then the right one, over SFTP or FTP from one address, logged in. Nothing limited the guessing, and root was among the targets.

## The same limits for built-in accounts

The limiter moved into a package of its own, and built-in accounts got the same three limits under a new configuration subsystem, `identity_builtin` ([`c3a9828db`](https://github.com/aursu/minio/commit/c3a9828dbe178679469a6a0950850fa0b25fc018)). It has the same keys and defaults as `identity_ldap`, so an administrator learns one set. Every built-in account counts, root included. The lockout applies to SFTP and FTP only, so S3 and the console stay untouched.

Two details came from SFTP itself. A client offers its public keys before a password, and without a trusted CA the server compared each offered key as an empty password, which always failed. Counting those would lock out anyone with a few keys in `~/.ssh`, so an empty password now fails before the limiter. And with LDAP enabled, a service account's secret could be checked on two paths, so one wrong password counted twice. A refusal on the first path is now final.

## The reservation that refused real users

Part of the LDAP design was that an attempt reserves, at once, the wait that would follow a failure. That way a burst of parallel guesses reaches the LDAP server one at a time. The review of the built-in change asked what that reservation does to an honest client. Until the first login finished, it refused every parallel login of the same account from the same address, with the wrong-password answer. A bind takes milliseconds, but [rclone](https://rclone.org/), lftp and sshfs open several SFTP connections at once, and services call STS in parallel. I measured ten rounds of eight parallel SFTP logins of one LDAP user from one address on `aursu.7`: 47 of 80 were refused.

For built-in accounts the fix was simple. The secret is compared locally and quickly, so the comparison runs under the limiter's lock as one step with the check ([`d00f63dfa`](https://github.com/aursu/minio/commit/d00f63dfa9858eba45a2e67801afca388960fe39)). An LDAP bind is a network call that may take up to 30 seconds, and it cannot hold a lock.

For LDAP I added a queue per account and address ([`730fc839d`](https://github.com/aursu/minio/commit/730fc839dc4a1219f7c6614bade91e1187db54bc)). While one attempt is in flight, another for the same pair waits for its result. After a success it goes ahead, and after a failure it meets the wait that follows. The limits stay exact: a burst of guesses still reaches the LDAP server one at a time. The queue is bounded, at 16 waiting attempts for at most 5 seconds, and both numbers can be configured. An attempt that ends in a lost connection or a server error now reports that too. It counts as nothing, and the waiting attempts go ahead.

I rejected the simpler alternative, which lets up to the remaining number of failures be in flight at once. It would let a burst of ten guesses through together instead of spreading them over the growing waits: about 1.6 times the guesses a day with the defaults.

| parallel logins, one account and address | before | with the queue |
|---|---|---|
| limiter alone, 8 at once with a 2 ms bind | 700 of 800 refused | 0 |
| STS against OpenLDAP, 8 at once | 4–6 of 8 refused | 0 |
| SFTP, 10 rounds of 8 | 47 of 80 refused | 0 of 80 |

Two independent reviews of the queue found more flaws; the subtlest was this one. The count of waiting attempts lived on the pair's state, and a success deletes that state, so an attempt that had already waited could lose its place to a newcomer. The count now lives per pair.

The queue was planned for the next release. I moved it into `aursu.8` instead, so that the release would not ship limits that refuse real users. One warning went into the release notes. SFTP and FTP see the TCP peer as the client, and behind source NAT every client shares one address. Failures on ten accounts then lock out every account, root included. The fix is to keep the client address at the load balancer, or to turn off the address limit. Details in notes [82](https://github.com/aursu/minio/blob/master/fork/notes/82-sftp-ftp-login-limits.md) and [83](https://github.com/aursu/minio/blob/master/fork/notes/83-ldap-login-queue.md).
