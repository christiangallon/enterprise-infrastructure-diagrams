# 03 · Multi-AZ High Availability

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** If one Availability Zone fails, can the remaining zones carry peak load on their own?

[![Multi-AZ High Availability](03-multi-az-high-availability.png)](03-multi-az-high-availability.png)

Files: [editable source](03-multi-az-high-availability.drawio) · [SVG](03-multi-az-high-availability.svg) · [PNG](03-multi-az-high-availability.png) · [LinkedIn 1080 × 1350](../linkedin/03-multi-az-high-availability-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

An AZ can lose power, network or a service. The business wants the customer app to keep working through that without anyone running a failover by hand. If one AZ carries more than the other two can absorb, losing it turns a capacity event into an outage at peak.

## Components

| Component | Role in this view |
|---|---|
| Route 53 + ALB | health-checked alias · targets checked every 10 s |
| Auto Scaling group | min 3 · desired 6 · max 12 tasks over three AZs |
| Zone drained | ALB stops routing; tasks replaced in healthy AZs |
| Aurora failover | reader in another AZ promoted · same endpoint name |
| Redis failover | Multi-AZ promotes a replica |

## Numbered flow

1. Route 53 sends customers to a health-checked alias for the ALB.
2. The ALB is cross-zone and health-checks every target every 10 seconds.
3. An Auto Scaling group (min 3, desired 6, max 12) balances tasks across us-east-1a, 1b and 1c.
4. us-east-1c becomes impaired: its tasks are drained and the ALB stops routing there.
5. Auto Scaling launches replacement tasks in the healthy AZs.
6. If the Aurora writer fails, a reader in another AZ (failover tier 0) is promoted and the cluster endpoint keeps its DNS name.
7. If the Redis primary fails, Multi-AZ auto-failover promotes a replica.
8. Aurora's cluster volume keeps six copies across three AZs, so storage survives the loss of a whole AZ plus one more copy.
9. Region-wide failure is out of scope here; see diagram 06.

## Failure symptom and next observation

- **Failure symptom:** During a zone impairment, response times climb and the remaining targets saturate.
- **Next diagnostic observation:** Check healthy target count per zone against the Auto Scaling maximum and the CPU of the remaining targets.

Failure scenario: The service's connection pool caches the old Aurora writer IP instead of re-resolving the cluster endpoint. After failover the app keeps sending writes to an instance that is now a reader and gets read-only errors until the tasks restart.

Diagnostic order:

1. Check ALB target health and the HealthyHostCount metric per AZ.
2. Look at Auto Scaling activity history for failed launches (capacity or subnet IP shortage).
3. Read Aurora events for failover start and finish times, then compare with app error timestamps.
4. Confirm the app uses the cluster endpoint and a short DNS TTL, and that its driver reconnects on read-only errors.

## Proposed validation

Proposed: in staging, use AWS Fault Injection Service to stop tasks in one AZ and trigger an Aurora failover, and record recovery times. The recovery times in the diagram are design targets, not measurements.

## Rollback condition

If an N+1 sizing change raises cost without improving the zone-loss test, return to the Terraform's two-AZ sizing (prod 2/2/6).

## Design trade-off

Running three AZs at N+1 means about a third of capacity is spare in normal operation. The alternative, scaling up only after a failure, depends on capacity being available in the remaining zones at the worst possible moment.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A quarterly game day impairs one AZ in staging and measures how long the ALB, Auto Scaling, Aurora and Redis take to recover against the targets in the diagram. |
| **Consultant:** impact, cost or continuity | If one AZ carries more than the other two can absorb, losing it turns a capacity event into an outage at peak. What one hour of downtime costs compared with the spare capacity N+1 needs. |
| **Architect:** alternative and deciding constraint | Current decision: Every tier runs in three AZs and is sized N+1: any two zones can carry 100% of peak load. Alternative: Two AZs with Auto Scaling headroom, as in the Terraform, instead of three AZs sized N+1. Cheaper, but scaling must happen during the failure. How long the portal can run degraded during a zone loss decides. |

<details>
<summary>Five interview questions</summary>

1. What does N+1 mean across three AZs, and how do you size for it?
2. What happens to in-flight requests when the ALB stops routing to a zone?
3. Why does the app need to use the Aurora cluster endpoint?
4. How does Aurora's storage survive an AZ failure?
5. Why is a regional outage out of scope for this design?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
