# 25 · AI Evaluation and Regression Testing

**Status:** Proposed design · **Category:** Engineering · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![AI Evaluation and Regression Testing](25-ai-evaluation-and-regression-testing.png)](25-ai-evaluation-and-regression-testing.png)

Files: [editable source](25-ai-evaluation-and-regression-testing.drawio) · [SVG](25-ai-evaluation-and-regression-testing.svg) · [PNG](25-ai-evaluation-and-regression-testing.png) · [LinkedIn 4:5 version](../linkedin/25-ai-evaluation-and-regression-testing-linkedin.png) ([source](../linkedin/25-ai-evaluation-and-regression-testing-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-007](../tickets.md#ai-007) |
| Ticket track | AI infrastructure and LLMOps |

## Business problem

Without a labelled test set, nobody can tell whether a change made answers better, worse or less safe.

## Components

- Labelled set: permitted, denied, unanswerable
- Harness running two personas
- Scorers: retrieval, citations, refusals, latency, cost
- Comparison with baseline
- Gate decision

## Numbered flow

1. Load the versioned labelled set.
2. Run each question as engineer and contractor.
3. Score five dimensions.
4. Compare candidate with baseline.
5. Pass to review or block.

## Identity checks

- Denied questions must leak nothing.

## Trade-off

A larger set catches more but runs longer; the proposed sizes are starting points.

## Failure scenario

Model quality regression (AI-007).

## Troubleshooting steps

1. Compare per-question results.
2. Check whether the set leaked into prompts.
3. Re-run baseline to rule out drift.

## Proposed validation

All results show "not run". No numbers are claimed.

## Related tickets

- [AI-007](../tickets.md#ai-007): Model quality regression

## Three perspectives

- **AI engineer:** Keep the set versioned with the bundle and out of prompt examples.
- **AI consultant:** Quality claims become evidence-based. Ask what failure rate is acceptable.
- **AI architect:** The gate feeds the pipeline (24) and the governance record (20).

<details>
<summary>Five interview questions</summary>

1. Why test denied and unanswerable questions?
2. What makes a good refusal?
3. How do you avoid test leakage?
4. Which metric blocks a release?
5. How do you include cost?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
