---
layout: post
title: "The Security Update That Fixed a Different Bug"
date: 2026-11-23 10:00:00 +0100
series: minio-fork
categories: minio go security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  A JSON library in MinIO had an advisory for a function the server never
  calls. Updating it anyway fixed something the advisory did not mention: the
  parser behind MinIO's session tokens returned wrong numbers for large
  values, without an error.
---

With the last reachable findings fixed, [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) still listed four modules that the [MinIO](https://github.com/minio/minio) server ships with a known flaw but never calls. "Not called" is a statement about today's code. The next call site, in MinIO or in a library, makes it reachable, and the flawed version is in the binary either way. So I updated all four, each to the latest patch release of the version line it was on ([#39](https://github.com/aursu/minio/pull/39)).

One of them was [`buger/jsonparser`](https://github.com/buger/jsonparser), at 1.1.1. Its advisory is a denial of service in `Delete` on malformed input, and MinIO never deletes anything with it. It uses the library in one place: the parser for its own JSON Web Tokens, the session tokens behind every STS credential and every console login. That parser reads `exp`, `iat` and `nbf`, the expiry, issue and not-before times, with `jsonparser.ParseInt`.

## What else 1.1.2 changed

Version 1.1.2 is not the 2021 release plus one fix; it is everything merged since then, plus the fix. So I read what changed in the functions the token parser calls, and `ParseInt` had a rewritten overflow check. In 1.1.1 it multiplied, added the digit, and called it an overflow only if the result came out smaller than before:

```go
b = (10 * v) + int64(c-'0')
...
if overflow = (b < v); overflow {
```

A multiplication by ten can wrap around and still land on a larger number, and then that check sees nothing. The same three inputs on both versions:

| Input | 1.1.1 | 1.1.2 |
|---|---|---|
| `9223372036854775807` (the largest int64) | that number | that number |
| `9223372036854775808` | overflow error | overflow error |
| `41927999538077221282` | `5034511390658118050`, no error | overflow error |

On two million random numbers of 18 to 25 digits, 1.1.1 returned a wrong value without an error for 55,524 of them; 1.1.2 for none. Both accept every value that fits.

## Why this was not a hole

For MinIO's tokens this was a correctness bug, not a vulnerability. The claims are parsed before the signature is checked, so anyone can send such a number into the parser. But the expiry is judged only after the HMAC signature matches, and the signing key is the server's own. A token with a wrapped `exp` had to be signed by MinIO, and MinIO never writes such values. With 1.1.2, a token like that is now rejected as malformed instead of being read with a time nobody wrote.

Still, it is not what anyone wants under the code that decides when a session ends. It was fixed only because a scanner flagged a function MinIO does not use, and the update was read before it was taken.

## Why not the newest version

jsonparser's newest release was 1.6.1, not 1.1.2. Versions 1.2.0 to 1.6.1 were all published within four days in July 2026, after five years without a release. For the library under every session token, a jump of that size gets its own pull request with its diff read, not a ride along with a security update. etcd stayed on its 3.5 line for the same kind of reason: it is the IAM backend in deployments that use it.

The other three updates are in [the note on the four not-called findings](https://github.com/aursu/minio/blob/master/fork/notes/16-not-called-findings.md). After it, `govulncheck` reported nothing at all, reachable or not, for the first time in the fork.

The server was ready for a release. The fork had no image to release it in.
