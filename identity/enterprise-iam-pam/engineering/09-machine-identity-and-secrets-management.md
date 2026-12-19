# 09 · Machine Identity and Secrets Management

**Status:** Proposed design · local lab · **Category:** Engineering · [Back to the overview](../README.md)

[![Machine Identity and Secrets Management](09-machine-identity-and-secrets-management.png)](09-machine-identity-and-secrets-management.png)

Files: [editable source](09-machine-identity-and-secrets-management.drawio) · [PNG](09-machine-identity-and-secrets-management.png) · [LinkedIn 4:5 version](../linkedin/09-machine-identity-and-secrets-management-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A job lists database roles older than the 1-hour maximum lease; any result means revocation failed and raises an alert. |
| **Business consequence** | A long-lived service password copied into a config file can be used by anyone who reads that file, for years. |
| **Architectural decision** | Workloads authenticate to the secrets manager and get short-lived, policy-scoped database logins. An AI agent gets a separate, narrower identity and cannot run writes. |

## Business problem

recon-svc reconciles payments every night with a database password that has not changed in years. The firm also plans an AI assistant for reconciliation, and must decide what that agent may touch.

## Walkthrough

1. recon-svc logs in to OpenBao with AppRole and receives a 20-minute token with the recon-read policy.
2. It asks for database/creds/recon-ro, the only path its policy allows.
3. OpenBao's database secrets engine creates a unique Postgres role with SELECT on payments.settlements and a 15-minute validity.
4. OpenBao returns the username, password and lease ID.
5. recon-svc connects to payments-appdb, a separate database from Keycloak's own store.
6. recon-svc renews the lease before expiry, up to the 1-hour maximum.
7. At expiry or on revocation, OpenBao drops the role. The audit device records every request with secret values hashed.
8. The proposed AI agent has its own AppRole and a read-only login to a summary view. Any write it suggests goes through an approval gate to Morgan Diaz, and recon-svc carries it out.

## Design trade-off

Dynamic credentials remove shared passwords and tie every connection to one lease, but the app now depends on OpenBao at start-up and renewal. recon-svc keeps its connection pool working and alerts on the first failed renewal.

## Realistic failure

OpenBao loses its admin connection to Postgres, so revocation fails silently and old roles pile up. The stale-role job in the engineering workflow catches it.

## Proposed validation check

Proposed lab tests: AppRole login succeeds, a read works, a write is refused, and the login stops working after the TTL. Run Terraform apply twice in the lab and expect no changes the second time. Not yet run.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **PAM/CyberArk engineering:** Write the OpenBao policy and database role for recon-svc with the smallest grant that works.
- **PAM/CyberArk engineering:** Define the AI agent's identity, read scope and approval gate, and the tests that prove it cannot write.
- **Enterprise IAM architecture:** Choose the enterprise secrets service for workloads (OpenBao is lab-only) and record the decision criteria.

<details>
<summary>Five interview questions</summary>

1. Why is a dynamic database credential safer than a vaulted static one for a workload?
2. How does recon-svc get its first secret without hard-coding one?
3. What happens to open connections when a lease is revoked?
4. How would you detect that revocation is failing?
5. What limits would you put on an AI agent that works with payment data?

</details>
