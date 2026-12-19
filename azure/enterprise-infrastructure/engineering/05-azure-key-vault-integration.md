# 05 · Azure Key Vault Integration

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Azure Key Vault Integration](05-azure-key-vault-integration.png)](05-azure-key-vault-integration.png)

Files: [editable source](05-azure-key-vault-integration.drawio) · [SVG](05-azure-key-vault-integration.svg) · [PNG](05-azure-key-vault-integration.png) · [LinkedIn 4:5 version](../linkedin/05-azure-key-vault-integration-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Sentinel alerts when a secret is read by an identity that never read it before, or from outside the private endpoint. |
| **Business consequence** | A connection string in app settings or a pipeline variable can be copied by anyone who sees the config, and it never changes. |
| **Architectural decision** | Workloads authenticate with managed identities, reach one vault per app and environment through a private endpoint, and secrets rotate automatically. |

## Business problem

The payments app stores database passwords and API keys in configuration. Rotating them means editing several places and causes outages, so they are never rotated.

## Walkthrough

1. Workloads (App Service, AKS, VMs, Functions, Azure DevOps) keep no secrets in code, config or pipelines.
2. A workload gets an Entra token for its managed identity from the IMDS endpoint.
3. It calls kv-payments-prod over the private endpoint (10.20.4.5); the privatelink.vaultcore.azure.net zone resolves the name to the private IP. Public access is disabled.
4. Azure RBAC checks the role (Key Vault Secrets User for apps, Officer for admins).
5. The secret is returned, cached in memory and refreshed on rotation.
6. Platform services (Storage, Azure SQL TDE, managed disks, Application Gateway) use keys and certificates from the vault.
7. Event Grid raises SecretNearExpiry 30 days out; a rotation function with its own managed identity resets the target credential and writes a new secret version.
8. AuditEvent logs go to Log Analytics; Sentinel, Defender for Key Vault and Azure Policy detect unusual access and non-compliant vaults.

## Design trade-off

One vault per app per environment limits blast radius and keeps access simple, but means many vaults to govern. The design uses Azure Policy to enforce the same settings on all of them.

## Realistic failure

Rotation updates the SQL login and the vault, but the app caches the old secret for 24 hours and connections start failing. Rotation should keep the old credential valid until every consumer has refreshed (two-credential rotation).

## Troubleshooting steps

1. Check the vault's AuditEvent logs for the caller identity and result code.
2. Confirm the name resolves to the private IP from the workload (nslookup from the app).
3. Check the managed identity's role assignment on the vault.
4. Look at the rotation function's logs and the secret version history.

## Proposed validation check

Proposed: in a test subscription, confirm the app reads a secret through the private endpoint, that a public request is refused, and that a rotated version is picked up. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Managed identity, private endpoint DNS, RBAC roles and rotation timing. |
| **Consultant** | Fewer incidents from leaked or expired secrets, and audit evidence of who read what. |
| **Architect** | Vault per app and environment, key ownership and how rotation fits every consumer. |

<details>
<summary>Five interview questions</summary>

1. How does a managed identity get a token without a stored secret?
2. Why disable the vault's public endpoint?
3. What is the difference between Key Vault Secrets User and Secrets Officer?
4. How do you rotate a secret without downtime?
5. Which Key Vault events would you alert on?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
