# 02 · Hub-and-Spoke Networking

**Status:** Proposed design · **Category:** Architecture · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Hub-and-Spoke Networking](02-hub-and-spoke-networking.png)](02-hub-and-spoke-networking.png)

Files: [editable source](02-hub-and-spoke-networking.drawio) · [SVG](02-hub-and-spoke-networking.svg) · [PNG](02-hub-and-spoke-networking.png) · [LinkedIn 4:5 version](../linkedin/02-hub-and-spoke-networking-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Network Watcher's effective routes on a spoke VM must show 0.0.0.0/0 to 10.0.1.4; a script checks every spoke subnet and alerts on any other next hop. |
| **Business consequence** | If a spoke can reach the internet or another spoke directly, the firewall cannot see or stop it. |
| **Architectural decision** | Spokes peer only to the hub, every spoke subnet sends 0.0.0.0/0 to the firewall (10.0.1.4), and shared services live once in the hub. |

## Business problem

Several workloads need on-premises access, internet egress and admin access. Building that in every VNet is expensive and inconsistent, and nobody can see all the traffic.

## Walkthrough

1. The hub VNet (10.0.0.0/16) sits in the Connectivity subscription in East US 2.
2. GatewaySubnet (10.0.0.0/27) holds the ExpressRoute gateway (primary path) and the VPN gateway (IPsec backup) to on-premises (172.16.0.0/12).
3. AzureFirewallSubnet (10.0.1.0/26) holds Azure Firewall Premium at 10.0.1.4, with a Firewall Policy of network, FQDN and TLS rules.
4. AzureBastionSubnet (10.0.2.0/26) holds Azure Bastion, so admins reach VMs in any peered spoke without public IPs.
5. A DNS Private Resolver and private DNS zones linked to the hub resolve privatelink names for Azure and on-premises.
6. Spokes (Prod 10.10.0.0/16, Non-prod 10.20.0.0/16, Identity 10.1.0.0/24) peer to the hub.
7. Each spoke's route table sends 0.0.0.0/0 to 10.0.1.4, so egress and spoke-to-spoke traffic pass through the firewall.
8. Public ingress to Prod comes through Application Gateway with WAF; DDoS Network Protection covers hub and spokes.

## Design trade-off

Sending all traffic through one firewall gives central inspection and logging, but adds latency, cost and a shared dependency. The design uses Firewall Premium with zone redundancy and accepts the cost for one point of control.

## Realistic failure

A new spoke subnet is created without the route table. Its VMs reach the internet through Azure's default outbound path, bypassing the firewall. Azure Policy requiring a route table on every spoke subnet would have denied it.

## Troubleshooting steps

1. Check effective routes on the VM's NIC with Network Watcher.
2. Run a connection troubleshoot test from the VM to the destination.
3. Search Azure Firewall logs for the source IP to see whether traffic reached the firewall and which rule matched.
4. Confirm the peering settings (allow forwarded traffic, use remote gateways) on both sides.

## Proposed validation check

Proposed: from a test VM in each spoke, confirm internet egress is SNATed by the firewall and that a direct connection to another spoke is denied. Not run; ranges are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Subnet sizes, UDRs, peering flags, firewall rules and DNS resolution. |
| **Consultant** | The cost of central inspection compared with the risk of unmonitored traffic. |
| **Architect** | Address planning, where shared services belong and how the hub scales to more regions. |

<details>
<summary>Five interview questions</summary>

1. Why is VNet peering not transitive, and why does that help here?
2. What does the 0.0.0.0/0 → 10.0.1.4 route achieve?
3. Why do Azure Firewall and Bastion need dedicated, named subnets?
4. How do private DNS zones work with private endpoints in spokes?
5. When would you choose Virtual WAN instead of a self-built hub?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
