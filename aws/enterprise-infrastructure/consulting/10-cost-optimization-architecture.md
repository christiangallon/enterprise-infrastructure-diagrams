# 10 · Cost Optimization Architecture

**Status:** Proposed design · **Category:** Consulting · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Cost Optimization Architecture](10-cost-optimization-architecture.png)](10-cost-optimization-architecture.png)

Files: [editable source](10-cost-optimization-architecture.drawio) · [SVG](10-cost-optimization-architecture.svg) · [PNG](10-cost-optimization-architecture.png) · [LinkedIn 4:5 version](../linkedin/10-cost-optimization-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Each month, spend per team (from cost allocation tags) is compared with budget, and any saving claimed is checked against the Cost and Usage Report. |
| **Business consequence** | Without owners and a regular loop, savings made once drift back within a few quarters. |
| **Architectural decision** | Match one lever to each cost area, commit only to the steady baseline, and run an inform-optimize-operate loop every month. |

## Business problem

In this illustrative example the monthly bill is $48.0k and growing faster than orders. Leadership wants to know where the money goes and what can be cut without hurting reliability.

## Walkthrough

1. Compute ($18.0k): a Compute Savings Plan for the baseline, right-sizing with Compute Optimizer and Graviton.
2. Database ($11.0k): a reserved instance for the writer, Aurora I/O-Optimized when I/O is over 25% of the bill, fewer readers off-peak.
3. Networking ($7.0k): gateway endpoints for S3 and DynamoDB, interface endpoints for ECR, downloads through CloudFront.
4. Storage ($5.0k): S3 Intelligent-Tiering, lifecycle rules to Glacier, deleting unattached EBS volumes and old snapshots.
5. Non-production ($5.0k): stop dev and staging nights and weekends, Fargate Spot, Aurora Serverless v2.
6. Observability ($2.0k): 30-day log retention then S3, no debug logs in prod.
7. Together the example levers take the bill to $32.5k a month (−32%) and commitment coverage from 35% to 80%.
8. The FinOps loop keeps it there: inform (Cost Explorer, CUR in Athena, tags), optimize (Compute Optimizer, Trusted Advisor, Savings Plans) and operate (Budgets, Anomaly Detection, monthly owner review).

## Design trade-off

Savings Plans give the largest discount but lock in spend for a year; committing above the real baseline wastes money if usage falls. The design commits to the steady baseline only and covers peaks on demand or with Spot.

## Realistic failure

Tags are missing on a third of resources, so the per-team view shows a large 'untagged' bucket and nobody owns it. A tag policy and an SCP that denies creating untagged resources fix the source.

## Troubleshooting steps

1. Use Cost Explorer grouped by service and usage type to find the line that grew.
2. Query the CUR in Athena for the top resource IDs behind that line.
3. Check Savings Plan utilization and coverage reports for unused commitment.
4. Review Cost Anomaly Detection history for the date the spend changed.

## Proposed validation check

Proposed: before committing, model the Savings Plan from 3 months of CUR data and check coverage weekly afterwards. All dollar figures in the diagram are illustrative, not measured savings.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Which resources drive cost and which technical change reduces each line. |
| **Consultant** | The savings case for leadership, ordered by effort and risk, and who owns each team's bill. |
| **Architect** | Commitment strategy, tagging standards and making cost a design requirement. |

<details>
<summary>Five interview questions</summary>

1. When would you choose a Savings Plan over a reserved instance?
2. Why do NAT gateways often cost more than expected?
3. How do you make teams own their cloud spend?
4. What is a safe level of commitment coverage?
5. How would you show leadership that a saving actually happened?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
