# 08 · Hybrid Identity Architecture

**Status:** Proposed design · **Category:** Architecture · [Back to the overview](../README.md)

[![Hybrid Identity Architecture](08-hybrid-identity-architecture.png)](08-hybrid-identity-architecture.png)

Files: [editable source](08-hybrid-identity-architecture.drawio) · [PNG](08-hybrid-identity-architecture.png) · [LinkedIn 4:5 version](../linkedin/08-hybrid-identity-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A daily reconciliation compares HR department, AD groups and Entra groups, and opens a ticket for any mismatch. |
| **Business consequence** | A silent sync failure leaves a transferred employee with their old payment rights in every cloud app. |
| **Architectural decision** | HR is the source of truth, AD is the system of record for workforce accounts, and sync to Entra runs one way. Cloud permissions come from Entra groups. |

## Business problem

The firm runs Active Directory on premises and Microsoft 365, Azure and AWS in the cloud. It needs one identity per person across both, with a clear direction of change, and a way to notice when the two disagree.

## Walkthrough

1. HR holds department, manager and end date for each person.
2. SailPoint turns HR changes into AD account and group changes. It does not write to Entra directly.
3. Entra Connect Sync reads AD and writes to Entra in one direction on a 30-minute cycle.
4. Jordan Lee signs in to Entra. With password hash sync, Entra checks the credential and Conditional Access in the cloud; AD is not called at sign-in.
5. Entra provisions groups to AWS IAM Identity Center over SCIM; permission sets apply per account.
6. Azure RBAC assigns Reader on rg-treasury-reports to the TREASURY-ANALYSTS group.
7. A Treasury SaaS app trusts Entra through SAML and reads the app role from the group claim.
8. When Jordan moves and a sync export error leaves Entra stale, the daily reconciliation detects it and IAM Operations fixes it.

## Design trade-off

Password hash sync keeps cloud sign-in working when on-premises is down, but places password hashes in the cloud. Pass-through authentication avoids that and makes sign-in depend on on-premises agents. The design picks hash sync for resilience.

## Realistic failure

A proxyAddresses conflict stops Jordan's object from exporting. AD shows Treasury, Entra still shows PAY-OPS-ANALYSTS, and the payments app still grants Jordan the analyst role. Connect Health reports export errors, and the reconciliation finds the group mismatch.

## Proposed validation check

In the lab: a Python script compares a synthetic HR CSV with Keycloak group membership read through the admin REST API, and reports drift. Planned, not yet run. The Entra part is a proposed check for a non-production tenant.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **IAM engineering:** Write the HR-to-directory reconciliation script and its drift report.
- **Enterprise IAM architecture:** Document the source of authority for each identity attribute and the sync direction.

<details>
<summary>Five interview questions</summary>

1. Why should sync run in one direction only?
2. What are the trade-offs between password hash sync, pass-through authentication and federation?
3. How do AWS IAM Identity Center permission sets get assigned from Entra groups?
4. What would you check first if a moved user still has their old cloud access?
5. Which accounts should be cloud-only and never synced?

</details>
