# 25 · Budget and Spend Alerts

**Status:** Proposed design · **Category:** Consulting · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Who is told when spend crosses a threshold, and does anything stop the spending?

[![Budget and Spend Alerts](25-budget-and-spend-alerts.png)](25-budget-and-spend-alerts.png)

Files: [editable source](25-budget-and-spend-alerts.drawio) · [SVG](25-budget-and-spend-alerts.svg) · [PNG](25-budget-and-spend-alerts.png) · [LinkedIn 1080 × 1350](../linkedin/25-budget-and-spend-alerts-linkedin.png)

## Business impact

A cost spike in a fictional fintech's AWS bill is first a finance problem, then a credibility problem with leadership. An alert nobody receives gives the impression of control without any.

## Components

| Component | Role in this view |
|---|---|
| AWS Budgets | monthly cost budget per env |
| Thresholds | actual 50/75/90/100% + forecast |
| Recipients | team email list and SNS topic |
| Cost owner review | what drove it? |
| Decide action | change, accept, or escalate |
| No recipients set | alert fires, nobody receives it |
| Spending continues | budgets do not stop resources |
| Check subscribers | and the last notification time |
| Add team recipients | reviewed Terraform change |

## Numbered flow

1. Each environment has a monthly cost budget (example limits in the repository are labelled illustrative).
2. Notifications fire at 50, 75, 90 and 100% of actual spend, and on forecast.
3. They go to a team email list and, optionally, an SNS topic.
4. The cost owner reviews what drove the spend.
5. The owner decides to change resources, accept the cost, or escalate.
6. If no recipients are configured, the alert fires and nobody receives it.
7. Meanwhile resources keep running: a budget never stops spending.
8. Check the subscribers and the last notification time, then add team recipients through Terraform.

## Failure symptom and next observation

- **Failure symptom:** Spend crossed a threshold and nobody heard about it.
- **Next diagnostic observation:** Read the budget's notification subscribers. An empty list explains the silence; a populated list points to email filtering or SNS delivery.

## Proposed validation

Proposed: in a sandbox, set a low test budget and confirm the team list receives the notification. The repository's example variables leave recipient lists empty on purpose and keep enable_budgets off.

## Rollback condition

If a new alert routes to a personal address, revert to a team list; alerts must survive staff changes.

## Design trade-off

Alerts are safe because they never interrupt service. Automatic budget actions can stop resources, but stopping a production portal to save money is rarely acceptable, so the design keeps actions manual (ADR-0011 in the project repository).

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-026 | Unexpected monthly spend increase (AWS billing) |
| TKT-027 | Budget alert not received (AWS Budgets) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the budget's subscriber list and notification history. |
| **Consultant:** impact, cost or continuity | Reliable alerts let the business react within days, not at month-end, without risking the portal's availability. |
| **Architect:** alternative and deciding constraint | An alternative is budget actions that apply a deny policy at 100%. They cap spend in sandboxes, but would block production changes during an incident. Whether the account hosts production is the constraint that decides. |

<details>
<summary>Five interview questions</summary>

1. Why is a budget alert not a spending limit?
2. What is the difference between actual and forecasted thresholds?
3. Why send alerts to a team list instead of a person?
4. When would budget actions be acceptable?
5. How would you explain an unexpected spend increase to leadership?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
