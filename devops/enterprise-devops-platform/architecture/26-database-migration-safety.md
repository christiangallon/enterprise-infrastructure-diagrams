# 26 · Database Migration Safety

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** If a release changed the schema, can we still go back, or must we repair forward?

[![Database Migration Safety](26-database-migration-safety.png)](26-database-migration-safety.png)

Files: [editable source](26-database-migration-safety.drawio) · [SVG](26-database-migration-safety.svg) · [PNG](26-database-migration-safety.png) · [LinkedIn 1080 × 1350](../linkedin/26-database-migration-safety-linkedin.png)

## Business impact

A failed migration can lose transaction rows or leave the API unable to read them. Rolling the app back without checking compatibility can make it worse.

## Components

| Component | Role in this view |
|---|---|
| App v1 + schema 7 | running |
| Migration 8 | expand: add column, nullable |
| App v2 | reads 7 and 8 |
| Row-preservation check | counts + checksums |
| Contract later | drop old column next release |
| Migration fails midway | DEV-024 |
| v1 compatible with 8? |  |
| App-only rollback | safe: DEV-025 |
| Forward repair | human review |

## Numbered flow

1. App v1 runs on schema 7.
2. Migration 8 expands the schema: add a nullable column, never drop in the same release.
3. App v2 reads both shapes.
4. A row-preservation check compares counts and checksums before and after.
5. The old column is dropped only in a later release (contract step).
6. If the migration fails midway (DEV-024), decide whether v1 can still read the schema.
7. If yes, an app-only rollback is safe (DEV-025).
8. If not, a forward repair is needed with human review.

## Failure symptom and next observation

- **Failure symptom:** The release stops during migration; the API returns errors on some transactions.
- **Next diagnostic observation:** Read the schema version table and compare row counts with the pre-migration snapshot.

## Proposed validation

Proposed: in Docker Compose, run the migration against synthetic rows, interrupt it, and check counts and v1 compatibility. Not run.

## Rollback condition

Roll back the application only when the previous version is known to work with the current schema; otherwise stop and repair forward.

## Design trade-off

Expand-and-contract takes two releases for one schema change, but makes every step reversible at the application level.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-024 | Database migration fails during release |
| DEV-025 | Emergency production rollback is required |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: schema version, row counts and checksums before and after. |
| **Consultant:** impact, cost or continuity | Protecting transaction rows is non-negotiable; a slower, two-step change costs far less than lost data. |
| **Architect:** alternative and deciding constraint | An alternative is down-migrations for every change. They look reversible but often lose data on the way down. Whether a migration destroys information decides. |

<details>
<summary>Five interview questions</summary>

1. What is expand-and-contract?
2. Why is an app-only rollback sometimes unsafe?
3. How would you prove no rows were lost?
4. When must a human review a forward repair?
5. Why avoid destructive down-migrations?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
