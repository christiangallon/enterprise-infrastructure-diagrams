# 13 · Idempotency and Safe Retries

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** If a client retries the same payment, do we record it once, and do we refuse a reused key with different content?

[![Idempotency and Safe Retries](13-idempotency-and-safe-retries.png)](13-idempotency-and-safe-retries.png)

Files: [editable source](13-idempotency-and-safe-retries.drawio) · [SVG](13-idempotency-and-safe-retries.svg) · [PNG](13-idempotency-and-safe-retries.png) · [LinkedIn 1080 × 1350](../linkedin/13-idempotency-and-safe-retries-linkedin.png)

## Business impact

Mobile clients retry when networks drop. Without idempotency a retry can charge a customer twice; with a silently accepted conflicting key, the second request vanishes.

## Components

| Component | Role in this view |
|---|---|
| First request | key k-7f3a, 12500 USD |
| API | looks up key + request hash |
| INSERT | UNIQUE (idempotency_key) |
| 201 Created | one row |
| Identical retry | same key, same body |
| Key exists, hash matches | return stored result |
| Same response | still one row |
| Conflicting reuse | same key, 9900 USD |
| Key exists, hash differs |  |
| 409 or 422 | no second row |

## Numbered flow

1. The first request carries idempotency key k-7f3a (fictional) and 12,500 USD.
2. The API looks up the key and stores a hash of the request.
3. The INSERT relies on a unique constraint on the idempotency key.
4. The client gets 201 and one row exists.
5. An identical retry finds the key with a matching hash and returns the stored response; still one row.
6. A request reusing the key with a different amount finds a mismatched hash.
7. The API rejects it (409 or 422) and writes nothing.

## Failure symptom and next observation

- **Failure symptom:** Two identical transactions appear after a client timeout.
- **Next diagnostic observation:** Look for the idempotency key on both rows. Two rows with the same key means the constraint is missing; different keys means the client generated a new key on retry.

## Proposed validation

Proposed: send the same request twice and a conflicting request once, then count rows by key. Part of DEV-013's acceptance check; not run.

## Rollback condition

If a release removes or changes the unique constraint, stop it; the constraint must exist before the code that relies on it.

## Design trade-off

Storing request hashes and responses costs storage and a lookup per write. The design keeps them for a bounded period rather than forever.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-013 | Application cannot connect to PostgreSQL |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: row count per idempotency key after a retry. |
| **Consultant:** impact, cost or continuity | Duplicate charges are among the costliest fintech errors in refunds, support and trust. |
| **Architect:** alternative and deciding constraint | An alternative is deduplication in a message queue before the API. It removes duplicates upstream but the queue's window is limited. Whether all writes pass through one queue decides. |

<details>
<summary>Five interview questions</summary>

1. Why compare a request hash, not just the key?
2. Why rely on a database constraint rather than application logic alone?
3. How long should idempotency keys be kept?
4. What status code fits a conflicting key reuse, and why?
5. How would you test idempotency under concurrent retries?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
