---
layout: post
title: "An LDAP Login That Named Its Users and Never Stopped a Guess"
date: 2026-12-02 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's unauthenticated LDAP login told an unknown user from a wrong password
  and let anyone guess without limit. The fix needed one answer, one response
  time, and three limits for three kinds of guesser.
---

An application gets temporary S3 credentials for an LDAP user by calling `AssumeRoleWithLDAPIdentity` with the user's name and password. The call needs no other authentication; that is its purpose. [GHSA-jv87-32hw-hh99](https://github.com/advisories/GHSA-jv87-32hw-hh99) (CVE-2026-33419, rated critical) found two problems with it. The fix shipped in `aursu.2` on 26 November; the follow-up work came a week later and gets the next two posts.

On my first release, `aursu.1`, a failed login explained itself:

- an unknown user: `Unable to find user DN: User DN not found for: nosuchuser`;
- a known user with a wrong password: `LDAP auth failed for DN uid=dillon,ou=people,…: LDAP Result Code 49 "Invalid Credentials"`.

Anyone could list the directory's users, with their DNs. Then they could guess passwords without limit: 20 wrong passwords in a row and then the right one all reached the LDAP server, and the last one returned credentials. The SFTP and FTP logins call the same code.

## One answer, one response time

Every failure that depends on the user now gives the same message: "LDAP authentication failed: user not found or invalid password" ([`edf723244`](https://github.com/aursu/minio/commit/edf7232440265f634432cf251c44e95fc314fe91)). The words "not found" stay on purpose. The console tries its built-in login (root and access keys) only when the LDAP error contains them. Without those words, root could not log in to the console while LDAP was enabled. The real cause goes to the server log when an administrator should see it, such as an ambiguous user or a lost connection.

The message was not the only leak. An unknown user was answered without a password bind, in about 1.2 ms. A failed login now takes at least `login_failure_delay`, one second by default. I rejected a decoy bind for unknown users: an LDAP server can refuse a bind to a missing DN faster than it checks a password, so the timing would still differ. A floor does not depend on the server.

## Three limits for three guessers

A limit counts per client address, which is why the [trusted-proxy rules](/minio-fork/2026/11/25/passing-an-ip-restricted-bucket-policy-with-one-header.html) had to come first. The model is the Linux login: the wait doubles after every failure, and enough failures lock the account. One limit cannot cover every guesser, so there are three ([`c10527bf9`](https://github.com/aursu/minio/commit/c10527bf9d87c111260b9d2258fa1203c4fa49b0) and the two after it):

| guesser | limit | defaults |
|---|---|---|
| one address, one account | wait doubling, then lockout of that pair | 1 s, ×2, lockout after 10 failures for 15 min |
| one address, many accounts | lockout of that address | 10 accounts in 15 min |
| many addresses, one account | lockout of that account | 100 failures in 15 min |

Keying the first limit by account alone would let anyone lock out any user. With the address in the key, a guesser locks out only their own address. Password spraying tries one common password on many users and never reaches ten failures on one, so the address limit catches it. A botnet spreads one account's guesses over many addresses, and only the account limit catches that. It is also the one limit that locks out the owner, so its default is high, and a success does not reset it. Otherwise the owner's login during an attack would hand the guessers a fresh hundred.

Two smaller decisions mattered as much. A refused login gets the wrong-password answer, not 429. Only accounts that exist are ever locked, so a distinct answer would reveal that the account exists. And an attempt reserves the wait that would follow a failure at once. Otherwise a thousand parallel requests would all pass the check before the first failure was counted.

Checked live against OpenLDAP, with each limit lowered to make the test short:

| step | `aursu.1` | `aursu.2` |
|---|---|---|
| an unknown user, then a wrong password | two different messages, 1.2–1.4 ms | one message, 1.001–1.003 s |
| 20 wrong passwords from A, then the right one from A | **credentials** | refused, the same message |
| the right password from B | credentials | credentials |
| one password on two accounts from A, then the right one | **credentials** | refused |
| one wrong password each from A, B and C, then the right one from D | **credentials** | refused |

With the defaults, one address gets at most 10 tries per account in about 24 minutes, where it was unlimited before. Each server counted on its own, though, so a cluster of N servers allowed N times that. Closing that gap is the post after next. The design is in notes [29](https://github.com/aursu/minio/blob/master/fork/notes/29-ldap-uniform-failure.md) to [32](https://github.com/aursu/minio/blob/master/fork/notes/32-ldap-account-limit.md).
