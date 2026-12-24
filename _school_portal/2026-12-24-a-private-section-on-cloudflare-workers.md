---
title: "A Private Section on Cloudflare Workers, with Google Sign-In"
date: 2026-12-24 10:00:00 +0100
categories: [school-portal, cloudflare, site]
description: "Why a page behind a login cannot live on a GitHub Pages user site, and how a separate static site on Cloudflare Workers sits behind Cloudflare Access with Google sign-in."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

This section never names the school, the class or the student. That rule
is right for a public site, but it leaves the most useful details out:
what the portal actually showed, which subject is behind, which teacher
asked for what. I want a second place for this project where those
details can be written down, readable by my family and nobody else.

The first question was whether a part of this site can simply sit behind
a login. It cannot, and the reason is worth knowing before choosing
anything else.

## Why GitHub Pages cannot do it

This site is a GitHub Pages **user site**: the repository
`aursu/aursu.github.io` belongs to my personal account and is public.
Two facts from GitHub's own documentation close the question.

- **Private publishing is an organization feature.** "To publish a
  GitHub Pages site privately, your organization must use GitHub
  Enterprise Cloud"
  ([GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site)),
  and even then "access control is available for project sites
  published from a private or internal repository that the organization
  owns"
  ([GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites)).
  A personal `<name>.github.io` site is neither.
- **A private repository does not make a private site.** "GitHub Pages
  sites are publicly available on the internet, even if the repository
  for the site is private"
  ([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)).
  And on GitHub Free the repository must be public anyway.

The second fact matters more than the first. Whatever a page shows, its
source sits in a public repository. A "hidden" section on this site would
be readable on GitHub by anyone who opens the repository.

Two workarounds come up quickly, and both fail:

- **Encrypt the pages in the browser** (tools like
  [StatiCrypt](https://github.com/robinmoisson/staticrypt)): the page is
  published encrypted and a password decrypts it locally. It is one
  shared password with no names attached, so access cannot be taken from
  one person without changing it for everybody. The encrypted text stays
  in a public repository for good, so a weak password can be guessed
  offline, as often as the attacker likes.
- **An unlisted address**: not protection. Addresses leak, and the source
  is public anyway.

So the private part has to be a separate site, from a private
repository, behind a real sign-in.

## The pieces

### A static site on Cloudflare Workers

[Cloudflare Workers](https://developers.cloudflare.com/workers/) runs
code on Cloudflare's network, and a Worker can also serve plain files:
HTML, CSS, images. That feature is called
[static assets](https://developers.cloudflare.com/workers/static-assets/).

I expected to use [Cloudflare Pages](https://developers.cloudflare.com/pages/),
the product built for static sites. Its own documentation now opens by
sending new projects elsewhere: "For new static sites and full-stack
applications, start with Cloudflare Workers." Pages is still there; the
advice is about new projects, and this is one.

For a site like this the free plan is not a constraint:

| Limit (free plan) | Value |
|---|---|
| Requests to static files | "free and unlimited" |
| Files per deployed version | 20,000 |
| Size of one file | 25 MiB |

(Sources: [billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/),
[limits](https://developers.cloudflare.com/workers/platform/limits/).)

The Worker is described by a [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
configuration file in the repository. For a site that is only files, it
is short:

```toml
name = "notes"
compatibility_date = "2026-12-24"

# No second way in: neither the workers.dev address nor per-version URLs.
workers_dev = false
preview_urls = false

# Serve the built site; no Worker script of its own.
[assets]
directory = "./_site"
not_found_handling = "404-page"

# The site's own hostname. Cloudflare creates the DNS record and
# issues the certificate.
[[routes]]
pattern = "notes.example.com"
custom_domain = true
```

(In TOML a plain key belongs to the table above it, so the two
switches have to come before `[assets]`; placed at the end, they would
silently become part of the route.)

`notes.example.com` stands for a subdomain of a domain I already keep on
Cloudflare. For such a hostname "Cloudflare will create DNS records and
issue necessary certificates on your behalf"
([custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)).
`not_found_handling = "404-page"` answers an unknown address with the
site's own `404.html`.

### The trap: a site has more than one address

A Worker does not only answer on its own domain. "All Workers are
assigned a `workers.dev` route when they are created or renamed"
([workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/)),
and each uploaded version can get its own address, called a
[Version URL](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/)
(formerly "preview URL"). "When enabled, Version URLs are publicly
available."

If only `notes.example.com` were protected, the same pages would still
be readable at the `workers.dev` address. Cloudflare's documentation
warns about exactly this for Pages, and the same reasoning holds here.

The defaults depend on each other: `workers_dev` "defaults to `true`
when the configuration has no `route` or `routes`, and `false`
otherwise", and Version URLs follow `workers_dev`
([Wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)).
With a custom domain in `routes`, both would already be off. I write
them out anyway: a default that depends on another setting is the kind
of thing that changes silently when the file is edited a year later.

### Cloudflare Access in front of everything

[Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/)
is Cloudflare's sign-in gate. A request to a protected address meets a
login page first; the site is served only after the person has proven
who they are and a policy has said yes. Nothing reaches the browser
before that, which is the difference from the encrypted-page approach.

The free plan costs "$0 forever" with a "50 user limit"
([plans](https://www.cloudflare.com/plans/zero-trust-services/)). A
family is far below that.

The finding that settled the design: Access can be attached to the
Worker itself, not only to one hostname. In the Worker's **Access** tab,
**Protect this Worker behind Access** with **All traffic** "automatically
protects every domain associated with the Worker, including its routes,
Custom Domains, `workers.dev` hostname, and previews"
([Access for Workers](https://developers.cloudflare.com/workers/configuration/cloudflare-access/)).
One switch covers every address, including ones I might add by mistake.
With `workers_dev` and `preview_urls` off as well, there are two
independent locks on the side doors.

The policy says who gets in. The
[**Emails** selector](https://developers.cloudflare.com/cloudflare-one/policies/access/)
takes specific addresses: mine and my family's. A session lasts 24 hours
by default and can be set "from immediate timeout to one month"
([session management](https://developers.cloudflare.com/cloudflare-one/identity/users/session-management/)).

A side note for later: a Worker serving only files has no server behind
it, so there is no origin to reach around Access. For a Worker with its
own code, Access hands it the signed-in identity in `ctx.access`; with
static assets "the router does not pass `ctx.access` to the user
Worker", which matters only once the site has code that needs to know
who is reading.

### Signing in with Google

Access does not keep passwords. It asks an identity provider, and
[Google](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/google/)
is one, with no Google Workspace needed: "You can integrate Google
authentication with Cloudflare Access without a Google Workspace
account." The setup is an OAuth client in the Google Cloud console:

1. An OAuth consent screen with the audience type **External**.
2. An OAuth client of the web-application type, with
   - the authorized JavaScript origin
     `https://<team-name>.cloudflareaccess.com`;
   - the authorized redirect URI
     `https://<team-name>.cloudflareaccess.com/cdn-cgi/access/callback`.
3. The client ID and secret pasted into Zero Trust as a new Google
   identity provider.

`<team-name>` is the name chosen when Zero Trust is first set up in the
Cloudflare account.

One consequence is easy to miss: with an External audience "any user
with a Gmail address can log in". Logging in proves who someone is; it
does not let them in. The Emails policy does that, so it is the line
that must be right.

As a second way in I will add the
[one-time PIN](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/):
Access emails a code, valid for 10 minutes, and "only sends the email if
the user is allowed by an Access policy". It is no longer switched on
for new accounts: "OTP is no longer added automatically, but you can set
it up at any time." It is the fallback for someone without a Google
account.

## How the site gets built

The source goes into a private repository with the same Jekyll setup and
look as this site. A GitHub Actions workflow builds it and deploys with
the official action, as Cloudflare's
[GitHub Actions guide](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)
shows:

{% raw %}
```yaml
- uses: cloudflare/wrangler-action@v4
  with:
    apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```
{% endraw %}

The token is created from the **Edit Cloudflare Workers** template and
stored as a repository secret, so it is never in a file.

The alternative is [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/):
Cloudflare connects to the repository and builds on every push, with
3,000 build minutes a month and one build at a time on the free plan
([limits](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)).
I prefer GitHub Actions: the build of both sites then lives in the same
kind of place, and Cloudflare needs no access to my GitHub account.

## The order of work

1. Zero Trust set up in the Cloudflare account; Google and the one-time
   PIN added as identity providers; the Emails policy written.
2. The first deployment with `workers_dev` and `preview_urls` off.
3. Access on the Worker, **All traffic**, before anything private is
   published: the first deployment holds only a placeholder page.
4. A check from outside, without a session: the custom domain answers
   with the Access login page, and the `workers.dev` address does not
   serve the site. Only then the first real page.

Step 4 is the one that counts. The documentation says what should
happen; a request without a session shows what does. The next post on
this will say what the check returned.
