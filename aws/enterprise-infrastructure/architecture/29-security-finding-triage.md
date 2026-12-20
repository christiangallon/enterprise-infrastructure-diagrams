# 29 · Security Finding Triage

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** How does a synthetic GuardDuty finding become a reviewed, contained and evidenced incident?

[![Security Finding Triage](29-security-finding-triage.png)](29-security-finding-triage.png)

Files: [editable source](29-security-finding-triage.drawio) · [SVG](29-security-finding-triage.svg) · [PNG](29-security-finding-triage.png) · [LinkedIn 1080 × 1350](../linkedin/29-security-finding-triage-linkedin.png)

## Business impact

A compromised portal role could read customer documents. Acting too slowly risks data loss; acting without review can take the portal offline for a false alarm.

## Components

| Component | Role in this view |
|---|---|
| GuardDuty finding | synthetic: unusual API calls |
| Gather context | principal, IP, calls, time |
| Owner review | expected or not? |
| Containment approval | revoke sessions, restrict role |
| Retain evidence | export to audit storage |
| Expected activity | documented suppression |
| Contain | approved action only |
| Post-incident review | fix the root cause |

## Numbered flow

1. GuardDuty raises a synthetic finding for unusual API calls by the portal role (GuardDuty is off in the repository examples, so this is proposed).
2. The analyst gathers context from CloudTrail: principal, source IP, calls and time.
3. The workload owner decides whether the activity was expected.
4. Expected activity is documented and suppressed with a reason.
5. Unexpected activity goes to containment approval: revoke active sessions, restrict the role.
6. Only the approved action is taken.
7. Evidence is exported to protected audit storage before anything is cleaned up.
8. A post-incident review fixes the root cause.

## Failure symptom and next observation

- **Failure symptom:** A high-severity GuardDuty finding names the portal's instance role.
- **Next diagnostic observation:** Pull the role's CloudTrail events around the finding time and compare source IPs with the instances' NAT addresses.

## Proposed validation

Proposed: generate GuardDuty sample findings in a sandbox and walk the triage steps as a tabletop exercise. No live finding exists.

## Rollback condition

If containment breaks the portal and the finding is later shown to be benign, restore the role's permissions from Terraform and record the decision.

## Design trade-off

Automatic containment is fast but risks outages on false positives. The design requires approval for anything that changes production access.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-033 | GuardDuty finding: unusual API calls (GuardDuty) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: CloudTrail events for the named principal in the finding's time window. |
| **Consultant:** impact, cost or continuity | A rehearsed triage path limits both breach impact and self-inflicted downtime. |
| **Architect:** alternative and deciding constraint | An alternative is automatic quarantine for a narrow set of high-confidence findings. It cuts response time but needs tested reversibility. Confidence in the finding type decides. |

<details>
<summary>Five interview questions</summary>

1. What context would you collect before containing?
2. Why must evidence be exported before cleanup?
3. Who should approve containment for a production role?
4. How do you suppress a known false positive responsibly?
5. When would automatic quarantine be acceptable?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
