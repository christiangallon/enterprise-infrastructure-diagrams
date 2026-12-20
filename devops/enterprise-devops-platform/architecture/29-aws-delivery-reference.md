# 29 · AWS Delivery Reference

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** What changes when the local release path moves to AWS, and which decisions must be made first?

[![AWS Delivery Reference](29-aws-delivery-reference.png)](29-aws-delivery-reference.png)

Files: [editable source](29-aws-delivery-reference.drawio) · [SVG](29-aws-delivery-reference.svg) · [PNG](29-aws-delivery-reference.png) · [LinkedIn 1080 × 1350](../linkedin/29-aws-delivery-reference-linkedin.png)

## Business impact

Moving the release path to AWS without settling identity and network first produces the authentication failures in DEV-008 and the image pull failures in DEV-004.

## Components

| Component | Role in this view |
|---|---|
| kind cluster | local Kubernetes |
| Local registry | localhost:5000 |
| Local secret | file, synthetic value |
| maps to |  |
| Amazon EKS | private endpoint? |
| Amazon ECR | pull via node role |
| Secrets Manager reference | never the value |
| Decision: network | VPC, subnets, egress (Project 01) |
| Decision: identity | Jenkins role trust (view 21) |
| Decision: secret access | workload identity |

## Numbered flow

1. The local kind cluster maps to Amazon EKS (proposed).
2. The local registry maps to Amazon ECR; nodes pull with their role.
3. Local secret files map to Secrets Manager references; manifests hold a reference, never the value.
4. EKS needs network decisions: VPC, subnets, private endpoint and egress (see Project 01).
5. ECR pulls and deployments need identity decisions: the Jenkins role trust in view 21.
6. Secret access needs workload identity so pods read only their own secret.

## Failure symptom and next observation

- **Failure symptom:** The same release that works locally fails in the AWS reference with access or pull errors.
- **Next diagnostic observation:** Check which mapped component fails first: cluster access, image pull or secret read. Each points to one decision.

## Proposed validation

Proposed: a written mapping review against Project 01's network design and Project 03's equivalent Azure services. Nothing was deployed.

## Rollback condition

If the AWS path fails during a trial, release through the local path while the decision is fixed; do not loosen identity to make it pass.

## Design trade-off

Keeping the local and AWS paths parallel doubles documentation but lets learners practise without an AWS account.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-008 | Jenkins cannot authenticate to AWS |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the first failing mapped component and its error. |
| **Consultant:** impact, cost or continuity | Clear decisions before migration avoid a stalled cloud move and surprise costs. |
| **Architect:** alternative and deciding constraint | An alternative is Azure (AKS, ACR, Key Vault), mapped in Project 03. The organization's existing cloud contract and skills decide. |

## Evidence boundary

Related projects: [01 · Enterprise AWS Cloud Infrastructure](../../../aws/enterprise-infrastructure/README.md) for network and account design; [03 · Enterprise Azure](../../../azure/enterprise-infrastructure/README.md) for the Azure equivalent.

<details>
<summary>Five interview questions</summary>

1. What does each local component map to in AWS?
2. Why store a secret reference rather than the value?
3. Which decision must come before the first EKS deployment?
4. How does Project 01's network design affect this?
5. What would change for Azure?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
