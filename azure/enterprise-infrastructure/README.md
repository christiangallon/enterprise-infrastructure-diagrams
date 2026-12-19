# Azure Enterprise Infrastructure — diagram set

Eight editable draw.io diagrams. Each one has a `.drawio` source (open at https://app.diagrams.net, or with the VS Code "Draw.io Integration" extension) and a `.png` preview.

All eight describe one example enterprise platform built on the Azure landing zone model: a management-group hierarchy, a hub-and-spoke network in East US 2 with Central US as the paired DR region, Microsoft Entra ID for identity, and Zero Trust controls throughout. Names, address ranges and targets are illustrative.

| # | Diagram | Category | What it demonstrates |
|---|---|---|---|
| 01 | [Azure Enterprise Landing Zone](architecture/01-azure-enterprise-landing-zone.png) | Architecture | Enterprise cloud foundation: management groups, platform and application landing zones |
| 02 | [Hub-and-Spoke Networking](architecture/02-hub-and-spoke-networking.png) | Architecture | Centralized connectivity: hub firewall, gateways, peered spokes, route tables, private DNS |
| 03 | [Azure Identity Architecture](engineering/03-azure-identity-architecture.png) | Engineering | Entra ID sign-in, Conditional Access, RBAC scopes, PIM activation, managed identities |
| 04 | [Azure Zero Trust Architecture](architecture/04-azure-zero-trust-architecture.png) | Architecture | Identity and device signals → policy engine → apps, data, infrastructure, network; threat loop |
| 05 | [Azure Key Vault Integration](engineering/05-azure-key-vault-integration.png) | Engineering | Secretless access via managed identity + private endpoint, CMK, rotation, auditing |
| 06 | [Azure Bastion Architecture](engineering/06-azure-bastion-architecture.png) | Engineering | Secure admin access to private VMs: identity gate, AzureBastionSubnet NSG rules, peered spokes |
| 07 | [Azure Disaster Recovery](architecture/07-azure-disaster-recovery.png) | Architecture | Zones vs. paired region, per-tier replication and RPO, recovery tiers, failover runbook |
| 08 | [Azure Governance](consulting/08-azure-governance.png) | Consulting | Business problems → management groups, Azure Policy, subscription vending → measurable outcomes |

Icons are the official Azure architecture icons bundled with draw.io (`img/lib/azure2`).
