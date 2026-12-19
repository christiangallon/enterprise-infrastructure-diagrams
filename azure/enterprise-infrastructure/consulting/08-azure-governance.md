# 08 · Azure Governance

**Status:** Proposed design · **Category:** Consulting · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Which policies are inherited, which deployment is denied, and who may remediate or grant an exception?

[![Azure Governance](08-azure-governance.png)](08-azure-governance.png)

Files: [editable source](08-azure-governance.drawio) · [SVG](08-azure-governance.svg) · [PNG](08-azure-governance.png) · [LinkedIn 1080 × 1350](../linkedin/08-azure-governance-linkedin.png)

> **Note:** Lab 07 · Azure Landing Zone. This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified.

## Business impact

The business raised four problems: surprise cloud bills, repeat audit findings, subscriptions created ad hoc with no baseline, and too much standing access. Unowned spend, repeat audit findings, subscription sprawl and permanent admin rights each cost money or create risk.

## Components

| Component | Role in this view |
|---|---|
| Surprise bills | required tags + a budget on every subscription |
| Repeat audit findings | policy denies non-compliant deployments |
| Subscription sprawl | vended by pipeline with the baseline applied |
| Standing access | RBAC to groups; Owner only through PIM |
| Management groups | policy and RBAC flow down to every subscription |

## Numbered flow

1. Surprise bills → every dollar has an owner: required tags (cost center, owner, environment) and a budget on every subscription.
2. Repeat audit findings → compliance by default: policy denies non-compliant deployments and Defender for Cloud shows the regulatory dashboard.
3. Subscription sprawl → subscriptions in hours, not weeks: vended by pipeline into the right management group with the baseline applied.
4. Standing access → least privilege by design: RBAC to groups at management-group scope, with Owner and Contributor only through PIM.
5. The hierarchy: tenant root (break-glass only), Enterprise root, Platform, Landing zones (Corp and Online), Sandbox and Decommissioned.
6. Policy assignments are grouped into initiatives and assigned by scope.
7. Vending: request (app, environment, cost center), budget owner approval, pipeline, placement in a management group, baseline (RBAC groups, budget, hub peering, Defender).

## Failure symptom and next observation

- **Failure symptom:** Azure Policy blocks an infrastructure deployment (AZ-003).
- **Next diagnostic observation:** Read the deny event: the policy assignment, its scope and the resource property that failed.

Failure scenario: A required-tag policy uses 'deny' but a key resource provider does not support tags on one resource type. Deployments of that type fail for every team. Testing initiatives in Sandbox first would have shown it.

Diagnostic order:

1. Check policy compliance and the denied operation's error details for the policy name.
2. List exemptions at the scope and their expiry dates.
3. Use Cost Management grouped by tag to find untagged spend.
4. List role assignments at management-group scope to find assignments to individuals.

## Proposed validation

Proposed: measure the four leadership indicators for one quarter in a test tenant before rollout. No outcomes have been measured; the problems and outcomes are illustrative.

## Rollback condition

If a new policy assignment blocks legitimate deployments, change its effect to audit while the definition is fixed.

## Design trade-off

Deny policies stop problems before they happen but can block legitimate work. The design starts new rules in audit mode, publishes exemption rules with expiry dates, and reviews exemptions monthly.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-003 | Azure Policy blocks infrastructure deployment |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Leadership's dashboard shows the share of spend with an owner tag, policy compliance per management group, time to vend a subscription, and the number of standing Owner assignments. |
| **Consultant:** impact, cost or continuity | Unowned spend, repeat audit findings, subscription sprawl and permanent admin rights each cost money or create risk. Which business problem each control solves and how leadership measures it. |
| **Architect:** alternative and deciding constraint | Current decision: Required tags and budgets, Azure Policy that denies non-compliant deployments, subscription vending into the management-group hierarchy, and RBAC to groups with privileged roles only through PIM. Alternative: Audit-only policies with manual follow-up. No blocked deployments, slower correction. The cost of one non-compliant deployment decides. A documented exception covers recovery-region deployments. |

<details>
<summary>Five interview questions</summary>

1. Why assign RBAC to groups instead of individuals?
2. When would you use audit instead of deny?
3. How do budgets and tags work together for chargeback?
4. What should the tenant root group contain, and why so little?
5. How do you handle exemptions without weakening governance?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
