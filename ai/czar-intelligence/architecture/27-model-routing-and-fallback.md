# 27 · Model Routing and Fallback

**Status:** Proposed design · **Category:** Architecture · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![Model Routing and Fallback](27-model-routing-and-fallback.png)](27-model-routing-and-fallback.png)

Files: [editable source](27-model-routing-and-fallback.drawio) · [SVG](27-model-routing-and-fallback.svg) · [PNG](27-model-routing-and-fallback.png) · [LinkedIn 4:5 version](../linkedin/27-model-routing-and-fallback-linkedin.png) ([source](../linkedin/27-model-routing-and-fallback-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-013](../tickets.md#ai-013), [AI-032](../tickets.md#ai-032) |
| Ticket track | Enterprise AI architecture |

## Business problem

Models fail, slow down or get replaced. Routing must never break data policy while doing so.

## Components

- Request classification
- Data policy filter
- Capability match
- Latency and budget
- Primary model
- Fallback decision
- Retrieval-only mode
- Safe stop

## Numbered flow

1. Classify the request.
2. Keep only models approved for the class.
3. Match capability.
4. Choose by latency and budget.
5. On failure, use an approved fallback, retrieval-only, or a safe stop.
6. Validate the answer whichever model produced it.

## Identity checks

- Data policy is a hard rule; every route decision is logged.

## Trade-off

Strict policy means confidential questions may get retrieval-only answers during an outage.

## Failure scenario

AI model migration (AI-013); design retrieval-only service during a provider outage (AI-032).

## Troubleshooting steps

1. Check the route log reason.
2. Confirm the fallback's approval for the class.
3. Verify retrieval-only still filters.

## Proposed validation

Simulate a provider outage; confidential questions must return retrieval-only. Proposed, not run.

## Related tickets

- [AI-013](../tickets.md#ai-013): AI model migration
- [AI-032](../tickets.md#ai-032): Design retrieval-only service during a provider outage

## Three perspectives

- **AI engineer:** Implement routing as a pure function of class, capability, latency and budget.
- **AI consultant:** Outages degrade gracefully. Ask what users should see in retrieval-only mode.
- **AI architect:** Routing reads the inventory (20) and is the same in lab and enterprise.

<details>
<summary>Five interview questions</summary>

1. Why is data policy checked first?
2. What is retrieval-only mode?
3. When is a safe stop correct?
4. How would you migrate models?
5. What does the route log record?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
