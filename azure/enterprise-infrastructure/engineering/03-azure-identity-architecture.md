# 03 · Azure Identity Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Does each person and workload hold only the role it needs, at the right scope, and only when needed?

[![Azure Identity Architecture](03-azure-identity-architecture.png)](03-azure-identity-architecture.png)

Files: [editable source](03-azure-identity-architecture.drawio) · [SVG](03-azure-identity-architecture.svg) · [PNG](03-azure-identity-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/03-azure-identity-architecture-linkedin.png)

> **Note:** Lab 01 · Identity & Access (Entra ID). This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified. The case study's proposed access matrix uses Cloud-Admins (eligible for scoped Owner), Cloud-Engineers (Contributor on intended workload groups) and Auditors (subscription Reader, no secret access). This earlier view uses different group names (Platform-Admins, App1-Team, Ops-Team); view 23 uses the case study's names.

## Business impact

Staff, admins, apps and pipelines all need access to Azure. The company must apply MFA where it matters, avoid permanent admin rights and remove secrets from apps and pipelines. Standing admin access turns one phished account into control of the whole tenant.

## Components

| Component | Role in this view |
|---|---|
| Sign-in | password, passkey or FIDO2 |
| Conditional Access | user, device, location, app, risk → block, MFA, allow |
| Access token | short-lived, scoped to one app |
| Azure RBAC | principal + role + scope, inherited downward |
| PIM | eligible → request → approve → active ≤ 8 h → expire |
| Managed + federated identities | no secrets in apps or pipelines |

## Numbered flow

1. A user signs in to Entra ID with a password, passkey or FIDO2 key.
2. Conditional Access evaluates user and group, device compliance, location, application and sign-in risk in real time.
3. The result is block (legacy auth, risky country), grant with controls (MFA plus compliant device) or allow with session controls.
4. Entra issues a short-lived access token for one app; the portal, Microsoft 365 and SaaS apps use single sign-on.
5. RBAC: a role assignment is principal plus role plus scope, inherited downward, from Auditors as Reader on a management group to a managed identity as Key Vault Secrets User on one vault.
6. PIM: Platform-Admins are eligible for Owner, request with justification and MFA, get approval, hold the role for at most 8 hours, and it expires automatically.
7. Hybrid: on-premises AD stays the source of truth for staff; Entra Connect cloud sync with password hash sync gives one identity.
8. Workloads: App Service uses a managed identity; CI/CD pipelines use a federated OIDC credential to deploy with a short-lived token.

## Failure symptom and next observation

- **Failure symptom:** An engineer cannot access a resource group they need (AZ-001).
- **Next diagnostic observation:** List the engineer's effective role assignments at that scope, including group membership and any PIM eligibility not yet activated.

Failure scenario: A service principal created years ago has Contributor on a subscription and a client secret that never expires. It is outside PIM and Conditional Access. An access review of service principals, and moving it to a managed identity, close the gap.

Diagnostic order:

1. Read the Entra sign-in log entry and its Conditional Access tab to see which policy applied.
2. Use 'Check access' on the resource to list effective role assignments for the principal.
3. Check PIM activation history for the role and time in question.
4. For a workload, confirm the managed identity is enabled and has the role at the right scope.

## Proposed validation

Proposed: in a test tenant, run the Conditional Access What If tool for four sign-in cases and list role assignments to confirm no standing Owner remains. Not run.

## Rollback condition

If a role change grants broader access than intended, remove it and restore the previous assignment.

## Design trade-off

Requiring approval for every PIM activation adds delay during incidents. The design requires approval for Owner and Global Administrator and allows self-activation with MFA and justification for lower-risk roles.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| [AZ-001](../tickets.md#az-001) | Engineer cannot access a resource group. Failure walkthrough: [03a · AZ-001 Identity Failure, Annotated](03a-az-001-identity-failure-annotated.md) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A weekly report lists every permanent Owner or Global Administrator assignment; the expected result is zero outside break-glass accounts. |
| **Consultant:** impact, cost or continuity | Standing admin access turns one phished account into control of the whole tenant. How identity controls reduce breach risk and how evidence is produced for auditors. |
| **Architect:** alternative and deciding constraint | Current decision: Conditional Access decides who gets in, RBAC at the narrowest scope decides what they can do, PIM makes admin roles just-in-time, and workloads use managed identities or federated credentials. Alternative: Assigning roles directly to users instead of groups. Quicker for one person, unmanageable for many. Team size and joiner/leaver frequency decide. |

<details>
<summary>Five interview questions</summary>

1. What signals can Conditional Access evaluate?
2. Why assign roles at the narrowest scope?
3. What is the difference between an eligible and an active PIM assignment?
4. Why are managed identities better than client secrets?
5. How does a federated credential let a pipeline deploy without a secret?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
