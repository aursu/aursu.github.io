---
layout: post
title: "A Request That Chose the Values Its Policy Checked"
date: 2026-12-11 14:00:00 +0100
series: minio-fork
categories: minio security
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  One request header turned a MinIO home-directory policy into access to
  every user's files. The first fix closed that header. Two independent
  reviews showed the class was every header and query parameter, and took
  three rounds to close.
---

Two items in AIStor's release notes of May and August 2026 led me here. I measured the defect on aursu.13, the fork's release at the time, and it was open in upstream MinIO too.

## One header, every home directory

The setup is the textbook home-directory policy. A user may read `home/${aws:username}/*`, and nothing else.

A plain GET of another user's file, `home/victim/secret.txt`, was refused. The same GET with one extra header, `X-Amz-Tagging: ../username=victim`, returned the file. With write rights in the same policy, PUT and DELETE into the other user's directory worked the same way.

`getConditionValues` collects the values a policy's conditions compare. It took the tags from the request's `X-Amz-Tagging` header and stored each one as `pathJoin("ExistingObjectTag", key)`. `pathJoin` cleans the path, so the key `../username` became the condition key `username`, which `${aws:username}` is read from. On GET and HEAD the handler replaced the header with the object's stored tags, but only when the object had tags. For an untagged object, the client's header was used.

The first fix ([`26bcc2e`](https://github.com/aursu/minio/commit/26bcc2e6cbf4dab30043ae101bb45f8cc07b94be)) built tag keys by concatenation, used only stored tags, and refused the internal bucket as a copy source. Its tests killed all nine mutations, and every measured attack was refused.

## The fix closed my attacks, not the class

An independent review got only the change, the facts and one question: where else can this effect be reached? It ran 47 probes against a full test server. 34 of them still got past a policy on the fixed branch, as many as on the base.

Two I re-measured myself. An anonymous `?ExistingObjectTag%2Fpublic=yes` read an object tagged `public=no`. A header `SourceIp: 10.99.1.1`, or the query parameter `?SourceIp=10.99.1.1`, passed an `aws:SourceIp` allow-list from any address.

Every request header and query parameter had been a condition value. The policy engine looks a key up in its header spelling first, so any of them could add to a value only the server should set, or replace it. An earlier fix had closed only the `X-Forwarded-For` route to `SourceIp`.

## Naming the sources instead of filtering names

The second round ([`339fdc3`](https://github.com/aursu/minio/commit/339fdc3c97bf1b92bf70b379cb513053c30927af)) stopped blocking names. A request now contributes values only from where the server takes the value it acts on: the `X-Amz-*` headers, and the query parameters `prefix`, `delimiter` and `max-keys`.

A handler that loaded an object's stored tags passes them in an internal `X-Minio-Internal-*` header, and the server refuses such a header from a client before routing. A handler that never loaded them now passes none, so a tag condition there fails closed. Before, it saw whatever the client sent.

My first version of this round also kept a list of server-only key names. The mutation check showed the list decided nothing once the sources were fixed, so I removed it. The review's 47 probes became a regression test.

## Round three

A second review ran every one of the 55 supported condition keys through a matrix. No header or parameter changed a server value any more, but it found four blockers. Two of them:

- **My own regression.** ListBuckets set `prefix` and `delimiter` itself, as headers, to check a whole bucket. The "`X-Amz-*` only" rule dropped them, and a user whose list grant had an `s3:delimiter` condition saw no buckets. They now travel in server-only headers too.
- **Repeated values.** The server acts on the first value of a repeated parameter, while a condition accepted any of them. `?prefix=home/bob/&prefix=home/alice/` passed Alice's condition and listed Bob's directory. Now only the first value counts.

The storage class showed the model was still too narrow. The server also reads it, and the tags, from the query string, so a class given as a query parameter passed a `Deny` on the class. The rule became: each value comes from where the server reads it ([`a82da93`](https://github.com/aursu/minio/commit/a82da938a18f9584a6b8951b9094c90f306fe3e2)). An upload that gives its tags or class twice is refused.

All of it went out in aursu.14 on 11 December. Standard clients run side by side against aursu.13 and aursu.14 got a different answer on only two requests, both listed in the release text. The full table of sources is in [Policy condition values](https://github.com/aursu/minio/blob/master/docs/iam/policy-condition-values.md), and the details are in note [132](https://github.com/aursu/minio/blob/master/fork/notes/132-condition-keys-copy-source.md).

The class was not closed yet: a condition could still see a value spelled differently from the one the server acted on.
