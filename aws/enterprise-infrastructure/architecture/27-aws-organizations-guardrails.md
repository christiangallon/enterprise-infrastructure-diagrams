# 27 · AWS Organizations Guardrails

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Why was a deployment denied even though the role's IAM policy allows it?

[![AWS Organizations Guardrails](27-aws-organizations-guardrails.png)](27-aws-organizations-guardrails.png)

Files: [editable source](27-aws-organizations-guardrails.drawio) · [SVG](27-aws-organizations-guardrails.svg) · [PNG](27-aws-organizations-guardrails.png) · [LinkedIn 1080 × 1350](../linkedin/27-aws-organizations-guardrails-linkedin.png)

## Business impact

Guardrails keep any account in the fictional organization from deploying in unapproved regions or disabling audit logs. When they block a legitimate release, the team needs to see why within minutes.

## Components

| Component | Role in this view |
|---|---|
| Deploy pipeline | assumes deploy role |
| IAM policy | allows ec2:RunInstances |
| SCPs on the OU | regions, audit, security, leave |
| DenyOutsideApprovedRegions | aws:RequestedRegion check |
| Allowed | approved region |
| Explicit deny | request in another region |
| AccessDenied | message names an SCP |
| Governance review | fix region or request exemption |
| Change request | through governance/organizations |

## Numbered flow

1. The deploy pipeline assumes the deploy role in the workload account.
2. The role's IAM policy allows the action.
3. The OU's service control policies are evaluated too: restrict regions, protect audit logging, protect security services, deny leaving the organization.
4. DenyOutsideApprovedRegions checks aws:RequestedRegion, with exemptions for named principals.
5. In an approved region, the request is allowed.
6. In another region, the explicit deny wins and the call returns AccessDenied naming a service control policy.
7. The team reviews: change the region, or request an exemption through the governance change process.

## Failure symptom and next observation

- **Failure symptom:** A deployment fails with AccessDenied that mentions an explicit deny in a service control policy.
- **Next diagnostic observation:** Read the error message and the CloudTrail event: the region requested and the policy type that denied it.

## Proposed validation

Proposed: use the repository's organizations module tests (mock) and, in a sandbox organization, attempt one call in an unapproved region expecting denial. The SCP templates exist in the project repository; no organization was created.

## Rollback condition

If a new SCP blocks production deployments broadly, detach it from the OU first and fix the policy afterwards.

## Design trade-off

Region restrictions limit blast radius and data residency risk, but block global services unless they are listed as exceptions. The policy uses NotAction for global services.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-031 | SCP blocks legitimate deployment (AWS Organizations) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: AccessDenied text and the CloudTrail event's region and error message. |
| **Consultant:** impact, cost or continuity | Guardrails turn policy into enforcement, which reduces audit findings and the chance of an expensive mistake in an unwatched region. |
| **Architect:** alternative and deciding constraint | An alternative is detective controls (Config rules) instead of preventive SCPs. They never block work but only find problems after they happen. The cost of a single violation decides. |

<details>
<summary>Five interview questions</summary>

1. How does an SCP interact with an IAM allow?
2. Why does the region SCP use NotAction?
3. How do you tell an SCP denial from an IAM denial?
4. Who should approve an SCP exemption?
5. When are detective controls enough?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
