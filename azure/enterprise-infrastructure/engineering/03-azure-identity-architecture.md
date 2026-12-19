# 03 · Azure Identity Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Azure Identity Architecture](03-azure-identity-architecture.png)](03-azure-identity-architecture.png)

Files: [editable source](03-azure-identity-architecture.drawio) · [SVG](03-azure-identity-architecture.svg) · [PNG](03-azure-identity-architecture.png) · [LinkedIn 4:5 version](../linkedin/03-azure-identity-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A weekly report lists every permanent Owner or Global Administrator assignment; the expected result is zero outside break-glass accounts. |
| **Business consequence** | Standing admin access turns one phished account into control of the whole tenant. |
| **Architectural decision** | Conditional Access decides who gets in, RBAC at the narrowest scope decides what they can do, PIM makes admin roles just-in-time, and workloads use managed identities or federated credentials. |

## Business problem

Staff, admins, apps and pipelines all need access to Azure. The company must apply MFA where it matters, avoid permanent admin rights and remove secrets from apps and pipelines.

## Walkthrough

1. A user signs in to Entra ID with a password, passkey or FIDO2 key.
2. Conditional Access evaluates user and group, device compliance, location, application and sign-in risk in real time.
3. The result is block (legacy auth, risky country), grant with controls (MFA plus compliant device) or allow with session controls.
4. Entra issues a short-lived access token for one app; the portal, Microsoft 365 and SaaS apps use single sign-on.
5. RBAC: a role assignment is principal plus role plus scope, inherited downward, from Auditors as Reader on a management group to a managed identity as Key Vault Secrets User on one vault.
6. PIM: Platform-Admins are eligible for Owner, request with justification and MFA, get approval, hold the role for at most 8 hours, and it expires automatically.
7. Hybrid: on-premises AD stays the source of truth for staff; Entra Connect cloud sync with password hash sync gives one identity.
8. Workloads: App Service uses a managed identity; CI/CD pipelines use a federated OIDC credential to deploy with a short-lived token.

## Design trade-off

Requiring approval for every PIM activation adds delay during incidents. The design requires approval for Owner and Global Administrator and allows self-activation with MFA and justification for lower-risk roles.

## Realistic failure

A service principal created years ago has Contributor on a subscription and a client secret that never expires. It is outside PIM and Conditional Access. An access review of service principals, and moving it to a managed identity, close the gap.

## Troubleshooting steps

1. Read the Entra sign-in log entry and its Conditional Access tab to see which policy applied.
2. Use 'Check access' on the resource to list effective role assignments for the principal.
3. Check PIM activation history for the role and time in question.
4. For a workload, confirm the managed identity is enabled and has the role at the right scope.

## Proposed validation check

Proposed: in a test tenant, run the Conditional Access What If tool for four sign-in cases and list role assignments to confirm no standing Owner remains. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Conditional Access policies, RBAC scopes, PIM settings and workload identity configuration. |
| **Consultant** | How identity controls reduce breach risk and how evidence is produced for auditors. |
| **Architect** | The separation between authentication, authorization and privileged access, and identities that are not people. |

<details>
<summary>Five interview questions</summary>

1. What signals can Conditional Access evaluate?
2. Why assign roles at the narrowest scope?
3. What is the difference between an eligible and an active PIM assignment?
4. Why are managed identities better than client secrets?
5. How does a federated credential let a pipeline deploy without a secret?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
