# Featured walkthrough · DEV-006: a release that passes health checks but returns the wrong amount

**Status:** Proposed design · **Category:** Featured · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Should this candidate be promoted when both releases pass /healthz?

[![Featured walkthrough: DEV-006](featured-dev-006-release-correctness.png)](featured-dev-006-release-correctness.png)

Files: [editable source](featured-dev-006-release-correctness.drawio) · [SVG](featured-dev-006-release-correctness.svg) · [PNG](featured-dev-006-release-correctness.png)

## Business impact

In this synthetic exercise, a release of the Czar Financial Transaction API returns one tenth of the submitted amount while every health check is green. Customers could see incorrect balances. The walkthrough shows how the team identifies the exact build, limits exposure, protects data and prevents recurrence.

## Components

| Component | Role in this view |
|---|---|
| /healthz | 200 OK |
| POST 12500 USD | illustrative |
| GET returns 12500 | retry: one record |
| GET returns 1250 | HTTP 200 |
| Enough samples? | minimum met |
| Read-back matches? |  |
| Stop promotion | even with HTTP 200 |
| Insufficient samples | hold, collect more |
| Schema compatible? |  |
| Return to last compatible digest | DEV-025 |
| Schema conflict | human review: DEV-024 |

## Numbered flow

1. Control and candidate both return 200 from /healthz.
2. A fictional transaction of 12,500 minor units in USD is submitted to each (illustrative numbers).
3. The control returns 12,500 on read-back; repeating the request with the same idempotency key leaves one record.
4. The candidate returns 1,250 with HTTP 200.
5. Before deciding, check that the synthetic sample meets the minimum; if not, hold and collect more.
6. With enough samples, a read-back mismatch stops promotion even though every status is 200.
7. Then check schema compatibility: if the last compatible digest can read the current schema, return to it (DEV-025).
8. If the candidate changed the schema incompatibly, stop for human review and forward repair (DEV-024).

## Failure symptom and next observation

- **Failure symptom:** Candidate health checks pass; read-back returns 1,250 for a 12,500 submission.
- **Next diagnostic observation:** Compare read-back for the same synthetic transaction on control and candidate, then identify the candidate's digest from the release manifest.

## Proposed validation

Proposed: in the Windows Python simulator, run the control and the faulty candidate side by side and confirm the gate stops promotion on the first valid mismatch. The simulator is a proposed implementation; nothing was run.

## Rollback condition

Return to the last compatible digest only when schema compatibility is confirmed; otherwise escalate to human review.

## Design trade-off

Running correctness checks before promotion adds time to every release; it is the only gate that catches this class of defect.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-006 | A bad release reaches simulated production |
| DEV-025 | Emergency production rollback is required |
| DEV-024 | Database migration fails during release |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: submitted versus retrieved amount and the record count after an idempotent retry, per release. |
| **Consultant:** impact, cost or continuity | Stopping a wrong release before customers see it protects trust and avoids remediation and reporting work. |
| **Architect:** alternative and deciding constraint | An alternative is promoting on health and error rate alone and reconciling afterwards. Faster releases, but wrong amounts reach customers first. Tolerance for customer-visible errors decides; for a transaction API it is zero. |

## Evidence boundary

All numbers are illustrative. The control, candidate and transactions are synthetic; no customer, release or deployment exists. The traffic split is modelled by a local test harness, not a router.

<details>
<summary>Five interview questions</summary>

1. Why is HTTP 200 not enough to promote?
2. Why require a minimum sample before deciding?
3. What does an idempotent retry add to this check?
4. When is returning to the previous digest unsafe?
5. How would you stop DEV-006 from happening again?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
