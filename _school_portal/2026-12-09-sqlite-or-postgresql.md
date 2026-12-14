---
title: "SQLite or PostgreSQL"
date: 2026-12-09 15:00:00 +0100
categories: [school-portal, database, architecture]
description: "Why PostgreSQL beat SQLite for a Java and Hibernate application despite single-household traffic: official dialect support, date queries, Flyway migrations, and Testcontainers."
---

*Design and planning for this project were done mostly with
[Claude](https://www.anthropic.com/claude) Opus 5.5 and Fable 5.2.*

After settling on [Java](https://dev.java/) and
[Spring Boot](https://spring.io/projects/spring-boot) in
[Choosing the Stack](/school-portal/2026/12/09/choosing-the-stack.html),
one choice still looked questionable:
[PostgreSQL](https://www.postgresql.org/) instead of
[SQLite](https://www.sqlite.org/).

On load alone, SQLite would handle this application with huge headroom.
One household, a few hundred rows a month, and only the backend API writes
to the database — SQLite's single-writer lock would never be felt. My
first dismissal of SQLite ("not a real database") was a weak argument.
Re-examining it against the actual stack surfaced the real reasons
PostgreSQL won.

## Five real reasons for PostgreSQL

### 1. First-class Hibernate support

[Hibernate](https://hibernate.org/orm/) is the Object-Relational Mapper
(ORM) used under [Spring Data JPA](https://spring.io/projects/spring-data-jpa) to map Java entities to database rows and
generate engine-specific SQL through a *Dialect*. PostgreSQL is a
first-class dialect maintained directly by the Hibernate team. SQLite is
supported only through a community-maintained dialect, where subtle type
and SQL-generation quirks tend to surface and pull attention away from the
application itself.

### 2. Native date types and calendar queries

SQLite has no native `date` or `timestamptz` column type — dates are
stored as ISO-8601 strings or integers. Yet the study journal consists
almost entirely of calendar questions: *"which weeks had no uploaded
photos at all?"* or *"which tasks were finished after their due date?"*.

PostgreSQL handles those queries directly in SQL with real `date` types,
`date_trunc('week', ...)`, and `generate_series(...)` — including weeks
that have zero matching rows:

```sql
WITH weeks AS (
    SELECT generate_series(
        date_trunc('week', CURRENT_DATE - INTERVAL '4 weeks'),
        date_trunc('week', CURRENT_DATE),
        INTERVAL '1 week'
    )::date AS week_start
)
SELECT w.week_start,
       COUNT(ev.id) AS photo_count
FROM weeks w
LEFT JOIN tasks t
  ON date_trunc('week', t.due_date)::date = w.week_start
LEFT JOIN evidence ev
  ON ev.task_id = t.id
GROUP BY w.week_start
ORDER BY w.week_start;
```

### 3. Clean Flyway migrations when the schema evolves

Early in a project, column types and constraints change frequently. In
PostgreSQL, changing a column type or adding a `NOT NULL` constraint is a
single `ALTER TABLE` statement inside a
[Flyway](https://www.red-gate.com/products/flyway/community/) migration:

```sql
ALTER TABLE tasks
    ALTER COLUMN due_date TYPE date USING due_date::date,
    ALTER COLUMN status SET NOT NULL;
```

SQLite's `ALTER TABLE` cannot modify an existing column's type or
constraints in place. Every such Flyway migration has to rebuild the table
by hand — creating a new table, copying every row across, dropping the old
table, and renaming the replacement while carefully keeping foreign keys
and indexes intact.

### 4. Integration tests against the real engine

With [Testcontainers](https://testcontainers.com/), the Java test suite
starts a disposable [Docker](https://www.docker.com/) container running
the real PostgreSQL engine, applies the real Flyway migrations, runs the
queries, and throws the container away on exit. Tests exercise the exact
same database, SQL dialect, and constraints as production rather than an
in-memory substitute.

### 5. Operational transferability

PostgreSQL is the standard database behind Java web services, so the
migration patterns, query idioms, and backup habits carry over cleanly to
other projects.

## SQLite vs. PostgreSQL in this stack

| Criterion | SQLite | PostgreSQL |
|---|---|---|
| Load headroom (one household) | More than enough | More than enough |
| Hibernate dialect | Community-maintained | First-class, built in |
| Date & weekly calendar queries | Strings/integers, manual date math | Native `date`, `date_trunc`, `generate_series` |
| Changing a column in Flyway | Manual table rebuild | Single `ALTER TABLE` |
| Integration tests | File or `:memory:` | Real engine via Testcontainers |
| Runtime cost | Embedded in app process | Separate container |
| Backup & major upgrades | File backup (careful with WAL) | [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html) + documented major-upgrade step |

## What PostgreSQL costs

Choosing PostgreSQL is not free, and the costs are worth stating plainly:

- **One more container:** little memory for a database this size, but
  still one more moving part to run and monitor.
- **Logical dumps instead of file copies:** backups run through `pg_dump`
  rather than copying a single file.
- **Major version upgrades:** moving across PostgreSQL major versions is a
  dedicated dump/restore or upgrade procedure, not a silent image tag
  bump. That procedure will be written down once when the first upgrade
  arrives.

For a small [Python](https://www.python.org/) script, SQLite would be the
right pick. For a Java and Hibernate application centred on a date-driven
journal, PostgreSQL earns its overhead.

## First code pattern lined up: Template Method in the sync scripts

Before the backend even starts, the first implementation step is the
[Playwright](https://playwright.dev/) portal sync container in
[Node.js](https://nodejs.org/). Its structure is the
**Template Method** pattern in its callback form, the way Spring's
`JdbcTemplate` uses it: the fixed steps live in one function, and the step
that varies is passed in instead of being overridden in a subclass.

Every script that talks to the portal shares the same invariant lifecycle:
open [Chromium](https://www.chromium.org/Home/) against the persistent
profile, verify whether the session is still valid, run the login flow if
it expired, execute the script's specific work, and close the browser
cleanly so cookies flush to disk. Only the middle step varies between
`homework.mjs` and any future portal script.

Instead of duplicating browser startup, session checks, and shutdown logic
across scripts, a shared runner fixes the order and accepts the variable
step as a callback:

```javascript
export async function runPortalTask(profileDir, work) {
  const context = await openBrowserContext(profileDir);

  try {
    const page = context.pages()[0] ?? (await context.newPage());

    if (!(await isSessionValid(page))) {
      await submitLoginForm(page);
    }

    // Variable step supplied by homework.mjs or any future script
    return await work(page);
  } finally {
    await context.close();
  }
}
```

The simpler alternative — copying login and cleanup boilerplate into every
script — looks quicker for one file, then drifts as soon as a second
script is added or the portal tweaks its login form. Putting the invariant
sequence in one template keeps every scraping script focused strictly on
parsing its own view.

With PostgreSQL settled for structured data, the next question was the
other half of persistence: where the exercise-book photos would live, and
how both database and photos would be backed up.
