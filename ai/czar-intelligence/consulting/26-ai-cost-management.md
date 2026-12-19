# 26 · AI Cost Management

**Status:** Proposed design · **Category:** Consulting · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![AI Cost Management](26-ai-cost-management.png)](26-ai-cost-management.png)

Files: [editable source](26-ai-cost-management.drawio) · [SVG](26-ai-cost-management.svg) · [PNG](26-ai-cost-management.png) · [LinkedIn 4:5 version](../linkedin/26-ai-cost-management-linkedin.png) ([source](../linkedin/26-ai-cost-management-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-003](../tickets.md#ai-003) |
| Ticket track | AI infrastructure and LLMOps |

## Business problem

AI costs grow with usage and are hard to attribute. Teams need budgets, and estimates must not be presented as actual spend.

## Components

- Usage drivers
- Cost model formula
- Cost tags
- Team budgets
- Alerts
- Showback report

## Numbered flow

1. Measure volume, tokens, embeddings and hours.
2. Apply the cost formula with prices at review time.
3. Allocate by tags.
4. Compare with team budgets.
5. Alert at 80%; owner decides at 100%.
6. Report estimate versus measured monthly.

## Identity checks

- Only budget owners can approve more budget or route changes.

## Trade-off

Throttling at budget protects money but can reduce answer quality; the owner decides.

## Failure scenario

Excessive AI inference costs (AI-003).

## Troubleshooting steps

1. Find the tag with the jump.
2. Check embedding volume versus questions.
3. Switch to incremental embedding by text hash (12).

## Proposed validation

Lab token counts are measured; money remains an estimate. No costs are stated.

## Related tickets

- [AI-003](../tickets.md#ai-003): Excessive AI inference costs

## Three perspectives

- **AI engineer:** Emit token counts per request and per tag.
- **AI consultant:** Teams see what they use. Ask who owns each budget.
- **AI architect:** Budget state feeds routing (27).

<details>
<summary>Five interview questions</summary>

1. What drives AI cost?
2. Why separate estimate and measured?
3. How do tags work?
4. What happens at 100% budget?
5. How would you cut embedding cost?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
