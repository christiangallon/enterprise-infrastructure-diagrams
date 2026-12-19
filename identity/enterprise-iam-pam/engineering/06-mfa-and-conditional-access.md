# 06 · MFA and Conditional Access

**Status:** Proposed design · **Category:** Engineering · [Back to the overview](../README.md)

[![MFA and Conditional Access](06-mfa-and-conditional-access.png)](06-mfa-and-conditional-access.png)

Files: [editable source](06-mfa-and-conditional-access.drawio) · [PNG](06-mfa-and-conditional-access.png) · [LinkedIn 4:5 version](../linkedin/06-mfa-and-conditional-access-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | New Conditional Access policies run in report-only mode first; the sign-in log is reviewed for unexpected blocks before enforcement. |
| **Business consequence** | A badly scoped policy can lock out every payments user at month end, or leave legacy protocols open to password spraying. |
| **Architectural decision** | Conditional Access decides whether a token is issued; it never grants permissions. Permissions stay with the apps, RBAC and SailPoint. |

## Business problem

Passwords alone are not enough, but MFA on every request annoys users and trains them to approve prompts. The firm needs MFA where the risk is, and a hard block where MFA is impossible.

## Walkthrough

1. Entra collects signals at sign-in: user and groups, directory roles, device compliance, location, application, client type and sign-in risk.
2. Every matching Conditional Access policy applies, and the strictest control wins.
3. Allow: a trusted device with MFA already done today gets a token.
4. Require MFA: a new device, an admin portal or an unmanaged phone triggers step-up with number matching or a FIDO2 key. CA03 requires phishing-resistant MFA for privileged roles.
5. Block: legacy authentication or high sign-in risk gets no token, and the event goes to the SIEM.
6. The app receives a token only after the grant controls are met. All results land in the sign-in log.
7. Lab inset: Keycloak checks a password and a one-time code only. It has no device, risk or location signals.

## Design trade-off

Requiring a compliant device for contractors (CA05) is stronger, but Alex Kim's laptop belongs to their own company. The design allows an approved-device list or a virtual desktop instead of enrolling the contractor's laptop.

## Realistic failure

Break-glass accounts are included in CA03 by mistake. When the MFA service has an outage, nobody can sign in to fix it. Break-glass accounts are excluded from lock-out policies, use FIDO2 keys and alert on every sign-in.

## Proposed validation check

Proposed: in a non-production Entra tenant, use the What If tool and report-only results for the five example sign-ins and compare them with the expected outcomes in the diagram. Cannot be run in the local lab.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **IAM administration:** Write the policy table (CA01-CA06) with target groups, exclusions and expected outcomes.
- **IAM engineering:** Add a Keycloak step-up flow in the lab and document what it does not cover.

<details>
<summary>Five interview questions</summary>

1. How does Conditional Access combine several matching policies?
2. Why block legacy authentication instead of requiring MFA for it?
3. What is report-only mode for, and how long would you run it?
4. How should break-glass accounts be handled in Conditional Access?
5. Why can the Keycloak lab not prove Conditional Access behaviour?

</details>
