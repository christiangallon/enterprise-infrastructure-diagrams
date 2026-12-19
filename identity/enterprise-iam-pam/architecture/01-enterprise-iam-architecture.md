# 01 · Enterprise IAM Architecture

**Status:** Proposed design · **Category:** Architecture · [Back to the overview](../README.md)

[![Enterprise IAM Architecture](01-enterprise-iam-architecture.png)](01-enterprise-iam-architecture.png)

Files: [editable source](01-enterprise-iam-architecture.drawio) · [PNG](01-enterprise-iam-architecture.png) · [LinkedIn 4:5 version](../linkedin/01-enterprise-iam-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A joiner, mover and leaver test for Jordan Lee shows every entitlement change in the SIEM with its request and approval. |
| **Business consequence** | Without one traceable path, an auditor's question about who approved a payment role takes days and may have no answer. |
| **Architectural decision** | Authentication (Entra ID), permission assignment (SailPoint and each target), credential management (CyberArk Vault and CPM) and session brokering (CyberArk PSM) are separate responsibilities. |

## Business problem

Czar Financial Technologies (fictional) keeps finding the same gaps: people keep access after a transfer or leave, contractors outstay their contracts, admins share passwords, service credentials never change, and cloud permissions differ between AWS and Azure. Each access decision needs to answer who requested it, who approved it, what the identity did, and when and how access was removed.

## Walkthrough

1. HR records Jordan Lee as a new Payments Analyst. That event is the only trigger for workforce access.
2. SailPoint assigns birthright roles, checks separation of duties and writes accounts and groups to Active Directory.
3. Entra Connect Sync copies AD users and groups to Entra ID in one direction. Entra handles sign-in, MFA and Conditional Access.
4. Apps and clouds trust Entra: the payments app reads roles from the token, AWS uses IAM Identity Center permission sets, and Azure uses RBAC at a resource scope.
5. Priya Raman's database administration goes through CyberArk: PVWA for requests, the Vault for the account, CPM for rotation and PSM for the recorded session.
6. recon-svc gets short-lived database credentials from a secrets manager (OpenBao in the lab view).
7. Every request, approval, sign-in, session and removal goes to the SIEM, where a correlation ID links them.

## Design trade-off

Running SailPoint, Entra and CyberArk as separate systems gives each job a clear owner and audit trail, but it adds integration points that can drift. The design accepts that cost and adds reconciliation checks (02, 08) instead of letting one tool do everything.

## Realistic failure

SailPoint provisions a new payments role to AD, but the SIEM connector for SailPoint is down for a day. Access works, yet the approval record never reaches the SIEM, so the trail has a gap. A daily count of SailPoint events against SIEM events would catch it.

## Proposed validation check

Run the joiner-mover-leaver scenario for Jordan Lee in the lab, then query the lab log store for one correlation ID per change and confirm each has request, approval, provisioning and removal events. Planned, not yet run.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **Enterprise IAM architecture:** Write the responsibility table (authentication, permission, credential, session) for a new application and get the app owner to agree it.

<details>
<summary>Five interview questions</summary>

1. Why keep authentication and permission assignment in different systems?
2. What is the source of truth for a workforce identity in this design, and why not Entra ID?
3. Where would you look first if a transferred employee still had their old access?
4. Why does CyberArk not appear on the path that grants AWS or Azure permissions?
5. Which events must reach the SIEM to answer an auditor's four questions about a payment role?

</details>
