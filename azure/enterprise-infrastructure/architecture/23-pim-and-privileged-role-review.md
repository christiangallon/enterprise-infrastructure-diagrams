# 23 · PIM and Privileged Role Review

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How does a Cloud-Admin get Owner for four hours, and how do we spot an assignment that skipped that path?

[![PIM and Privileged Role Review](23-pim-and-privileged-role-review.png)](23-pim-and-privileged-role-review.png)

Files: [editable source](23-pim-and-privileged-role-review.drawio) · [SVG](23-pim-and-privileged-role-review.svg) · [PNG](23-pim-and-privileged-role-review.png) · [LinkedIn 1080 × 1350](../linkedin/23-pim-and-privileged-role-review-linkedin.png)

> **Note:** Lab 01 · Identity & Access (Entra ID).

## Business impact

Owner on production lets one person change or delete everything. Standing Owner access is the main access risk Czar wants to remove; an unexplained assignment (AZ-023) may be an intrusion.

## Components

| Component | Role in this view |
|---|---|
| Eligible: Owner | Cloud-Admins, workload scope |
| Activation request | justification, ticket |
| MFA + approval | second admin approves |
| Active: 4 hours | proposed maximum |
| Expires | role removed |
| Activation fails | MFA or approver missing (AZ-002) |
| Unexpected standing assignment | outside PIM |
| Activity log + audit | who assigned, when |
| Investigate | AZ-023 |

## Numbered flow

1. Cloud-Admins are eligible for Owner at the workload scope, not assigned it.
2. An admin requests activation with a justification and ticket.
3. MFA and a second admin's approval are required.
4. The role is active for a proposed maximum of four hours.
5. It then expires and is removed.
6. Activation fails if MFA or the approver is missing (AZ-002).
7. A standing assignment made outside PIM shows up in the activity log.
8. It is investigated as a possible incident (AZ-023).

## Failure symptom and next observation

- **Failure symptom:** A user holds an active Owner role with no matching PIM activation.
- **Next diagnostic observation:** Read the role assignment's creation event in the activity log: who created it, when, and through which path.

## Proposed validation

Proposed: a monthly review comparing active privileged assignments with PIM activations. Planned exercise AZ-023; not run; no tenant was accessed.

## Rollback condition

If an unexpected assignment is found, remove it after preserving its audit record; restore eligibility only through PIM.

## Design trade-off

Approval adds minutes to urgent work. A documented break-glass account covers emergencies without standing access for everyone.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-002 | PIM activation fails |
| AZ-023 | Unauthorized role assignment requires investigation |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: active privileged assignments versus PIM activation history. |
| **Consultant:** impact, cost or continuity | Time-boxed privilege reduces the impact of a compromised admin account and satisfies access reviews. |
| **Architect:** alternative and deciding constraint | An alternative is self-approval with MFA only. Faster, but no second pair of eyes. The sensitivity of the scope decides. |

## Evidence boundary

Access matrix (proposed): Cloud-Admins eligible for scoped Owner; Cloud-Engineers Contributor on intended workload resource groups; Auditors subscription Reader with no secret access. Control-plane roles do not grant Key Vault data access. Earlier view 03 uses different group names; see its page.

<details>
<summary>Five interview questions</summary>

1. Why make Owner eligible rather than assigned?
2. What does approval add beyond MFA?
3. How would you find a standing assignment made outside PIM?
4. What is a break-glass account for?
5. How long should elevation last, and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
