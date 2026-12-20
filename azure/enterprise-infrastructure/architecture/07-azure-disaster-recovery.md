# 07 · Azure Disaster Recovery

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** If East US 2 fails, in what order does each tier recover in Central US, and how do we fail back?

[![Azure Disaster Recovery](07-azure-disaster-recovery.png)](07-azure-disaster-recovery.png)

Files: [editable source](07-azure-disaster-recovery.drawio) · [SVG](07-azure-disaster-recovery.svg) · [PNG](07-azure-disaster-recovery.png) · [LinkedIn 1080 × 1350](../linkedin/07-azure-disaster-recovery-linkedin.png)

> **Note:** Lab 10 · Backup & Disaster Recovery. This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified. Recovery targets in the case study are proposed: RTO 60 minutes, RPO 15 minutes, with a separate VM replication objective of about five minutes. AZ-010 is a live-scenario decision in a fictional outage.

## Business impact

The business needs to know how each workload behaves if a datacenter or the whole East US 2 region fails, and to pay only for the recovery speed each tier needs. If a regional outage hits without a tested plan, recovery depends on who is awake and what they remember.

## Components

| Component | Role in this view |
|---|---|
| Front Door + WAF | one hostname, health probes, priority routing |
| East US 2, zones 1-3 | zone-redundant apps, SQL primary, RA-GZRS storage |
| Central US (paired) | warm apps, SQL geo-secondary, Site Recovery |
| Declare | incident commander decides; data never fails over automatically |
| Fail over | SQL group, storage, recovery plan, traffic to Central US |

## Numbered flow

1. Azure Front Door with WAF gives one global hostname with health probes and priority routing.
2. In East US 2, everything is spread across availability zones 1, 2 and 3, so a zone failure is absorbed in-region.
3. App Service and VM Scale Sets run zone-redundant in East US 2 and warm at minimum capacity in Central US.
4. Line-of-business VMs replicate with Site Recovery (RPO seconds to minutes); recovery VMs are created only at failover.
5. Azure SQL uses a failover group with async geo-replication (RPO about 5 s).
6. Storage uses RA-GZRS (RPO under 15 minutes); the Recovery Services vault keeps immutable backups with GRS and cross-region restore.
7. Runbook: detect (probes and Service Health), declare (incident commander), fail over data, run the Site Recovery plan, let Front Door move traffic.
8. Fail back once East US 2 is healthy; test in an isolated VNet twice a year.

## Failure symptom and next observation

- **Failure symptom:** A regional outage is declared and the team must decide whether to fail over (AZ-010).
- **Next diagnostic observation:** Read each tier's replication status and the age of its last replicated data before deciding.

Failure scenario: The SQL failover group is failed over, but the app's connection string uses the server name instead of the listener, so writes still go to East US 2. Using the failover group listener avoids this.

Diagnostic order:

1. Check Front Door probe results per origin and the routing priority.
2. Confirm the SQL failover group role and that apps use the read-write listener.
3. Check Site Recovery replication health and the last recovery point.
4. Look at Service Health to confirm the incident scope before declaring.

## Proposed validation

Proposed: a test failover of one recovery plan into an isolated VNet, recording boot order and recovery time. RTO and RPO values in the diagram are design targets, not measurements.

## Rollback condition

Fail back only after reconciling writes accepted in the recovery region.

## Design trade-off

Warm standby in Central US speeds recovery for the web tier but costs money every day. Lower tiers rely on Site Recovery or backups, which are cheaper but slower.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-010 | Production workload requires regional failover |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Twice a year a test failover runs in an isolated VNet, and the measured RTO and RPO per tier are recorded against the targets. |
| **Consultant:** impact, cost or continuity | If a regional outage hits without a tested plan, recovery depends on who is awake and what they remember. Cost of each recovery tier against the business cost of downtime. |
| **Architect:** alternative and deciding constraint | Current decision: Zones absorb datacenter failures inside East US 2; the paired region Central US absorbs regional loss through per-tier replication, and data failover is always a human decision. Alternative: Backup-only recovery into Central US. Much cheaper, recovery takes hours. The proposed 60-minute RTO and 15-minute RPO decide; view 30 times a drill against them. |

<details>
<summary>Five interview questions</summary>

1. What does an availability zone protect against that a paired region does not, and the reverse?
2. Why should data failover not be automatic?
3. What does RA-GZRS give you?
4. Why use the failover group listener?
5. How do you test DR without affecting production?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
