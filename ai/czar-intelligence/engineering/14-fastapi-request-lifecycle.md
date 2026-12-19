# 14 · FastAPI Request Lifecycle

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![FastAPI Request Lifecycle](14-fastapi-request-lifecycle.png)](14-fastapi-request-lifecycle.png)

Files: [editable source](14-fastapi-request-lifecycle.drawio) · [SVG](14-fastapi-request-lifecycle.svg) · [PNG](14-fastapi-request-lifecycle.png) · [LinkedIn 4:5 version](../linkedin/14-fastapi-request-lifecycle-linkedin.png) ([source](../linkedin/14-fastapi-request-lifecycle-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-005](../tickets.md#ai-005), [AI-018](../tickets.md#ai-018) |
| Ticket track | AI application engineering |

## Business problem

The API is where every check is enforced. Each step needs a clear failure response.

## Components

- chat-ui
- FastAPI route and middleware
- Token check (JWKS)
- Policy
- Retrieval (2 s timeout)
- Model (20 s timeout)
- Audit and metrics

## Numbered flow

1. POST /v1/ask with a token.
2. Schema and size checks; 422 on bad input.
3. Token verified; 401 if invalid.
4. Rate limit; 429 with Retry-After.
5. Policy decision; 403 if not allowed.
6. Retrieval; 503 on timeout.
7. Generation; 504 on timeout with sources only.
8. Citation validation, response, audit event.

## Identity checks

- JWKS keys cached; issuer, audience, expiry checked.
- Policy service decides role and data class.

## Trade-off

Strict timeouts return partial results sooner but give fewer full answers under load.

## Failure scenario

Slow AI response times (AI-005); a retried request creates duplicate ticket drafts (AI-018).

## Troubleshooting steps

1. Split p95 by span using the audit event.
2. Check Idempotency-Key handling for draft calls.
3. Confirm retries return the first draft.

## Proposed validation

Send the same draft request twice with one key; only one draft must exist. Proposed, not run.

## Related tickets

- [AI-005](../tickets.md#ai-005): Slow AI response times
- [AI-018](../tickets.md#ai-018): A retried request creates duplicate ticket drafts

## Three perspectives

- **AI engineer:** Make every error carry the request ID and stop at its step.
- **AI consultant:** Predictable errors reduce support load. Ask what latency engineers will accept.
- **AI architect:** The response contract stays the same across lab and enterprise.

<details>
<summary>Five interview questions</summary>

1. What does each status code mean here?
2. Why idempotency keys?
3. How do you find which step is slow?
4. Why no prompt text in the audit event?
5. What happens on a model timeout?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
