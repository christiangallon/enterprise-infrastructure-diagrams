# 28 · Two-Tier Legacy Application

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Can the public load balancer reach both NGINX VMs, and can only they reach the internal API on 8080?

[![Two-Tier Legacy Application](28-two-tier-legacy-application.png)](28-two-tier-legacy-application.png)

Files: [editable source](28-two-tier-legacy-application.drawio) · [SVG](28-two-tier-legacy-application.svg) · [PNG](28-two-tier-legacy-application.png) · [LinkedIn 1080 × 1350](../linkedin/28-two-tier-legacy-application-linkedin.png)

> **Note:** Lab 09 · Two-Tier VNet + Bastion.

## Business impact

A legacy application moved as-is must keep working while the team learns Azure. AZ-019 shows both NGINX servers unhealthy and the site down.

## Components

| Component | Role in this view |
|---|---|
| Client | HTTP/HTTPS |
| Standard Load Balancer | public frontend, probe :80 |
| NGINX VMs ×2 | private IPs |
| NSG: API subnet | 8080 from web subnet only |
| Internal API :8080 |  |
| Probe fails | NSG blocks AzureLoadBalancer tag |
| NAT gateway | outbound only |
| Bastion (view 06) | admin path, separate |

## Numbered flow

1. Clients reach a public Standard Load Balancer frontend.
2. The load balancer probes port 80 on two NGINX VMs with private IPs.
3. NGINX calls the internal API on 8080.
4. The API subnet's NSG allows 8080 only from the web subnet.
5. Outbound internet access goes through a NAT gateway.
6. If the web NSG blocks the AzureLoadBalancer service tag, probes fail and both VMs drop out.
7. Administration uses Bastion (view 06), never the load balancer.

## Failure symptom and next observation

- **Failure symptom:** The load balancer reports both NGINX servers unhealthy.
- **Next diagnostic observation:** Check the web subnet NSG for an inbound allow from the AzureLoadBalancer tag on the probe port, then test NGINX locally on one VM.

## Proposed validation

Proposed: review NSG rules against the probe port, and Network Watcher IP flow verify for the probe source. Planned exercise AZ-019; not run.

## Rollback condition

If an NSG change breaks probes, restore the previous rule set.

## Design trade-off

Lifting the application as-is is fast and low-risk but keeps VM patching. The design accepts it as a first migration step.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-019 | Load balancer reports unhealthy NGINX servers |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: NSG effective rules for the probe port and a local request to NGINX. |
| **Consultant:** impact, cost or continuity | A safe lift-and-shift moves the service to Azure without a rewrite. |
| **Architect:** alternative and deciding constraint | An alternative is App Service for the web tier. Less patching, but needs code and configuration changes. The legacy application's dependencies decide. |

<details>
<summary>Five interview questions</summary>

1. Why must the NSG allow the AzureLoadBalancer tag?
2. Why is the API on a separate subnet?
3. What does the NAT gateway provide?
4. Why is this network isolated from the hybrid hub?
5. When would you move the web tier to App Service?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
