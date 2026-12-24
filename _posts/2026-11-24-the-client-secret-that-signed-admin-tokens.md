---
layout: post
title: "When the OpenID Client Secret Can Sign Its Own Admin Tokens"
date: 2026-11-24 10:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO registered the OpenID client secret as a key for checking tokens.
  Anyone who knew the secret could sign a token with any policy and trade it
  for credentials, without the identity provider. Three forks had a fix; I
  took the one whose tests covered the most attacks.
---

The first release of the fork had to close the critical advisory first. [GHSA-5cx5-wh4m-82fh](https://github.com/advisories/GHSA-5cx5-wh4m-82fh) (CVE-2026-33322) is about MinIO's OpenID Connect sign-in. The question it raises is simple: who can get administrator credentials from a MinIO server that trusts an identity provider?

## The secret was also a key

An OpenID client has an ID and a secret. The secret is meant for one conversation: the server proves to the identity provider that it is the registered client. It sits in the server's configuration, and on Kubernetes often in a Secret.

MinIO also put it into the set of keys it checks tokens against. In the last upstream code, `PopulatePublicKey` in `internal/config/identity/openid/jwt.go` adds it under the client ID:

```go
// Add client secret for the client ID for HMAC based signature.
r.pubKeys.add(pCfg.ClientID, []byte(pCfg.ClientSecret))
```

and the token check accepts `HS256`, `HS384` and `HS512`, the algorithms that sign and verify with one shared secret. So anyone who knows the client secret can write a token with any claims, `policy` set to `consoleAdmin` included, sign it with the secret, and exchange it through the STS call `AssumeRoleWithWebIdentity` for credentials with that policy. The identity provider and its keys never see the request. Upstream added this on purpose in 2022, in [`7be65f66b`](https://github.com/minio/minio/commit/7be65f66b87067ae0afc1666476295061daab0e9) ("support HS256 series of JWT signature for OpenID connect"), and a test asserted it.

## Three fixes, one choice

The advisory's only fix is in AIStor, MinIO's closed-source product. The community repository is archived. Three public forks had their own fix: [pgsty/silo](https://github.com/pgsty/silo), the jarvit/minio-image patch set, and [relvo-labs/granary](https://github.com/relvo-labs/granary). All three do the same three things: the client secret is no longer a verification key, the `HS*` algorithms are gone, and the retry after a key refresh uses the parser that has an algorithm allow-list (the old retry used one without it).

With the fix itself equal, I compared the tests. Granary's [`f54f82e1b`](https://github.com/relvo-labs/granary/commit/f54f82e1bf69f544032bd8600445eaed653000a2) checks the most shapes of the attack: each `HS*` algorithm with the client secret, `alg=none`, the provider's RSA public key used as an HMAC secret, keys of the wrong family, a key that is not in the provider's key set, each on the first parse and on the retry. I cherry-picked it with its author kept, as [`6c506ef93`](https://github.com/aursu/minio/commit/6c506ef93774e6ee8cf6896be93b5632d799be54).

Before the fix, its tests failed in exactly six cases: the three `HS*` algorithms with the client secret, on both paths. Everything else already failed on the old code, because the JWT library refuses a key of the wrong type by itself. The hole was the shared secret, nothing more.

## The attack, end to end

The release image already ran a sign-in test against [Keycloak](https://www.keycloak.org/) before it was published. I added an STS check to it ([`70e899804`](https://github.com/aursu/minio/commit/70e899804f23c0dc2f391e431859081b8c57a35b)): a real Keycloak token must get credentials, and a token forged with the client secret must not.

| Image | Keycloak token | Forged `HS256` token |
|---|---|---|
| before the fix | 200, credentials | **200, credentials** |
| with the fix | 200, credentials | 400 `InvalidParameterValue` |

The first row is the exploit, reproduced. Because the release workflow runs this script, every later release is checked against it.

One behaviour changes: an identity provider that signs its tokens with `HS*` is no longer accepted. Keycloak, Dex, Entra ID and Google sign with RS256 by default.

The fix left one thing open, written into [the note](https://github.com/aursu/minio/blob/master/fork/notes/19-oidc-hmac-confusion.md): all OpenID providers shared one key set, so a key from one provider was accepted for another provider's role. Each provider got its own key set and issuer check later, in the release of December 11 ([note 135](https://github.com/aursu/minio/blob/master/fork/notes/135-identity-provider-checks.md)).

The same release carried a second fix from the same fork, for uploads that needed less than a password: [the next post](/minio-fork/2026/11/24/writing-to-a-bucket-with-only-an-access-key-id.html).
