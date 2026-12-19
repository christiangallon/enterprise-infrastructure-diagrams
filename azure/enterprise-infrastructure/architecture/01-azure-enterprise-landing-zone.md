# 01 · Azure Enterprise Landing Zone

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Who owns each subscription, and where do management, connectivity and shared services live?

[![Azure Enterprise Landing Zone](01-azure-enterprise-landing-zone.png)](01-azure-enterprise-landing-zone.png)

Files: [editable source](01-azure-enterprise-landing-zone.drawio) · [SVG](01-azure-enterprise-landing-zone.svg) · [PNG](01-azure-enterprise-landing-zone.png) · [LinkedIn 1080 × 1350](../linkedin/01-azure-enterprise-landing-zone-linkedin.png)

> **Note:** Lab 07 · Azure Landing Zone. This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified.

## Business impact

An example enterprise is moving many applications to Azure. It needs each new workload to start with the same identity, network, security and logging controls, without the platform team building each one by hand. Without a shared foundation, every team builds its own network, logging and access model, and audits find the same gaps in each.

## Components

| Component | Role in this view |
|---|---|
| Tenant + Enterprise root | allowed regions, required tags, Defender on, central logs |
| Platform | Identity, Management, Connectivity subscriptions |
| Landing zones | Corp (private) and Online (public) subscriptions |
| Sandbox + Decommissioned | budget-capped experiments · deny-all retirement |
| Subscription vending | pipeline creates the subscription with the baseline |

## Numbered flow

1. The Entra ID tenant root holds an Enterprise intermediate root with org-wide policy: allowed regions, required tags, Defender for Cloud on, diagnostics to central Log Analytics.
2. The Platform management group holds three subscriptions managed only by the platform team.
3. Identity: Entra Domain Services, Entra Connect, a Key Vault and backups for legacy directory needs (spoke 10.1.0.0/24).
4. Management: the central Log Analytics workspace (90 days), Azure Monitor, Defender for Cloud, Microsoft Sentinel and Update Manager.
5. Connectivity: the hub VNet (10.0.0.0/16) with Azure Firewall Premium, ExpressRoute and VPN gateways, Azure Bastion and private DNS zones.
6. Landing zones: Corp subscriptions for internal apps (spoke 10.10.0.0/16, private endpoints only) and Online subscriptions for public apps (10.20.0.0/16, behind Front Door and WAF).
7. Sandbox subscriptions have a budget cap and no hub peering; Decommissioned subscriptions are denied everything and deleted after 90 days.
8. Subscription vending: a workload request runs a Bicep or Terraform pipeline that creates the subscription in the right management group with the baseline applied.

## Failure symptom and next observation

- **Failure symptom:** A new workload is deployed into the wrong subscription and inherits the wrong policies.
- **Next diagnostic observation:** Read the subscription's management group path and the policy assignments it inherits.

Failure scenario: A team creates a subscription directly in the portal. It lands under the tenant root group, outside Landing zones, so it has no deny-public-IP policy and no hub peering. A policy alert on subscriptions outside the hierarchy, and the vending pipeline as the only way in, fix the cause.

Diagnostic order:

1. Check the subscription's management group path in the portal or with Azure Resource Graph.
2. List effective policy assignments and exemptions at the subscription scope.
3. Look at the policy compliance details for the resource that was denied or allowed unexpectedly.
4. Check the vending pipeline run for the subscription to see which baseline steps succeeded.

## Proposed validation

Proposed: in a test tenant, vend one Corp subscription and confirm that creating a public IP is denied and that diagnostics reach the central workspace. Not run; names and ranges are illustrative.

## Rollback condition

If a subscription is placed under the wrong management group, move it back before any workload is deployed into it.

## Design trade-off

Strict inheritance makes every landing zone compliant from day one, but an overly strict policy at the Enterprise root blocks teams everywhere at once. The design tests new policies in audit mode in Sandbox before switching them to deny.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Azure Policy compliance is reported per management group; a new subscription is only handed over once it shows compliant for the baseline initiative. |
| **Consultant:** impact, cost or continuity | Without a shared foundation, every team builds its own network, logging and access model, and audits find the same gaps in each. How fast teams get a compliant subscription and how the model answers audit questions. |
| **Architect:** alternative and deciding constraint | Current decision: One Entra ID tenant, a management-group hierarchy that carries policy and RBAC by inheritance, platform subscriptions owned by a central team, and landing zones created by a vending pipeline. Alternative: A flat structure with one subscription per environment and no landing-zone hierarchy. Faster to start, harder to govern as workloads grow. The number of teams and regulated workloads decides. |

<details>
<summary>Five interview questions</summary>

1. Why assign policy to management groups instead of subscriptions?
2. What is the difference between Corp and Online landing zones?
3. What belongs in the Platform subscriptions, and who owns them?
4. How would you roll out a new deny policy safely?
5. What does subscription vending give you over manual creation?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
