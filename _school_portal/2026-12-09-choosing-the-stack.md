---
title: "Choosing the Stack"
date: 2026-12-09 14:00:00 +0100
categories: [school-portal, architecture]
description: "React with TypeScript in front, Spring Boot behind, an OpenAPI contract between them, and a Google sign-in that keeps the tokens on the server."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

The previous post ended with the small Python proposal turned down. What I
asked for instead was this:

> I want this to be a full, modern web application. I don't know — React
> with all the bells and whistles on the front. The backend: I want Java.

This post turns that brief into concrete pieces.
The rule for each piece was the same: take the mainstream choice unless
there is a reason against it, and write down what lost.

| Layer | Choice | Lost |
|---|---|---|
| Frontend | React, TypeScript, Vite, React Router, TanStack Query, Tailwind CSS, shadcn/ui | Next.js |
| Contract | OpenAPI generated from the backend, TypeScript client generated from that | hand-written `fetch` calls |
| Backend | Java 25, Spring Boot 4, Spring Security, Spring Data JPA, Flyway | Quarkus, Micronaut |
| Sign-in | Google, handled by the backend; the browser holds only a session cookie | tokens in the browser |
| Portal sync | a separate Playwright container | Playwright inside the backend |

The database has a post of its own, the next one.

## The frontend

[React](https://react.dev/) with [TypeScript](https://www.typescriptlang.org/),
built by [Vite](https://vite.dev/). The result is a single-page application:
a bundle of static files that the browser loads once, after which every
screen is drawn in the browser and only data travels over the network.
[React Router](https://reactrouter.com/) maps addresses such as `/week` or
`/subject/maths` to screens.

Data from the server is a different kind of state from what the user is
typing into a form: it lives on the server, goes stale, and has to be
fetched again. [TanStack Query](https://tanstack.com/query/latest) handles
exactly that. A screen says which data it needs, under a key, and gets
caching, loading and error states, and a re-fetch when the data is changed
elsewhere:

```tsx
function Week({ week }: { week: string }) {
  const { data, isPending, isError } = useQuery({
    queryKey: ['entries', week],
    queryFn: () => api.listEntries(week),
  });

  if (isPending) return <p>Loading…</p>;
  if (isError) return <p>Could not load the week.</p>;
  return <EntryList entries={data} />;
}
```

Two screens asking for `['entries', week]` share one request and one cached
answer. When a photo is reviewed and the week's state changes, one call,
`queryClient.invalidateQueries({ queryKey: ['entries', week] })`, marks that
key stale, and every screen showing it fetches it again.

The look comes from [Tailwind CSS](https://tailwindcss.com/) and
[shadcn/ui](https://ui.shadcn.com/). The second is not a library in the
usual sense: its components (buttons, dialogs, tables) are copied into the
project as source files. They are mine to read and change, and no package
update can redesign them.

[Next.js](https://nextjs.org/) lost. Its main strength is rendering pages on
a server: fast first loads and pages that search engines can read. Behind a
login on a home network neither matters, and it would add a Node.js server
to run next to the Java one.

## The contract between the two

The frontend and the backend have to agree on every request and response.
Written by hand on both sides, they drift apart quietly: a field renamed in
Java is still read under its old name in TypeScript, and the mistake shows
up only on screen.

So there is one source of truth. The backend describes its API in
[OpenAPI](https://www.openapis.org/), generated from the code by
[springdoc-openapi](https://springdoc.org/), and the frontend's client is
generated from that description. This is the code-first variant: the Java
code is the contract, the OpenAPI document is derived from it. A record
and a controller on the Java side:

```java
public record EntryDto(long id, LocalDate date, String course,
                       String topic, String homework) {}

@RestController
@RequestMapping("/api/entries")
class EntryController {

    @GetMapping
    List<EntryDto> list(@RequestParam @DateTimeFormat(iso = ISO.DATE) LocalDate week) {
        // ...
    }
}
```

become, on the TypeScript side, a type along these lines (the exact shape
depends on the generator, which is picked when the skeleton is built):

```ts
export interface EntryDto {
  id: number;
  date: string;      // ISO date, "2026-12-09"
  course: string;
  topic: string;
  homework: string;
}
```

Rename `homework` in Java, regenerate, and every place in the frontend
that reads the old name stops compiling.

## The backend

[Java 25](https://openjdk.org/projects/jdk/25/), the current long-term
support release, and [Spring Boot 4](https://spring.io/projects/spring-boot)
with [Spring Security](https://spring.io/projects/spring-security) for
sign-in and access, [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
for the database, and [Flyway](https://documentation.red-gate.com/flyway)
for schema migrations: versioned SQL files applied in order, so every
database, from a test container to the one on the server, has the same
schema.

[Quarkus](https://quarkus.io/) and [Micronaut](https://micronaut.io/) are
lighter and start faster. They lost on community size: Spring has the most
documentation, answers and examples, which counts more here than start-up
time.

## Sign-in: the tokens stay on the server

Sign-in is with a Google account. The usual way for a single-page
application is to run the sign-in in the browser and keep the tokens there,
often in `localStorage`. Any script on the page can read `localStorage`:
an injected one, or a compromised npm package among the hundreds a
frontend pulls in. Whoever reads the token can call the API as me.

The other way is a backend for frontend (BFF): the backend runs the whole
sign-in, keeps the tokens, and gives the browser only a session cookie
marked `HttpOnly`, which scripts cannot read. It is one of the
architectures in [RFC 10017](https://www.ietf.org/ietf-ftp/rfc/rfc10017.html),
the IETF's best current practice for OAuth in browser applications. Here
the backend is the API itself, so nothing extra is deployed:

<figure class="diagram">
{% include diagrams/school-portal-bff-sign-in.svg %}
<figcaption>Steps 6 and 7 are the point: the code is exchanged for tokens between the API and Google, and the browser only ever sees a cookie.</figcaption>
</figure>

On the server side Spring Security does all of it. A sketch of the
configuration (the project's own code comes with the skeleton):

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, email, profile
```

```java
@Configuration
class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .oauth2Login(Customizer.withDefaults());
        return http.build();
    }
}
```

The name `SecurityFilterChain` is the design pattern: a chain of
responsibility. Every request passes through an ordered list of filters,
and each one either handles it or passes it on. `oauth2Login` adds two of
them: `OAuth2AuthorizationRequestRedirectFilter` answers step 1 with the
redirect of step 2, and `OAuth2LoginAuthenticationFilter` takes the code in
step 5, does the exchange of step 6, and starts the session. A new concern,
such as checking an API token, is one more filter in the chain; the
controllers do not change.

A cookie has a price. The browser sends it by itself, in some cases also
with a request started by another site, so write requests must also prove
they come from the application's own pages: CSRF protection. Spring
Security has it; it gets configured in the skeleton.

Who may do what is decided after sign-in: a short list of allowed e-mail
addresses, each with a role. `PARENT` is me. `STUDENT` comes later, when
the application has proved useful. `ASSISTANT` is the AI, which does not
sign in with Google at all: it calls the API with a token of its own.

## A name and a certificate

Google is strict about where it sends the browser back in step 4. The
[redirect address](https://support.google.com/cloud/answer/15549257) must
use https and a host name, not a bare IP address; only `localhost` is
exempt. A server on the home network therefore needs a real name and a
certificate that a phone trusts without any setup.

The name is a subdomain of my own domain, published in public DNS but
pointing to the server's address on the home network: outside the home it
leads nowhere. The certificate comes from
[Let's Encrypt](https://letsencrypt.org/) through the
[DNS-01 challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge):
I prove that I control the domain by creating a TXT record through my DNS
provider's API, so Let's Encrypt never needs to reach the server itself.

During development the `localhost` exemption does the job. The application
runs on my own machine, and the Vite development server forwards the
backend's paths, so the browser sees one address and the session cookie
belongs to it:

```ts
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': 'http://localhost:8080',
      '/oauth2': 'http://localhost:8080',
      '/login': 'http://localhost:8080',
    },
  },
});
```

## The sync stays outside

Reading the portal needs a real browser (the first post explains why), and
a browser is heavy: Chromium and the system libraries it needs. Putting
[Playwright](https://playwright.dev/) for Java inside the backend would
carry that weight into every build of the API image. So the sync is its
own container, built on Microsoft's
[Playwright MCP](https://github.com/microsoft/playwright-mcp) image from the
first post, and it writes the lesson entries through the same API as
everyone else.

The next post is the database: SQLite would carry the load, so why
PostgreSQL.
