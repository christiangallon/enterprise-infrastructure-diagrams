# 20 · Cost Governance

**Status:** Proposed design · **Category:** Consulting · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Who sees a budget breach for the development environment, and can they tell which resources caused it?

[![Cost Governance](20-cost-governance.png)](20-cost-governance.png)

Files: [editable source](20-cost-governance.drawio) · [SVG](20-cost-governance.svg) · [PNG](20-cost-governance.png) · [LinkedIn 1080 × 1350](../linkedin/20-cost-governance-linkedin.png)

> **Note:** Lab 04 · Monitoring & Cost Control.

## Business impact

Czar's leadership wants spending under control during the migration. A development environment that quietly exceeds its budget (AZ-021) erodes trust in the cloud programme.

## Components

| Component | Role in this view |
|---|---|
| Required tags | env, owner, cost-center |
| Cost export | daily, by tag |
| Budget: dev | thresholds 50/80/100% (illustrative) |
| Owner review | named in the owner tag |
| Decision | resize, stop, accept |
| Untagged resource | cost unattributed |
| Budget exceeded | AZ-021 |
| Operational metrics | CPU, requests: not billing |
| Join by tag | usage vs spend |

## Numbered flow

1. Policy requires environment, owner and cost-center tags.
2. A daily cost export groups spend by tag.
3. The development budget notifies at illustrative thresholds of 50, 80 and 100%.
4. The owner named in the tag reviews the breach.
5. They decide to resize, stop or accept the cost.
6. Untagged resources make cost unattributable.
7. When the budget is exceeded, compare billing with operational metrics by tag.
8. Operational metrics show usage; billing exports show spend. They answer different questions.

## Failure symptom and next observation

- **Failure symptom:** The development subscription exceeds its monthly budget and nobody knows why.
- **Next diagnostic observation:** Group the cost export by resource and tag for the days spend rose; the largest untagged or newly tagged item is the first suspect.

## Proposed validation

Proposed: a budget at a low test amount with a test notification to the owner group. Planned exercise AZ-021; not run.

## Rollback condition

If a cost action (shutting down a resource) breaks a test environment, restart it and record the decision; budgets themselves change nothing.

## Design trade-off

Strict tag policy blocks some deployments until tags are right, which annoys teams but makes every cost attributable.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-021 | Development environment exceeds its monthly budget |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: cost export grouped by tag for the breach period. |
| **Consultant:** impact, cost or continuity | Attributable spend lets the business decide, instead of discovering overruns at month end. |
| **Architect:** alternative and deciding constraint | An alternative is budget-triggered automation that stops development resources. Hard cap, but can interrupt work. Whether development work can tolerate interruptions decides. |

<details>
<summary>Five interview questions</summary>

1. Why do tags come before budgets?
2. Why does a budget not stop spending?
3. How do operational metrics differ from billing data?
4. Who should receive a development budget alert?
5. When would automatic shutdown be acceptable?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
