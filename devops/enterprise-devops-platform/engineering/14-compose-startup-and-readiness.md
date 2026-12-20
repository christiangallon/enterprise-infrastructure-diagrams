# 14 · Compose Startup and Readiness

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** When the stack starts, is the API ready to accept a transaction, or only running?

[![Compose Startup and Readiness](14-compose-startup-and-readiness.png)](14-compose-startup-and-readiness.png)

Files: [editable source](14-compose-startup-and-readiness.drawio) · [SVG](14-compose-startup-and-readiness.svg) · [PNG](14-compose-startup-and-readiness.png) · [LinkedIn 1080 × 1350](../linkedin/14-compose-startup-and-readiness-linkedin.png)

## Business impact

A stack that reports 'up' while the API cannot reach the database wastes debugging time and, in a release, lets a broken build through.

## Components

| Component | Role in this view |
|---|---|
| postgres | healthcheck: pg_isready |
| migrate (one-shot) | exits 0 when done |
| api | depends_on: migrate completed |
| /healthz | process alive |
| /readyz | DB reachable, schema version |
| Smoke transaction | write + read back |
| Migration fails | api never starts |
| Not ready | wrong password or schema |
| Read readiness reason | no secrets in output |
| Fix config, restart api |  |

## Numbered flow

1. PostgreSQL starts; its healthcheck is pg_isready.
2. A one-shot migration container runs and exits 0.
3. The API starts only after the migration completes.
4. /healthz reports that the process is alive.
5. /readyz checks the database connection and the expected schema version.
6. A smoke test writes one synthetic transaction and reads it back.
7. A failed migration keeps the API from starting.
8. A wrong password or schema keeps /readyz failing; the reason is logged without the secret.

## Failure symptom and next observation

- **Failure symptom:** docker compose ps shows the API as running, but transactions fail.
- **Next diagnostic observation:** Call /readyz. A failing readiness reason (connection refused, auth failed, schema mismatch) names the dependency.

## Proposed validation

Proposed: start the stack with a deliberately wrong password fixture and confirm /healthz passes while /readyz fails, then fix and run the smoke transaction. Not run.

## Rollback condition

If a migration fails, stop the API from starting and restore the previous image and schema version together.

## Design trade-off

A strict readiness check delays startup and can flap if the database is slow, but a lax one lets broken builds pass. The design keeps readiness strict and liveness simple.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-013 | Application cannot connect to PostgreSQL |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: /healthz and /readyz responses side by side, plus the migration container's exit code. |
| **Consultant:** impact, cost or continuity | Clear readiness reduces false 'green' signals, which protects every downstream gate. |
| **Architect:** alternative and deciding constraint | An alternative is running migrations inside the API at startup. Simpler, but multiple replicas race on the schema. Running more than one replica decides. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between liveness and readiness?
2. Why run migrations as a separate one-shot step?
3. Why is a smoke transaction stronger than /readyz?
4. What should a readiness failure log, and what must it not log?
5. How does this map to Kubernetes probes?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
