---
layout: post
title: "Signing In to MinIO as Someone Else"
date: 2026-12-25 10:00:00 +0100
series: minio-fork
categories: minio security iam
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's certificate sign-in mapped a certificate the client had not proved
  it owned. Its FTP server let one LDAP user take over another's session by
  creating an access key with that user's name. Two fixes in aursu.20, and the
  timing leak my own FTP fix introduced.
---

Two of the fixes in aursu.20, released on 24 December, are about the same question: which identity does a login prove? In both cases MinIO answered with a name it had not proved. Both had public fixes in pgsty's fork since 14 December, which the [fork triage](/minio-fork/2026/12/11/finding-bugs-in-my-fork-through-other-peoples-fixes.html) put on the list for this release.

## The certificate TLS did not prove

MinIO can issue STS credentials to a client that authenticates with a TLS client certificate: `AssumeRoleWithCertificate`, turned on with `MINIO_IDENTITY_TLS_ENABLE=on`. The certificate's common name selects the policy.

The TLS handshake proves that the client holds the private key of the *first* certificate it sends. The handler dropped every CA certificate from the chain and mapped the first certificate left. So a client that held the key of any self-signed CA sent two certificates: its own CA first, then another user's certificate. TLS proved the CA's key. The handler dropped the CA, verified the other user's certificate and issued that user's credentials. Client certificates are not secret: a TLS client shows its certificate to every server it connects to.

Measured on aursu.19: that chain got the victim's credentials and listed the victim's bucket. The code is upstream's.

The first certificate must now be the leaf, and a chain that starts with a CA is refused ([`e5813ac`](https://github.com/aursu/minio/commit/e5813ac876aec07ed76cf1e1cf2225f6311b1ca1)), as in pgsty's [`1a89031`](https://github.com/pgsty/silo/commit/1a890313df0eccff1fb497a669ee0644518f957d). The handler also stopped rewriting the connection's chain in place, which later requests on the same keep-alive connection saw. I did not compare public keys to find the leaf TLS proved: Go, OpenSSL and browsers all send the leaf first, so that gives the same answer with more code.

## A session that changed owners

With LDAP on, an FTP or SFTP login name can be an LDAP user or an access key, and any LDAP user may create an access key for themselves with any free name.

In a test with upstream's LDAP test directory, the user `liza`, with only an S3 policy, created an access key named `dillon`, the name of another LDAP user:

- `dillon`'s open FTP session started reading `liza`'s data. The FTP server resolved the login name again for every operation, access keys first.
- `dillon`'s new FTP and SFTP logins were refused. The same-named access key was checked, and his LDAP password never reached the directory.
- `dillon`'s failed attempts counted against `liza`'s key, which then refused its own secret.

Since [`627cab0`](https://github.com/aursu/minio/commit/627cab036ac2646f83e47d65aa53d9ce51feec49) a session keeps the identity its login proved: the access key with its kind and parent user, or the LDAP DN. Every operation checks that this identity still holds. A password login tries the access key, then the LDAP bind, and a wrong secret counts against the key only when the bind fails too. pgsty's fix [`bd80336`](https://github.com/pgsty/silo/commit/bd803363d0168c75e9cf7613e6c46388ee75dabd) keeps the login name and the kind of account. I kept the parent user as well, so an access key deleted and created again by someone else does not pass.

## The leak my fix added

Sending a wrong secret through the LDAP bind had a cost I did not see. With LDAP on, a failed bind lasts about a second: the directory configuration has a failure delay. A right secret refused by the login lockout was answered at once.

A review before aursu.21 measured it on aursu.20 over FTP during a lockout: the right secret was refused in about a millisecond, a wrong one in a second, and 60 of 60 attempts were told apart. So the lockout no longer stopped an online guess of an access key's secret. aursu.19 had not been affected.

In aursu.21 a right secret refused by the lockout runs the same LDAP bind first, so both answers take the same time ([`7736ffc`](https://github.com/aursu/minio/commit/7736ffcd5b3eda3dbae9a9861a12f771df3ad2b5)). I did not add a sleep of the same length: the bind's time includes the directory's round trip and its own wait, and running the same call keeps the two equal whatever either becomes.

Details are in notes [207](https://github.com/aursu/minio/blob/master/fork/notes/207-sts-certificate-first-leaf.md), [210](https://github.com/aursu/minio/blob/master/fork/notes/210-ftp-sftp-login-identity.md) and [241](https://github.com/aursu/minio/blob/master/fork/notes/241-ftp-ldap-lockout-same-time.md).
