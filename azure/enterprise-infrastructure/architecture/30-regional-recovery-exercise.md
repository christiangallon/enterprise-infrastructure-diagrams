# 30 · Regional Recovery Exercise

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** In a regional drill, how long did recovery take, and how much data was lost, measured separately?

[![Regional Recovery Exercise](30-regional-recovery-exercise.png)](30-regional-recovery-exercise.png)

Files: [editable source](30-regional-recovery-exercise.drawio) · [SVG](30-regional-recovery-exercise.svg) · [PNG](30-regional-recovery-exercise.png) · [LinkedIn 1080 × 1350](../linkedin/30-regional-recovery-exercise-linkedin.png)

> **Note:** Lab 10 · Backup & Disaster Recovery.

## Business impact

Czar must recover the customer application from a regional failure. A drill that misses its target (AZ-025) is useful only if the team knows which step was slow and how much data would have been lost.

## Components

| Component | Role in this view |
|---|---|
| Declare failover | human decision |
| VM replication | target ~5 min |
| SQL promotion | secondary to primary |
| AKS rebuild | from code, Central US |
| Application checks | synthetic transactions |
| DNS cutover | Front Door origin switch |
| RTO = declare → checks pass | target 60 min |
| RPO = last replicated write | target 15 min |
| Target missed | AZ-025 review |
| Review timeline | which step took longest |

## Numbered flow

1. A person declares failover; it is never automatic for data.
2. VMs come up from replication (objective about five minutes, separate from the service RPO).
3. The SQL secondary is promoted in the recovery region.
4. AKS is rebuilt from code in Central US (proposed recovery region).
5. Application checks run synthetic transactions.
6. Front Door switches origins.
7. RTO is the clock time from declaration to passing checks; target 60 minutes (proposed).
8. RPO is the age of the last replicated write at promotion; target 15 minutes (proposed).
9. A missed target leads to a timeline review of the slowest step.

## Failure symptom and next observation

- **Failure symptom:** The drill finishes, but recovery took longer than the target.
- **Next diagnostic observation:** Lay the drill's timestamps against each step; the longest gap is the first improvement target.

## Proposed validation

Proposed: a scheduled drill in an isolated copy, recording timestamps for each step. No drill has been run; no times are measured.

## Rollback condition

If the recovery region fails checks, do not cut DNS over; fail back only after reconciling writes accepted during the test.

## Design trade-off

Rebuilding AKS from code during recovery is cheaper than a warm standby cluster but adds time to the RTO.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-025 | Regional disaster recovery exercise fails its recovery objectives |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: timestamp per step; replication lag at promotion. |
| **Consultant:** impact, cost or continuity | Measured drills turn recovery objectives from promises into evidence. |
| **Architect:** alternative and deciding constraint | An alternative is a warm standby AKS cluster in Central US. Faster recovery, ongoing cost. The 60-minute RTO and the rebuild time measured in a drill decide. |

## Evidence boundary

AZ-010 is a live-scenario decision in a fictional outage (view 07); AZ-025 reviews a missed target after a drill. Recovery targets are proposed: RTO 60 minutes, RPO 15 minutes; the VM replication objective (about five minutes) is separate.

<details>
<summary>Five interview questions</summary>

1. Why measure RTO and RPO separately?
2. Why is failover a human decision?
3. Which step usually dominates recovery time here?
4. How would you measure RPO in a drill?
5. When would a warm standby cluster be worth its cost?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
