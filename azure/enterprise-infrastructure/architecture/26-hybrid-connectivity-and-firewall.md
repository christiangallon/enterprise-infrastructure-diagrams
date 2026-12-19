# 26 · Hybrid Connectivity and Firewall

**Status:** Proposed design · **Category:** Architecture · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Does office traffic reach the spoke through the firewall, and does the reply come back the same way?

[![Hybrid Connectivity and Firewall](26-hybrid-connectivity-and-firewall.png)](26-hybrid-connectivity-and-firewall.png)

Files: [editable source](26-hybrid-connectivity-and-firewall.drawio) · [SVG](26-hybrid-connectivity-and-firewall.svg) · [PNG](26-hybrid-connectivity-and-firewall.png) · [LinkedIn 1080 × 1350](../linkedin/26-hybrid-connectivity-and-firewall-linkedin.png)

> **Note:** Lab 08 · Hybrid Hub-and-Spoke.

## Business impact

Legacy services still depend on the office network during migration. A tunnel outage (AZ-020) or a firewall block (AZ-008) stops back-office work.

## Components

| Component | Role in this view |
|---|---|
| Office 192.168.10.0/24 | fictional |
| VPN gateway | BGP, gateway transit |
| Azure Firewall | inspects office ↔ spoke |
| Spoke route table | office prefix → firewall |
| Workload | private IP |
| Return path | via firewall, not gateway |
| Asymmetric route | reply bypasses firewall, dropped |
| VPN down | BGP routes withdrawn (AZ-020) |
| Firewall deny | rule missing (AZ-008) |

## Numbered flow

1. Office traffic from a fictional 192.168.10.0/24 enters over site-to-site VPN; BGP advertises routes.
2. Gateway transit lets peered spokes use the hub's gateway; peering itself is not transitive.
3. A route on the gateway subnet sends spoke-bound traffic to the firewall.
4. The spoke's route table sends the office prefix back to the firewall, more specific than the BGP route.
5. The workload receives the request on its private IP.
6. Replies return through the firewall.
7. Without the spoke route, replies bypass the firewall and are dropped as asymmetric.
8. A missing firewall rule denies legitimate traffic; a tunnel drop withdraws the routes.

## Failure symptom and next observation

- **Failure symptom:** Office users cannot reach a spoke application; the spoke can reach the internet.
- **Next diagnostic observation:** Check the VPN connection status and BGP-learned routes first, then the firewall logs for denies on that flow.

## Proposed validation

Proposed: Network Watcher next-hop checks for both directions and a review of firewall rules for the flow. Not run.

## Rollback condition

If a route change causes asymmetry, restore the previous route table.

## Design trade-off

Inspecting office traffic adds firewall cost and latency but gives one place to log and control it.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-008 | Azure Firewall blocks legitimate application traffic |
| AZ-020 | Site-to-site VPN loses connectivity |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: next hop in both directions and firewall log entries. |
| **Consultant:** impact, cost or continuity | Reliable hybrid access keeps legacy business processes running during migration. |
| **Architect:** alternative and deciding constraint | An alternative is ExpressRoute for predictable bandwidth. More cost and lead time. Bandwidth and latency requirements decide. Lab 09's isolated network is a separate design without hybrid connectivity. |

## Evidence boundary

Private endpoints accept inbound connections from the hub and office; App Service outbound VNet integration is a different, outbound-only feature. Do not confuse them when tracing hybrid flows.

<details>
<summary>Five interview questions</summary>

1. Why must the return path pass through the firewall?
2. What does gateway transit do?
3. Why is peering non-transitive, and how does that matter here?
4. How does route specificity decide the path?
5. How do you tell a VPN outage from a firewall deny?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
