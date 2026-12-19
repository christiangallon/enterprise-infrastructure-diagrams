# 06 · Disaster Recovery Architecture

**Status:** Proposed design · **Category:** Architecture · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Disaster Recovery Architecture](06-disaster-recovery-architecture.png)](06-disaster-recovery-architecture.png)

Files: [editable source](06-disaster-recovery-architecture.drawio) · [SVG](06-disaster-recovery-architecture.svg) · [PNG](06-disaster-recovery-architecture.png) · [LinkedIn 4:5 version](../linkedin/06-disaster-recovery-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A twice-yearly failover test promotes the Aurora secondary in us-west-2, scales ECS and switches Route 53, and records the real RTO and RPO against the targets. |
| **Business consequence** | Without a tested plan, a regional outage becomes hours of improvisation while customers cannot order. |
| **Architectural decision** | Choose a DR strategy per tier (backup and restore, pilot light, warm standby, active/active), and build warm standby for the customer app. |

## Business problem

Leadership asks how long the customer app would be down if us-east-1 failed and how much data could be lost. Different workloads justify different spending.

## Walkthrough

1. Each tier is matched to a strategy: backup and restore for reporting, pilot light for internal tools, warm standby for the customer app.
2. Route 53 failover routing sends traffic to us-east-1 while its health check passes (TTL 60 s).
3. us-west-2 runs a scaled-down copy: a standby ALB and 2 ECS tasks that can scale to 6.
4. Aurora Global Database replicates to a read-only secondary (RPO about 1 s, promotion under 1 minute).
5. S3 Cross-Region Replication copies the source bucket (Replication Time Control 15 minutes).
6. ECR replicates images, so the same image runs in both regions.
7. AWS Backup copies snapshots to a vault in us-west-2 with Vault Lock and 35-day retention.
8. On failure, the health check fails 3 times (90 s) and on-call is paged; the runbook promotes Aurora, scales ECS and lets Route 53 fail over.

## Design trade-off

Warm standby costs a permanently running second stack, though smaller. Pilot light would be cheaper but adds scaling time to recovery. The decision is made per tier against what an hour of downtime costs.

## Realistic failure

The us-west-2 task definition still points to an old Secrets Manager ARN that only exists in us-east-1. During a failover test the tasks start but cannot connect to the database. Only a real test finds this.

## Troubleshooting steps

1. Check the Route 53 health check status and why it failed.
2. Confirm Aurora Global Database replication lag before promoting.
3. Check that secrets, parameters and images referenced by the DR task definition exist in us-west-2.
4. After failover, watch ALB 5xx and ECS service events in us-west-2.

## Proposed validation check

Proposed: a scheduled DR test in a non-production copy, recording time from declared failure to healthy traffic in us-west-2. RTO and RPO values in the diagram are design targets, not measured.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | The runbook steps, replication health and every regional dependency the app has. |
| **Consultant** | The cost of each strategy against the business cost of downtime per tier. |
| **Architect** | Which tier gets which strategy, and how often the plan is tested and updated. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between RTO and RPO?
2. Why not run active/active for every workload?
3. What does Vault Lock protect backups against?
4. Why should data failover usually be a human decision?
5. What breaks most often in DR tests, and how do you find it earlier?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
