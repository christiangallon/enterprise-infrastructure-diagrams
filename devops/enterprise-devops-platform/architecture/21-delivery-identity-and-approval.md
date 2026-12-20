# 21 · Delivery Identity and Approval

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Why can the release pipeline deploy, while an unapproved change with the same tools is denied?

[![Delivery Identity and Approval](21-delivery-identity-and-approval.png)](21-delivery-identity-and-approval.png)

Files: [editable source](21-delivery-identity-and-approval.drawio) · [SVG](21-delivery-identity-and-approval.svg) · [PNG](21-delivery-identity-and-approval.png) · [LinkedIn 1080 × 1350](../linkedin/21-delivery-identity-and-approval-linkedin.png)

## Business impact

An unauthorized deployment to the transaction API is a security incident and an audit finding (DEV-022). An identity problem that blocks the release pipeline delays every fix (DEV-008).

## Components

| Component | Role in this view |
|---|---|
| Jenkins release job | release 2026.12.3 (fictional) |
| Approval gate | named approver, change ID |
| Role trust policy | only the release agent may assume |
| deploy-role (fictional) | scoped to one cluster |
| Deployment proceeds | audit record written |
| Ad-hoc job | no change ID |
| Approval missing | pipeline stops |
| AccessDenied | unrelated action outside scope |
| Sanitized audit trail | who, what, when; no secrets |

## Numbered flow

1. The Jenkins release job prepares a fictional release.
2. An approval gate requires a named approver and a change ID.
3. The job then assumes a deployment role; the role's trust policy accepts only the release agent's identity.
4. The role's permissions are scoped to one cluster and one namespace.
5. The deployment proceeds and an audit record is written.
6. An ad-hoc job without a change ID stops at the approval gate.
7. An action outside the role's scope is denied.
8. Both outcomes appear in a sanitized audit trail: who, what, when; no secrets or tokens.

## Failure symptom and next observation

- **Failure symptom:** The release job fails with AccessDenied when assuming the deployment role.
- **Next diagnostic observation:** Compare the caller identity in the error with the principals named in the trust policy (synthetic records).

## Proposed validation

Proposed: with synthetic identity records, show the intended role assumption succeeds and an unrelated action is denied (DEV-008), then attempt an unapproved deploy and confirm denial plus an audit entry (DEV-022). Not run; no AWS account used.

## Rollback condition

If a trust-policy change lets any other principal assume the role, revert it immediately and review the audit trail for its use.

## Design trade-off

Short-lived role credentials remove stored keys but add a trust policy to maintain. The design prefers that to long-lived access keys in Jenkins.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-008 | Jenkins cannot authenticate to AWS |
| DEV-022 | An unauthorized deployment is attempted |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: caller identity versus trust-policy principals; audit entries for both the allowed and the denied attempt. |
| **Consultant:** impact, cost or continuity | Proven separation between who can deploy and what was approved satisfies change-management audits. |
| **Architect:** alternative and deciding constraint | An alternative is OIDC federation from the CI system directly to AWS, with no Jenkins-held credentials at all. Stronger, but requires the CI system to issue tokens. Jenkins' identity provider support decides. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between a trust policy and a permissions policy?
2. Why must the approval gate be separate from identity?
3. What belongs in a sanitized audit record?
4. How would you show an unrelated action is still denied?
5. When would OIDC federation replace stored credentials?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
