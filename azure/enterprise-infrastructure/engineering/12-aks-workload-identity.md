# 12 · AKS Workload Identity

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How does a pod prove who it is to Key Vault without a stored secret, and why is that separate from the node's identity?

[![AKS Workload Identity](12-aks-workload-identity.png)](12-aks-workload-identity.png)

Files: [editable source](12-aks-workload-identity.drawio) · [SVG](12-aks-workload-identity.svg) · [PNG](12-aks-workload-identity.png) · [LinkedIn 1080 × 1350](../linkedin/12-aks-workload-identity-linkedin.png)

> **Note:** Lab 02 · Production AKS Cluster.

## Business impact

When the API pod cannot read its database secret (AZ-007), the customer application fails to start. Using the node's identity instead would give every pod on the node the same access.

## Components

| Component | Role in this view |
|---|---|
| Service account | ns accounts / sa api |
| OIDC issuer | cluster signs a token |
| Federated credential | issuer + subject + audience |
| Key Vault | data-plane role: Secrets User |
| CSI driver mount | secret delivered to pod |
| Kubelet identity | pulls images only |
| ACR | AcrPull |
| Subject mismatch | wrong namespace or name |
| 403 from Key Vault | no data-plane role |

## Numbered flow

1. The pod runs under a service account in its namespace (fictional names).
2. The cluster's OIDC issuer signs a token for that service account.
3. Entra ID exchanges it at a federated credential that names the issuer, the subject (namespace and service account) and the audience.
4. The managed identity has the Key Vault Secrets User data-plane role on one vault.
5. The Secrets Store CSI driver mounts the secret into the pod.
6. If the subject does not match exactly, the exchange fails.
7. If the identity lacks a data-plane role, Key Vault returns 403 even with control-plane access.
8. The kubelet identity only pulls images from ACR; it never reads secrets.

## Failure symptom and next observation

- **Failure symptom:** The API pod fails at startup with a Key Vault access error.
- **Next diagnostic observation:** Compare the token's subject (namespace and service account) with the federated credential's subject, then check the identity's data-plane role on the vault.

## Proposed validation

Proposed: a review of the federated credential fields against the service account manifest, and a test pod that reads one synthetic secret. Planned exercise AZ-007; not run.

## Rollback condition

If a role or credential change breaks secret access, restore the previous federated credential; do not grant the kubelet identity vault access as a workaround.

## Design trade-off

Workload identity needs one federated credential per service account, which is more setup than one node identity but limits access per pod.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-007 | AKS workload cannot retrieve Key Vault secrets |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: token subject versus federated subject, and the identity's role assignments on the vault. |
| **Consultant:** impact, cost or continuity | Per-pod identity contains a compromised pod to its own secrets, which limits breach impact. |
| **Architect:** alternative and deciding constraint | An alternative is the AKS Key Vault add-on with the kubelet identity. Simpler, but every pod on the node shares access. The number of workloads sharing nodes decides. |

<details>
<summary>Five interview questions</summary>

1. What three fields must match for the token exchange?
2. What is the difference between control-plane and data-plane access to Key Vault?
3. Why keep the kubelet identity away from secrets?
4. What does the CSI driver do?
5. When would the simpler add-on be acceptable?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
