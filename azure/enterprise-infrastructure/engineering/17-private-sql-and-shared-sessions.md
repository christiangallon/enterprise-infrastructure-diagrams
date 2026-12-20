# 17 · Private SQL and Shared Sessions

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** When a VM is replaced, do sessions and database access keep working, and how do we tell a cache failure from a SQL failure?

[![Private SQL and Shared Sessions](17-private-sql-and-shared-sessions.png)](17-private-sql-and-shared-sessions.png)

Files: [editable source](17-private-sql-and-shared-sessions.drawio) · [SVG](17-private-sql-and-shared-sessions.svg) · [PNG](17-private-sql-and-shared-sessions.png) · [LinkedIn 1080 × 1350](../linkedin/17-private-sql-and-shared-sessions-linkedin.png)

> **Note:** Lab 03 · Highly Available Web App.

## Business impact

A replaced VM that cannot reach Redis logs everyone out; one that cannot reach SQL shows errors. The fixes are different, and both often start with DNS.

## Components

| Component | Role in this view |
|---|---|
| New VM | replaced by scale set |
| Private DNS | privatelink zones |
| Azure Managed Redis | session store |
| Azure SQL | private endpoint |
| Session found | user stays signed in |
| Queries fail | SQL unreachable |
| Logged out | cache unreachable |
| Resolve both names | private IPs expected |

## Numbered flow

1. The scale set replaces a VM.
2. The new VM resolves Redis and SQL through private DNS zones.
3. Azure Managed Redis holds sessions.
4. Azure SQL is reached through its private endpoint.
5. The user's session is found and they stay signed in.
6. If SQL is unreachable, queries fail but logins persist.
7. If the cache is unreachable, users are logged out but data is intact.
8. Resolve both names from the VM: both must return private addresses.

## Failure symptom and next observation

- **Failure symptom:** After a scale-out, some users are logged out and others see errors.
- **Next diagnostic observation:** On an affected VM, resolve both service names and test each port. Which one fails tells you which failure you have.

## Proposed validation

Proposed: replace one VM in a test environment and confirm both names resolve privately and a synthetic session survives. Not run.

## Rollback condition

If a DNS or network change breaks either dependency, restore the previous zone link or NSG rule.

## Design trade-off

Private endpoints remove public exposure for both data services but add DNS dependencies. The design accepts them for customer data.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: resolved addresses for both names and a port test from the VM. |
| **Consultant:** impact, cost or continuity | Distinguishing cache from database failures shortens incidents and avoids unnecessary data-recovery steps. |
| **Architect:** alternative and deciding constraint | An alternative is storing sessions in SQL. One fewer service, but more database load at peak. Peak session volume decides. |

<details>
<summary>Five interview questions</summary>

1. How do cache and database failures look different to users?
2. Why must both names resolve to private addresses?
3. What happens to sessions when a VM is replaced?
4. When would you store sessions in SQL instead?
5. How would you test this without production traffic?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
