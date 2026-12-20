# 15 · Workload Identity and Least Privilege

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** What can the portal instance's role do, and what is it denied?

[![Workload Identity and Least Privilege](15-workload-identity-and-least-privilege.png)](15-workload-identity-and-least-privilege.png)

Files: [editable source](15-workload-identity-and-least-privilege.drawio) · [SVG](15-workload-identity-and-least-privilege.svg) · [PNG](15-workload-identity-and-least-privilege.png) · [LinkedIn 1080 × 1350](../linkedin/15-workload-identity-and-least-privilege-linkedin.png)

## Business impact

The portal handles customer financial data. A role that can do more than the portal needs turns any code flaw into a data exposure; a role that can do less breaks the portal. Both show up as incidents.

## Components

| Component | Role in this view |
|---|---|
| Portal instance | no stored keys |
| IMDSv2 | short-lived role credentials |
| Instance role | policy scoped to named ARNs |
| GetSecretValue | on the portal app secret |
| Secrets Manager | returns the app secret |
| DeleteObject | on the documents bucket |
| AccessDenied | no statement allows it |
| CloudTrail event | who, what, which ARN |
| Policy simulator check | expected allow / deny table |

## Numbered flow

1. The portal instance holds no access keys.
2. It requests temporary credentials from IMDSv2 (tokens required).
3. The instance role's policy allows named actions on named ARNs only: S3 get and put on the documents bucket, the app secret, the KMS key, its log groups, ECR pulls.
4. secretsmanager:GetSecretValue on the portal's secret is allowed.
5. s3:DeleteObject on the documents bucket is not in any statement, so the request is implicitly denied.
6. CloudTrail records both calls; a policy simulator table compares expected and actual outcomes.

## Failure symptom and next observation

- **Failure symptom:** The application logs AccessDenied for an action it needs (for example a secret read), or a review finds the role can do more than the portal requires.
- **Next diagnostic observation:** Read the CloudTrail event for the denied call: the action, the resource ARN and the role. A wrong ARN in the policy and a missing action look the same to the app but differ in the event.

## Proposed validation

Proposed: a table of expected allow and deny decisions checked with the IAM policy simulator in a non-production account. The repository's iam module has a mock test; not run here.

## Rollback condition

If a policy change grants a wildcard action or resource, revert it immediately and re-apply the scoped statement.

## Design trade-off

Naming exact ARNs keeps the role tight but means every new bucket or secret needs a policy change. The design accepts that friction for a regulated workload.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-003 | EC2 cannot read secret from Secrets Manager (IAM / EC2) |
| TKT-009 | Application cannot write to S3 documents bucket (S3) |
| TKT-020 | SSM Session Manager cannot connect (Systems Manager) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: CloudTrail errorCode AccessDenied with the exact action and resource, compared with the policy's statements. |
| **Consultant:** impact, cost or continuity | Least privilege limits the blast radius of a compromised instance, which directly limits breach cost and disclosure scope. |
| **Architect:** alternative and deciding constraint | An alternative is attribute-based access with tags, so new resources are covered by tag. It scales better but a mistagged resource is silently in scope. The number of resources per environment decides when tags beat ARNs. |

<details>
<summary>Five interview questions</summary>

1. How does an EC2 instance get credentials without stored keys?
2. What is the difference between an implicit and an explicit deny?
3. Why require IMDSv2?
4. How would you prove the role cannot delete documents?
5. When would tag-based policies be better than named ARNs?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
