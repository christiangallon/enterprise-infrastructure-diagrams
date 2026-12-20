# 10 · Cost Optimization Architecture

**Status:** Proposed design · **Category:** Consulting · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which cost lever fits each cost area, and who owns the monthly review?

[![Cost Optimization Architecture](10-cost-optimization-architecture.png)](10-cost-optimization-architecture.png)

Files: [editable source](10-cost-optimization-architecture.drawio) · [SVG](10-cost-optimization-architecture.svg) · [PNG](10-cost-optimization-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/10-cost-optimization-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

In this illustrative example the monthly bill is $48.0k and growing faster than orders. Leadership wants to know where the money goes and what can be cut without hurting reliability. Without owners and a regular loop, savings made once drift back within a few quarters.

## Components

| Component | Role in this view |
|---|---|
| Compute | Savings Plan for the baseline · right-size · Graviton |
| Database + networking | reserved writer · I/O-Optimized · VPC endpoints |
| Storage + non-prod | tiering, lifecycle rules · stop dev at night |
| Inform | Cost Explorer, CUR in Athena, allocation tags |
| Optimize | Compute Optimizer, Trusted Advisor, commitments |
| Operate | Budgets, anomaly detection, monthly owner review |

## Numbered flow

1. Compute ($18.0k): a Compute Savings Plan for the baseline, right-sizing with Compute Optimizer and Graviton.
2. Database ($11.0k): a reserved instance for the writer, Aurora I/O-Optimized when I/O is over 25% of the bill, fewer readers off-peak.
3. Networking ($7.0k): gateway endpoints for S3 and DynamoDB, interface endpoints for ECR, downloads through CloudFront.
4. Storage ($5.0k): S3 Intelligent-Tiering, lifecycle rules to Glacier, deleting unattached EBS volumes and old snapshots.
5. Non-production ($5.0k): stop dev and staging nights and weekends, Fargate Spot, Aurora Serverless v2.
6. Observability ($2.0k): 30-day log retention then S3, no debug logs in prod.
7. Together the example levers take the bill to $32.5k a month (−32%) and commitment coverage from 35% to 80%.
8. The FinOps loop keeps it there: inform (Cost Explorer, CUR in Athena, tags), optimize (Compute Optimizer, Trusted Advisor, Savings Plans) and operate (Budgets, Anomaly Detection, monthly owner review).

## Failure symptom and next observation

- **Failure symptom:** The monthly bill rises with no matching change in traffic.
- **Next diagnostic observation:** Break cost down by service and tag; NAT data processing and idle instances are the usual first suspects (TKT-023).

Failure scenario: Tags are missing on a third of resources, so the per-team view shows a large 'untagged' bucket and nobody owns it. A tag policy and an SCP that denies creating untagged resources fix the source.

Diagnostic order:

1. Use Cost Explorer grouped by service and usage type to find the line that grew.
2. Query the CUR in Athena for the top resource IDs behind that line.
3. Check Savings Plan utilization and coverage reports for unused commitment.
4. Review Cost Anomaly Detection history for the date the spend changed.

## Proposed validation

Proposed: before committing, model the Savings Plan from 3 months of CUR data and check coverage weekly afterwards. All dollar figures in the diagram are illustrative, not measured savings.

## Rollback condition

If a savings change (smaller instances, fewer NAT gateways) causes errors or reduces resilience, restore the previous size and record why.

## Design trade-off

Savings Plans give the largest discount but lock in spend for a year; committing above the real baseline wastes money if usage falls. The design commits to the steady baseline only and covers peaks on demand or with Spot.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-023 | NAT gateway data processing spike (Networking cost) |
| TKT-026 | Unexpected monthly spend increase (AWS billing) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Each month, spend per team (from cost allocation tags) is compared with budget, and any saving claimed is checked against the Cost and Usage Report. |
| **Consultant:** impact, cost or continuity | Without owners and a regular loop, savings made once drift back within a few quarters. The savings case for leadership, ordered by effort and risk, and who owns each team's bill. |
| **Architect:** alternative and deciding constraint | Current decision: Match one lever to each cost area, commit only to the steady baseline, and run an inform-optimize-operate loop every month. Alternative: Budgets and tagging only, with no commitments, as the Terraform's budgets module provides. No lock-in risk; a steady, predictable baseline over several months is what justifies Savings Plans. |

<details>
<summary>Five interview questions</summary>

1. When would you choose a Savings Plan over a reserved instance?
2. Why do NAT gateways often cost more than expected?
3. How do you make teams own their cloud spend?
4. What is a safe level of commitment coverage?
5. How would you show leadership that a saving actually happened?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
