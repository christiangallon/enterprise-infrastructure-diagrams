# 05 · Azure Key Vault Integration

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How does an application read a secret without storing one, and what differs for an AKS pod?

[![Azure Key Vault Integration](05-azure-key-vault-integration.png)](05-azure-key-vault-integration.png)

Files: [editable source](05-azure-key-vault-integration.drawio) · [SVG](05-azure-key-vault-integration.svg) · [PNG](05-azure-key-vault-integration.png) · [LinkedIn 1080 × 1350](../linkedin/05-azure-key-vault-integration-linkedin.png)

> **Note:** Lab 01 · Identity & Access (Entra ID). This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified.

## Business impact

The payments app stores database passwords and API keys in configuration. Rotating them means editing several places and causes outages, so they are never rotated. A connection string in app settings or a pipeline variable can be copied by anyone who sees the config, and it never changes.

## Components

| Component | Role in this view |
|---|---|
| Managed identity | workload gets an Entra token from IMDS |
| Private endpoint | 10.20.4.5 · public access disabled |
| Azure RBAC on the vault | Secrets User for apps · Officer for admins |
| Secret, cached in memory | refreshed when a new version appears |
| Automatic rotation | Event Grid → function → new secret version |
| Audit + detection | AuditEvent logs, Sentinel, Defender for Key Vault |

## Numbered flow

1. Workloads (App Service, AKS, VMs, Functions, Azure DevOps) keep no secrets in code, config or pipelines.
2. A workload gets an Entra token for its managed identity from the IMDS endpoint.
3. It calls kv-payments-prod over the private endpoint (10.20.4.5); the privatelink.vaultcore.azure.net zone resolves the name to the private IP. Public access is disabled.
4. Azure RBAC checks the role (Key Vault Secrets User for apps, Officer for admins).
5. The secret is returned, cached in memory and refreshed on rotation.
6. Platform services (Storage, Azure SQL TDE, managed disks, Application Gateway) use keys and certificates from the vault.
7. Event Grid raises SecretNearExpiry 30 days out; a rotation function with its own managed identity resets the target credential and writes a new secret version.
8. AuditEvent logs go to Log Analytics; Sentinel, Defender for Key Vault and Azure Policy detect unusual access and non-compliant vaults.

## Failure symptom and next observation

- **Failure symptom:** A workload receives 403 from Key Vault although it has a role on the subscription.
- **Next diagnostic observation:** Check whether the identity has a data-plane role (Key Vault Secrets User) on the vault, not only a control-plane role.

Failure scenario: Rotation updates the SQL login and the vault, but the app caches the old secret for 24 hours and connections start failing. Rotation should keep the old credential valid until every consumer has refreshed (two-credential rotation).

Diagnostic order:

1. Check the vault's AuditEvent logs for the caller identity and result code.
2. Confirm the name resolves to the private IP from the workload (nslookup from the app).
3. Check the managed identity's role assignment on the vault.
4. Look at the rotation function's logs and the secret version history.

## Proposed validation

Proposed: in a test subscription, confirm the app reads a secret through the private endpoint, that a public request is refused, and that a rotated version is picked up. Not run.

## Rollback condition

If a vault access change breaks secret reads, restore the previous role assignment or network rule.

## Design trade-off

One vault per app per environment limits blast radius and keeps access simple, but means many vaults to govern. The design uses Azure Policy to enforce the same settings on all of them.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-007 | AKS workload cannot retrieve Key Vault secrets |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Sentinel alerts when a secret is read by an identity that never read it before, or from outside the private endpoint. |
| **Consultant:** impact, cost or continuity | A connection string in app settings or a pipeline variable can be copied by anyone who sees the config, and it never changes. Fewer incidents from leaked or expired secrets, and audit evidence of who read what. |
| **Architect:** alternative and deciding constraint | Current decision: Workloads authenticate with managed identities, reach one vault per app and environment through a private endpoint, and secrets rotate automatically. Alternative: Access policies instead of Azure RBAC on the vault. Familiar, but managed separately from other roles. Consistency with the rest of the access model decides. View 12 traces the federated AKS service account path. |

<details>
<summary>Five interview questions</summary>

1. How does a managed identity get a token without a stored secret?
2. Why disable the vault's public endpoint?
3. What is the difference between Key Vault Secrets User and Secrets Officer?
4. How do you rotate a secret without downtime?
5. Which Key Vault events would you alert on?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
