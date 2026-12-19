# 04 · Azure Zero Trust Architecture

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Azure Zero Trust Architecture](04-azure-zero-trust-architecture.png)](04-azure-zero-trust-architecture.png)

Files: [editable source](04-azure-zero-trust-architecture.drawio) · [SVG](04-azure-zero-trust-architecture.svg) · [PNG](04-azure-zero-trust-architecture.png) · [LinkedIn 4:5 version](../linkedin/04-azure-zero-trust-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A monthly test signs in from a non-compliant device to a sensitive app and expects the request to be limited or blocked, with the event visible in Sentinel. |
| **Business consequence** | If access is granted because a request comes from inside the network, one compromised laptop reaches everything. |
| **Architectural decision** | Every request is decided by Conditional Access from live identity and device signals, and every pillar (apps, data, infrastructure, network) sends logs to one detection and response loop. |

## Business problem

Staff work from anywhere, partners need some access, and attackers increasingly start with a stolen login. The old model of trusting the corporate network no longer holds.

## Walkthrough

1. Three principles guide everything: verify explicitly, use least-privilege access, assume breach.
2. Identities (employees, partners and guests, workload identities) and endpoints (Intune compliance, patch level, Defender for Endpoint risk) produce signals.
3. Conditional Access evaluates user risk, sign-in risk, group membership, device compliance and risk, location and app sensitivity.
4. The decision is allow, limit (MFA, read-only, app protection) or block.
5. Continuous access evaluation re-checks sessions when risk changes, such as a disabled user or a password reset.
6. Applications use SSO, Defender for Cloud Apps and API Management; data is classified with Purview and protected with Information Protection and customer-managed keys.
7. Infrastructure uses Defender for Cloud, Azure Policy and PIM with JIT VM access; the network uses micro-segmentation, private endpoints and Front Door with WAF.
8. All pillars log to Log Analytics; Defender XDR and Sentinel correlate and run automated responses (disable user, isolate device, revoke sessions), and risk scores feed back into policy.

## Design trade-off

Strict device compliance protects data but blocks partners and personal devices. The design gives those users a limited path (browser-only, app protection, no downloads) instead of full access or none.

## Realistic failure

A Conditional Access policy excludes a 'temporary' group created during a migration. Months later that group still contains 40 users who sign in without MFA. An access review of policy exclusions finds it.

## Troubleshooting steps

1. Check the sign-in log for the user and the Conditional Access result per policy.
2. Look at the device's compliance state and last check-in in Intune.
3. Find the related incident in Defender XDR or Sentinel and the playbook run, if any.
4. List exclusions on each Conditional Access policy and who is in them.

## Proposed validation check

Proposed: a set of test sign-ins (compliant, non-compliant, risky, guest) in a test tenant with expected outcomes, compared with Conditional Access results. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Policy conditions, device compliance rules and how signals reach Sentinel. |
| **Consultant** | How Zero Trust lowers breach impact, and the user friction leadership must accept. |
| **Architect** | How the six pillars connect through one policy engine and one detection loop. |

<details>
<summary>Five interview questions</summary>

1. What does 'assume breach' change in a network design?
2. What is continuous access evaluation?
3. How would you give partners access without enrolling their devices?
4. Why do risk scores feed back into Conditional Access?
5. Which pillar would you start with in a real rollout, and why?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
