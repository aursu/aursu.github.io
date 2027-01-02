---
layout: post
title: "Credentials MinIO Handed Out Too Easily"
date: 2026-12-25 14:00:00 +0100
series: minio-fork
categories: minio security iam
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  MinIO's Console accepted an SSO state from any browser and told anyone the
  HMAC it expected. Its SFTP server wrote STS credentials for a public key
  nobody had proved. A restricted access key could create keys with its
  parent's rights. Three fixes in aursu.20.
---

Three more fixes in aursu.20, released on 24 December, concern credentials that MinIO issued, or let someone create, before it had checked enough. One is in the web Console, one in the SFTP server, one in the admin API for access keys.

## An SSO state anyone could sign

When a user signs in to the Console through an OpenID provider such as [Keycloak](https://www.keycloak.org/), the Console sends the browser to the provider with a `state` value and checks it when the browser comes back with a code. The state is what ties the returning browser to the sign-in it started.

MinIO's state had neither a time nor anything of the browser in it. Measured on aursu.19 with Keycloak, the code and state of one sign-in signed in a fresh browser with no cookies at all. So an attacker could start a sign-in to their own account and have a victim's browser finish it: the victim then works in the attacker's account, and what they upload can land there. This is login CSRF.

The check also failed open in its error message. A state with a wrong HMAC was answered with "oauth2 state is invalid, expected" followed by the HMAC the server wanted. A state built with that value passed, so anyone could sign any state without the key.

Since [`371a7b8`](https://github.com/aursu/console/commit/371a7b851f9afd6c9419316b3f26a5e7d24615e0) in the fork's Console, the state carries its time and the hash of a random nonce that the login page keeps in an `sso-state` cookie of that browser. It is accepted for 30 minutes, in that browser only, and the errors are fixed texts. The state carries the nonce's hash, not the nonce: the state passes through the provider and its logs. I chose 30 minutes over 10 because a sign-in with a second factor can be slow, and Keycloak closes its own login session after 30 minutes anyway. Sign-ins begun before the upgrade start again.

## Credentials for a key nobody proved

An SFTP client signs in with a public key in two steps. It first asks whether a key would be accepted, and only then proves that it holds the private key. Go's [`x/crypto/ssh`](https://pkg.go.dev/golang.org/x/crypto/ssh) calls the server's key callback already at the question.

For LDAP users, MinIO's callback issued STS credentials there, wrote them to the IAM store and sent them to site replication. Measured on aursu.19: 20 offers of a user's public key, without the private key and none of them authenticated, wrote 20 STS credentials. Public keys are public, so anyone could make the server write and replicate IAM entries, one per offer.

The callback now only checks the user and the key, and the credentials are issued once per connection, when its first SFTP session starts, after the handshake ([`5540254`](https://github.com/aursu/minio/commit/55402541bec72b3eeff8800e70aee216aed5f58f)). pgsty's [`2b55a65`](https://github.com/pgsty/silo/commit/2b55a65a3558218d7edae6a96b248e9616765219) fixes the same. The callback never sees the signature, so the check could not move into it.

## A restricted key that lifted its restriction

An access key can carry its own policy, narrower than its parent user's, and an STS session can carry a session policy. Such a credential should act within that policy. But a credential allowed `admin:CreateServiceAccount` or `admin:UpdateServiceAccount` could manage every key of its parent.

Measured on aursu.19, an access key restricted to reading one prefix, whose policy also granted those actions, got its parent's rights three ways: by replacing its own policy, by taking over a sibling key with a new secret and a wide policy, and by creating a key without a policy. An STS session with a session policy managed the last two.

Now such a credential creates no access key, and changes no key but itself, and of itself only the secret, name and description (same commit). Keys that inherit their parent's policy are unchanged: that is how LDAP and OpenID users manage their keys, the Console included. I did not forbid every change: a key must still be able to rotate its own secret. Checking that a new policy is a subset of the caller's was the other option, but deciding whether one policy includes another is not possible in general, with conditions and wildcards.

Details are in the Console's note [34](https://github.com/aursu/console/blob/master/fork/notes/34-sso-state-binding.md) and in notes [199](https://github.com/aursu/minio/blob/master/fork/notes/199-sftp-ldap-credentials-after-handshake.md) and [200](https://github.com/aursu/minio/blob/master/fork/notes/200-restricted-credentials-manage-no-keys.md).
