# 07 · Azure Disaster Recovery

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Azure Disaster Recovery](07-azure-disaster-recovery.png)](07-azure-disaster-recovery.png)

Files: [editable source](07-azure-disaster-recovery.drawio) · [SVG](07-azure-disaster-recovery.svg) · [PNG](07-azure-disaster-recovery.png) · [LinkedIn 4:5 version](../linkedin/07-azure-disaster-recovery-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Twice a year a test failover runs in an isolated VNet, and the measured RTO and RPO per tier are recorded against the targets. |
| **Business consequence** | If a regional outage hits without a tested plan, recovery depends on who is awake and what they remember. |
| **Architectural decision** | Zones absorb datacenter failures inside East US 2; the paired region Central US absorbs regional loss through per-tier replication, and data failover is always a human decision. |

## Business problem

The business needs to know how each workload behaves if a datacenter or the whole East US 2 region fails, and to pay only for the recovery speed each tier needs.

## Walkthrough

1. Azure Front Door with WAF gives one global hostname with health probes and priority routing.
2. In East US 2, everything is spread across availability zones 1, 2 and 3, so a zone failure is absorbed in-region.
3. App Service and VM Scale Sets run zone-redundant in East US 2 and warm at minimum capacity in Central US.
4. Line-of-business VMs replicate with Site Recovery (RPO seconds to minutes); recovery VMs are created only at failover.
5. Azure SQL uses a failover group with async geo-replication (RPO about 5 s).
6. Storage uses RA-GZRS (RPO under 15 minutes); the Recovery Services vault keeps immutable backups with GRS and cross-region restore.
7. Runbook: detect (probes and Service Health), declare (incident commander), fail over data, run the Site Recovery plan, let Front Door move traffic.
8. Fail back once East US 2 is healthy; test in an isolated VNet twice a year.

## Design trade-off

Warm standby in Central US speeds recovery for the web tier but costs money every day. Lower tiers rely on Site Recovery or backups, which are cheaper but slower.

## Realistic failure

The SQL failover group is failed over, but the app's connection string uses the server name instead of the listener, so writes still go to East US 2. Using the failover group listener avoids this.

## Troubleshooting steps

1. Check Front Door probe results per origin and the routing priority.
2. Confirm the SQL failover group role and that apps use the read-write listener.
3. Check Site Recovery replication health and the last recovery point.
4. Look at Service Health to confirm the incident scope before declaring.

## Proposed validation check

Proposed: a test failover of one recovery plan into an isolated VNet, recording boot order and recovery time. RTO and RPO values in the diagram are design targets, not measurements.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Replication settings, listener endpoints and the runbook order. |
| **Consultant** | Cost of each recovery tier against the business cost of downtime. |
| **Architect** | Zones versus regions, data residency in the pair, and how often the plan is tested. |

<details>
<summary>Five interview questions</summary>

1. What does an availability zone protect against that a paired region does not, and the reverse?
2. Why should data failover not be automatic?
3. What does RA-GZRS give you?
4. Why use the failover group listener?
5. How do you test DR without affecting production?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
