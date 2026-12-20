# 06 · Azure Bastion Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** How does an administrator reach a legacy VM's private address without exposing it, and how is that separate from application traffic?

[![Azure Bastion Architecture](06-azure-bastion-architecture.png)](06-azure-bastion-architecture.png)

Files: [editable source](06-azure-bastion-architecture.drawio) · [SVG](06-azure-bastion-architecture.svg) · [PNG](06-azure-bastion-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/06-azure-bastion-architecture-linkedin.png)

> **Note:** Lab 09 · Two-Tier VNet + Bastion. This view predates the Czar Financial Technologies case study and shows a generic example platform. It is kept and extended in place. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so names, ranges and targets remain illustrative and every integration is a proposal until regional and service compatibility is verified.

## Business impact

Admins need RDP and SSH to private VMs, including domain controllers. Jump boxes need patching and VPNs grant too much network access. RDP or SSH open to the internet is one of the most common ways attackers get in.

## Components

| Component | Role in this view |
|---|---|
| Identity gate | Entra ID + Conditional Access: MFA, compliant device |
| PIM activation | VM Administrator Login for 2 hours |
| Azure Bastion | only resource with a public IP · terminates TLS |
| Private VM | NSG allows 3389 / 22 only from 10.0.1.0/26 |
| Audit | BastionAuditLogs: who, which VM, when |

## Numbered flow

1. An admin on a managed device signs in to Entra ID; Conditional Access requires MFA and a compliant device.
2. The admin activates the eligible Virtual Machine Administrator Login role in PIM for 2 hours.
3. They open the Azure portal (HTML5 session) or the native client; only outbound HTTPS 443 leaves their network.
4. Azure Bastion (Standard, 2 to 50 scale units) in AzureBastionSubnet (10.0.1.0/26) terminates TLS.
5. Bastion opens RDP or SSH to the VM's private IP over the peering.
6. Spoke NSGs (prod-app 10.20.1.0/24, prod-data 10.21.1.0/24) allow 3389 and 22 only from 10.0.1.0/26 and deny the internet.
7. BastionAuditLogs go to Log Analytics; Premium can record sessions to storage.
8. Spoke-to-internet egress still goes through Azure Firewall.

## Failure symptom and next observation

- **Failure symptom:** A Linux VM becomes inaccessible through Bastion (AZ-018).
- **Next diagnostic observation:** Check the VM NSG for SSH from the AzureBastionSubnet range, then the VM's own SSH service.

Failure scenario: The NSG on AzureBastionSubnet is tightened and the GatewayManager inbound rule on 443 is removed. Bastion stops working during an incident. The required NSG rules are documented in the diagram and enforced by policy.

Diagnostic order:

1. Check the NSG on AzureBastionSubnet against the required inbound and outbound rules.
2. Confirm the admin has Reader on the VM, its NIC and the Bastion resource, plus the login role.
3. Check the VM NSG allows the port from 10.0.1.0/26 and that peering is connected.
4. Read BastionAuditLogs for the session attempt and its error.

## Proposed validation

Proposed: in a test hub and spoke, confirm a Bastion session works and that a direct RDP attempt to the VM's private IP from another spoke is denied. Not run.

## Rollback condition

If an NSG change blocks Bastion, restore the previous rule; do not add a public IP to the VM.

## Design trade-off

Standard SKU adds the native client and scaling at a higher price than Basic. The design uses Standard because admins need the native client and file transfer; Premium recording is added only for tier-0 systems.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-018 | Linux VM becomes inaccessible through Bastion |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Azure Policy denies public IPs on NICs in spoke subscriptions, and a weekly query confirms no VM NSG allows 3389 or 22 from any source but the Bastion subnet. |
| **Consultant:** impact, cost or continuity | RDP or SSH open to the internet is one of the most common ways attackers get in. Removing internet-exposed RDP and SSH, and the cost compared with jump boxes. |
| **Architect:** alternative and deciding constraint | Current decision: Bastion is the only resource with a public IP; admins pass Entra ID, Conditional Access and PIM first, and VM NSGs allow RDP and SSH only from 10.0.1.0/26. Alternative: Just-in-time VM access with a public IP opened briefly. No Bastion cost, but a public endpoint exists while open. The number of admin sessions and the cost of Bastion decide. |

<details>
<summary>Five interview questions</summary>

1. Why must the Bastion subnet be named AzureBastionSubnet and be at least /26?
2. Which NSG rules does Bastion need to function?
3. What RBAC does an admin need to connect through Bastion?
4. How is Bastion different from JIT VM access?
5. When would you pay for Premium session recording?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
