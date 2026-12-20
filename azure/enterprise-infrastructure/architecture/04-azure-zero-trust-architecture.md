# 04 · Azure Zero Trust Architecture

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** For one human request and one workload request, which identity decision, scope and private path does each pass?

[![Azure Zero Trust Architecture](04-azure-zero-trust-architecture.png)](04-azure-zero-trust-architecture.png)

Files: [editable source](04-azure-zero-trust-architecture.drawio) · [SVG](04-azure-zero-trust-architecture.svg) · [PNG](04-azure-zero-trust-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/04-azure-zero-trust-architecture-linkedin.png)

> **Note:** Lab 01 · Identity & Access (Entra ID). This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified.

## Business impact

Staff work from anywhere, partners need some access, and attackers increasingly start with a stolen login. The old model of trusting the corporate network no longer holds. If access is granted because a request comes from inside the network, one compromised laptop reaches everything.

## Components

| Component | Role in this view |
|---|---|
| Signals | identity, device compliance, risk, location, app |
| Conditional Access | allow · limit (MFA, read-only) · block |
| Apps + data | SSO, Cloud Apps, Purview labels, customer-managed keys |
| Infrastructure + network | Azure Policy, PIM + JIT, private endpoints, WAF |
| Detect + respond | Defender XDR + Sentinel: disable, isolate, revoke |

## Numbered flow

1. Three principles guide everything: verify explicitly, use least-privilege access, assume breach.
2. Identities (employees, partners and guests, workload identities) and endpoints (Intune compliance, patch level, Defender for Endpoint risk) produce signals.
3. Conditional Access evaluates user risk, sign-in risk, group membership, device compliance and risk, location and app sensitivity.
4. The decision is allow, limit (MFA, read-only, app protection) or block.
5. Continuous access evaluation re-checks sessions when risk changes, such as a disabled user or a password reset.
6. Applications use SSO, Defender for Cloud Apps and API Management; data is classified with Purview and protected with Information Protection and customer-managed keys.
7. Infrastructure uses Defender for Cloud, Azure Policy and PIM with JIT VM access; the network uses micro-segmentation, private endpoints and Front Door with WAF.
8. All pillars log to Log Analytics; Defender XDR and Sentinel correlate and run automated responses (disable user, isolate device, revoke sessions), and risk scores feed back into policy.

## Failure symptom and next observation

- **Failure symptom:** A sign-in is blocked by Conditional Access although the user believes they meet every requirement.
- **Next diagnostic observation:** Read the sign-in log entry: which policy applied and which condition failed.

Failure scenario: A Conditional Access policy excludes a 'temporary' group created during a migration. Months later that group still contains 40 users who sign in without MFA. An access review of policy exclusions finds it.

Diagnostic order:

1. Check the sign-in log for the user and the Conditional Access result per policy.
2. Look at the device's compliance state and last check-in in Intune.
3. Find the related incident in Defender XDR or Sentinel and the playbook run, if any.
4. List exclusions on each Conditional Access policy and who is in them.

## Proposed validation

Proposed: a set of test sign-ins (compliant, non-compliant, risky, guest) in a test tenant with expected outcomes, compared with Conditional Access results. Not run.

## Rollback condition

If a new Conditional Access policy blocks legitimate users, switch it to report-only and review.

## Design trade-off

Strict device compliance protects data but blocks partners and personal devices. The design gives those users a limited path (browser-only, app protection, no downloads) instead of full access or none.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A monthly test signs in from a non-compliant device to a sensitive app and expects the request to be limited or blocked, with the event visible in Sentinel. |
| **Consultant:** impact, cost or continuity | If access is granted because a request comes from inside the network, one compromised laptop reaches everything. How Zero Trust lowers breach impact, and the user friction leadership must accept. |
| **Architect:** alternative and deciding constraint | Current decision: Every request is decided by Conditional Access from live identity and device signals, and every pillar (apps, data, infrastructure, network) sends logs to one detection and response loop. Alternative: Network-perimeter trust (VPN equals trusted). Simpler, but one compromised device reaches everything. The share of remote users and devices decides. |

<details>
<summary>Five interview questions</summary>

1. What does 'assume breach' change in a network design?
2. What is continuous access evaluation?
3. How would you give partners access without enrolling their devices?
4. Why do risk scores feed back into Conditional Access?
5. Which pillar would you start with in a real rollout, and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
