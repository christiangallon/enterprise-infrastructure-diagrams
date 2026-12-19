# 20 · Safe Rolling Updates

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** During a rolling update, is there always a ready pod serving transactions?

[![Safe Rolling Updates](20-safe-rolling-updates.png)](20-safe-rolling-updates.png)

Files: [editable source](20-safe-rolling-updates.drawio) · [SVG](20-safe-rolling-updates.svg) · [PNG](20-safe-rolling-updates.png) · [LinkedIn 1080 × 1350](../linkedin/20-safe-rolling-updates-linkedin.png)

## Business impact

A release that drops requests during replacement is downtime in disguise (DEV-017). For a transaction API, dropped requests become retries, and retries depend on idempotency (view 13).

## Components

| Component | Role in this view |
|---|---|
| 3 old pods | ready, serving |
| Surge +1 new pod | maxSurge 1, maxUnavailable 0 |
| New pod ready? | readiness probe |
| Drain one old pod | removed from endpoints, then stopped |
| 3 new pods | endpoints never empty |
| Never ready | rollout pauses, old pods keep serving |
| Dropped requests | no preStop delay |
| Roll back revision | after deadline |

## Numbered flow

1. Three old pods are ready and serving.
2. The rollout adds one new pod (maxSurge 1) and removes none until it is ready (maxUnavailable 0).
3. The new pod must pass its readiness probe.
4. One old pod is removed from endpoints, drains in-flight requests, then stops.
5. The cycle repeats until three new pods serve; endpoints are never empty.
6. If the new pod never becomes ready, the rollout pauses and old pods keep serving.
7. Stopping a pod without a drain delay drops in-flight requests.
8. After the progress deadline, roll back to the previous revision.

## Failure symptom and next observation

- **Failure symptom:** A burst of errors appears every time a release rolls out.
- **Next diagnostic observation:** Plot ready endpoints against time during the rollout. A dip to zero or below the old count shows where capacity was lost.

## Proposed validation

Proposed: run a continuous synthetic request loop through a repeated rolling update and count failures (DEV-017's acceptance check). Not run.

## Rollback condition

If error rate rises during a rollout, pause it and undo to the previous revision.

## Design trade-off

Surge-first updates need spare capacity for an extra pod; maxUnavailable 0 makes rollouts slower. The design accepts both for a transaction API.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-017 | A deployment causes downtime |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: ready endpoint count during the rollout and failed requests from the request loop. |
| **Consultant:** impact, cost or continuity | Zero-downtime releases let the team release more often without customer-visible impact. |
| **Architect:** alternative and deciding constraint | An alternative is blue-green (view 06), switching all traffic at once. Instant rollback, double capacity during the switch. Release frequency and capacity budget decide. |

<details>
<summary>Five interview questions</summary>

1. What do maxSurge and maxUnavailable control?
2. Why is a preStop drain needed?
3. What happens when the new pod never becomes ready?
4. How would you prove zero downtime?
5. When would blue-green be preferable to rolling updates?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
