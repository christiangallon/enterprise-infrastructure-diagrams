# 06 · Disaster Recovery Architecture

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which recovery strategy fits each tier, and how long would each take to serve traffic again?

[![Disaster Recovery Architecture](06-disaster-recovery-architecture.png)](06-disaster-recovery-architecture.png)

Files: [editable source](06-disaster-recovery-architecture.drawio) · [SVG](06-disaster-recovery-architecture.svg) · [PNG](06-disaster-recovery-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/06-disaster-recovery-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

Leadership asks how long the customer app would be down if us-east-1 failed and how much data could be lost. Different workloads justify different spending. Without a tested plan, a regional outage becomes hours of improvisation while customers cannot order.

## Components

| Component | Role in this view |
|---|---|
| Pick a strategy per tier | backup · pilot light · warm standby · active/active |
| Warm standby in us-west-2 | standby ALB, 2 tasks ready to scale to 6 |
| Replication | Aurora Global DB · S3 CRR · ECR images · Backup copies |
| Detect and declare | health check fails 3× (90 s), on-call paged |
| Fail over | promote Aurora, scale ECS, Route 53 switches |

## Numbered flow

1. Each tier is matched to a strategy: backup and restore for reporting, pilot light for internal tools, warm standby for the customer app.
2. Route 53 failover routing sends traffic to us-east-1 while its health check passes (TTL 60 s).
3. us-west-2 runs a scaled-down copy: a standby ALB and 2 ECS tasks that can scale to 6.
4. Aurora Global Database replicates to a read-only secondary (RPO about 1 s, promotion under 1 minute).
5. S3 Cross-Region Replication copies the source bucket (Replication Time Control 15 minutes).
6. ECR replicates images, so the same image runs in both regions.
7. AWS Backup copies snapshots to a vault in us-west-2 with Vault Lock and 35-day retention.
8. On failure, the health check fails 3 times (90 s) and on-call is paged; the runbook promotes Aurora, scales ECS and lets Route 53 fail over.

## Failure symptom and next observation

- **Failure symptom:** A regional outage is declared and the team does not know which tier recovers first or how long it will take.
- **Next diagnostic observation:** Read the recovery point available for each tier (backup time, replica lag) before deciding to fail over.

Failure scenario: The us-west-2 task definition still points to an old Secrets Manager ARN that only exists in us-east-1. During a failover test the tasks start but cannot connect to the database. Only a real test finds this.

Diagnostic order:

1. Check the Route 53 health check status and why it failed.
2. Confirm Aurora Global Database replication lag before promoting.
3. Check that secrets, parameters and images referenced by the DR task definition exist in us-west-2.
4. After failover, watch ALB 5xx and ECS service events in us-west-2.

## Proposed validation

Proposed: a scheduled DR test in a non-production copy, recording time from declared failure to healthy traffic in us-west-2. RTO and RPO values in the diagram are design targets, not measured.

## Rollback condition

If failover to the recovery region is unhealthy, fail back only after confirming no writes were accepted in the recovery region, or reconcile them first.

## Design trade-off

Warm standby costs a permanently running second stack, though smaller. Pilot light would be cheaper but adds scaling time to recovery. The decision is made per tier against what an hour of downtime costs.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A twice-yearly failover test promotes the Aurora secondary in us-west-2, scales ECS and switches Route 53, and records the real RTO and RPO against the targets. |
| **Consultant:** impact, cost or continuity | Without a tested plan, a regional outage becomes hours of improvisation while customers cannot order. The cost of each strategy against the business cost of downtime per tier. |
| **Architect:** alternative and deciding constraint | Current decision: Choose a DR strategy per tier (backup and restore, pilot light, warm standby, active/active), and build warm standby for the customer app. Alternative: Backup and restore only, using AWS Backup with optional cross-region copy as in the Terraform's backup module. Much cheaper; recovery takes hours. The portal's agreed recovery time decides. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between RTO and RPO?
2. Why not run active/active for every workload?
3. What does Vault Lock protect backups against?
4. Why should data failover usually be a human decision?
5. What breaks most often in DR tests, and how do you find it earlier?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
