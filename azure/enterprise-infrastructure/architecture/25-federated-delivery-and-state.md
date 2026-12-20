# 25 · Federated Delivery and State

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How does the pipeline get Azure access without a stored secret, and why are plan and apply different roles?

[![Federated Delivery and State](25-federated-delivery-and-state.png)](25-federated-delivery-and-state.png)

Files: [editable source](25-federated-delivery-and-state.drawio) · [SVG](25-federated-delivery-and-state.svg) · [PNG](25-federated-delivery-and-state.png) · [LinkedIn 1080 × 1350](../linkedin/25-federated-delivery-and-state-linkedin.png)

> **Note:** Lab 06 · Terraform CI/CD Pipeline.

## Business impact

Stored service principal secrets leak; one identity that can both plan and apply means any pull request can change production. A stuck state lease (AZ-011) blocks every change.

## Components

| Component | Role in this view |
|---|---|
| Workflow (inactive) | OIDC token |
| Federated credential | repo + branch or environment |
| Plan identity | Reader + state read |
| Protected environment | reviewer approval |
| Apply identity | Contributor on workload RG |
| Subject mismatch | AZ-012 |
| State blob lease | one writer |
| Lease held | AZ-011 |
| Confirm owner first | then break lease |

## Numbered flow

1. A workflow (inactive here) requests an OIDC token.
2. Entra ID matches it to a federated credential naming the repository and branch or environment.
3. Plan runs with a read-only identity that can read state.
4. Apply waits for approval in a protected environment.
5. Apply runs with a separate identity that has Contributor on the workload resource group only.
6. A subject mismatch fails the token exchange (AZ-012).
7. Terraform takes a lease on the state blob so only one writer runs.
8. If the lease is held, confirm the owning run has stopped before breaking it.

## Failure symptom and next observation

- **Failure symptom:** The workflow fails with an OIDC token exchange error.
- **Next diagnostic observation:** Compare the token's subject claim (repository, branch or environment) with the federated credential's subject.

## Proposed validation

Proposed: a review of federated credential subjects against the workflow's triggers and environments. Planned exercise AZ-011; not run; no workflow was triggered.

## Rollback condition

If an identity change breaks deployments, restore the previous federated credential; do not fall back to a stored secret.

## Design trade-off

Two identities and a protected environment add setup, but separate reviewing from changing.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-011 | Terraform remote state becomes locked |
| AZ-012 | GitHub Actions OIDC authentication fails |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: token subject versus credential subject; state blob lease status and owner. |
| **Consultant:** impact, cost or continuity | No stored secrets and an approval gate reduce both breach risk and change risk. |
| **Architect:** alternative and deciding constraint | An alternative is a single identity with apply gated only by branch protection. Simpler, but any merged change applies at once. The sensitivity of the subscription decides. |

<details>
<summary>Five interview questions</summary>

1. What must match between the OIDC token and the federated credential?
2. Why separate plan and apply identities?
3. What protects the apply step?
4. How does Terraform lock state in Azure Storage?
5. When is breaking a lease safe?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
