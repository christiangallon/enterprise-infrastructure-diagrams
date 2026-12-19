# 06 · Azure Bastion Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise Azure Infrastructure · [Back to the set](../README.md)

[![Azure Bastion Architecture](06-azure-bastion-architecture.png)](06-azure-bastion-architecture.png)

Files: [editable source](06-azure-bastion-architecture.drawio) · [SVG](06-azure-bastion-architecture.svg) · [PNG](06-azure-bastion-architecture.png) · [LinkedIn 4:5 version](../linkedin/06-azure-bastion-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Azure Policy denies public IPs on NICs in spoke subscriptions, and a weekly query confirms no VM NSG allows 3389 or 22 from any source but the Bastion subnet. |
| **Business consequence** | RDP or SSH open to the internet is one of the most common ways attackers get in. |
| **Architectural decision** | Bastion is the only resource with a public IP; admins pass Entra ID, Conditional Access and PIM first, and VM NSGs allow RDP and SSH only from 10.0.1.0/26. |

## Business problem

Admins need RDP and SSH to private VMs, including domain controllers. Jump boxes need patching and VPNs grant too much network access.

## Walkthrough

1. An admin on a managed device signs in to Entra ID; Conditional Access requires MFA and a compliant device.
2. The admin activates the eligible Virtual Machine Administrator Login role in PIM for 2 hours.
3. They open the Azure portal (HTML5 session) or the native client; only outbound HTTPS 443 leaves their network.
4. Azure Bastion (Standard, 2 to 50 scale units) in AzureBastionSubnet (10.0.1.0/26) terminates TLS.
5. Bastion opens RDP or SSH to the VM's private IP over the peering.
6. Spoke NSGs (prod-app 10.20.1.0/24, prod-data 10.21.1.0/24) allow 3389 and 22 only from 10.0.1.0/26 and deny the internet.
7. BastionAuditLogs go to Log Analytics; Premium can record sessions to storage.
8. Spoke-to-internet egress still goes through Azure Firewall.

## Design trade-off

Standard SKU adds the native client and scaling at a higher price than Basic. The design uses Standard because admins need the native client and file transfer; Premium recording is added only for tier-0 systems.

## Realistic failure

The NSG on AzureBastionSubnet is tightened and the GatewayManager inbound rule on 443 is removed. Bastion stops working during an incident. The required NSG rules are documented in the diagram and enforced by policy.

## Troubleshooting steps

1. Check the NSG on AzureBastionSubnet against the required inbound and outbound rules.
2. Confirm the admin has Reader on the VM, its NIC and the Bastion resource, plus the login role.
3. Check the VM NSG allows the port from 10.0.1.0/26 and that peering is connected.
4. Read BastionAuditLogs for the session attempt and its error.

## Proposed validation check

Proposed: in a test hub and spoke, confirm a Bastion session works and that a direct RDP attempt to the VM's private IP from another spoke is denied. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | NSG rules, RBAC for connecting, SKU features and audit logs. |
| **Consultant** | Removing internet-exposed RDP and SSH, and the cost compared with jump boxes. |
| **Architect** | Where admin access sits in the hub, and how it combines with PIM and Conditional Access. |

<details>
<summary>Five interview questions</summary>

1. Why must the Bastion subnet be named AzureBastionSubnet and be at least /26?
2. Which NSG rules does Bastion need to function?
3. What RBAC does an admin need to connect through Bastion?
4. How is Bastion different from JIT VM access?
5. When would you pay for Premium session recording?

</details>

<sub>Christian Gallon · Proposed design · example Azure platform · names, ranges and targets are illustrative. Nothing shown here has been deployed or measured.</sub>
