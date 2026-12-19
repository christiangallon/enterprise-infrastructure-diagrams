# 24 · Structured Logs and Evidence

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we follow one request ID from the API to the place we search logs, and see where it was lost?

[![Structured Logs and Evidence](24-structured-logs-and-evidence.png)](24-structured-logs-and-evidence.png)

Files: [editable source](24-structured-logs-and-evidence.drawio) · [SVG](24-structured-logs-and-evidence.svg) · [PNG](24-structured-logs-and-evidence.png) · [LinkedIn 1080 × 1350](../linkedin/24-structured-logs-and-evidence-linkedin.png)

## Business impact

During DEV-006 the team must show which requests the bad release served. If logs stop arriving (DEV-023) or lack timestamps, that evidence does not exist.

## Components

| Component | Role in this view |
|---|---|
| Request | X-Request-ID r-91c4 (fictional) |
| API log line | JSON: ts, level, request_id, release |
| Collector | tails stdout |
| Log store | indexed by request_id |
| Query finds r-91c4 | evidence for the ticket |
| Missing timestamp | line cannot be ordered |
| Ingestion broken | collector stopped / wrong path |
| Never log bodies | amounts, accounts excluded |
| Heartbeat log | absence alerts |

## Numbered flow

1. Each request carries a request ID (fictional).
2. The API writes one JSON log line with timestamp, level, request ID and release version.
3. A collector tails container output.
4. Lines are shipped to a log store indexed by request ID.
5. A query by request ID returns the line as evidence.
6. A line with no timestamp cannot be ordered in a timeline.
7. A stopped collector or wrong path breaks ingestion silently.
8. Request bodies, amounts and account identifiers are never logged; a heartbeat line makes absence detectable.

## Failure symptom and next observation

- **Failure symptom:** Queries for recent request IDs return nothing.
- **Next diagnostic observation:** Check the heartbeat: if it stopped too, ingestion is broken; if it continues, the API is not logging those requests.

## Proposed validation

Proposed: send one synthetic request with a unique ID and retrieve it from the log store (DEV-023's acceptance check). Not run.

## Rollback condition

If a logging change starts emitting request bodies or secrets, revert it at once and purge the affected lines under the retention policy.

## Design trade-off

Structured JSON logs cost a little more to write and store than plain text but make request-ID search and timelines reliable.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-023 | Application logs stop reaching monitoring |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: one unique request ID found end to end, and the heartbeat's last arrival time. |
| **Consultant:** impact, cost or continuity | Reliable logs shorten incident timelines and provide audit evidence without exposing customer data. |
| **Architect:** alternative and deciding constraint | An alternative is distributed tracing with spans instead of log search. Richer timing, more setup. The number of services a request crosses decides. |

<details>
<summary>Five interview questions</summary>

1. Why carry a request ID across services?
2. Why is a missing timestamp a real problem?
3. How do you detect that logs stopped arriving?
4. What must never appear in a transaction API's logs?
5. When would tracing replace log search?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
