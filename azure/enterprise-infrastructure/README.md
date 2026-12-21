# 03 · Enterprise Azure Cloud Infrastructure & Operations Platform

Christian Gallon · Czar Financial Technologies · Fictional fintech case study

**Status:** Proposed design unless a view says otherwise. Simulated, mock, local and verified items are labelled separately; nothing here is a live deployment, and no performance, savings or customer impact has been measured. [Back to the gallery](../../README.md)

[![03 · cover: Azure Enterprise Landing Zone](architecture/01-azure-enterprise-landing-zone.png)](architecture/01-azure-enterprise-landing-zone.md)

## Business problem

Czar Financial Technologies (fictional) is migrating legacy services to Azure while designing a customer account application and a public information site. The team must reduce excessive access, make deployments repeatable, improve incident visibility, control spending and recover from regional failures. A recurring theme: a private dependency can be unreachable even though the application is healthy. The implementation reference `enterprise-azure-cloud-infrastructure` was not available to inspect, so every view is a proposed design and unverified service or region combinations are labelled as proposals.

## Workloads and exercise paths stay distinct

- **Workloads:** the AKS customer account application (09, 11–14), the VM scale set web app (10, 15–17), the hybrid network (02, 26, 27), the legacy two-tier VMs (06, 28) and the static information site (21, 22).
- **Exercise paths:** a Python standard-library exercise path that runs offline, and an Azure reference environment. Neither has been run for this gallery.
- Views 01–08 predate the case study; each page explains how it relates. Earlier view 03 uses different group names from the case study's access matrix.

## Recommended reading path

1. [01](architecture/01-azure-enterprise-landing-zone.md) · Azure Enterprise Landing Zone: the landing zone and who owns each subscription
2. [02](architecture/02-hub-and-spoke-networking.md) · Hub-and-Spoke Networking: how traffic moves between hub and spokes
3. [09](architecture/09-private-aks-cluster.md) · Private AKS Cluster: the private AKS cluster behind the customer application
4. [05](engineering/05-azure-key-vault-integration.md) · Azure Key Vault Integration: how workloads read secrets without storing them
5. [27](engineering/27-private-endpoint-dns.md) · Private Endpoint DNS: why a healthy application can still fail to reach a private dependency
6. [07](architecture/07-azure-disaster-recovery.md) · Azure Disaster Recovery: how the platform recovers from a regional failure

## Diagram index

Thirty linked views. Each has an editable `.drawio` source, an SVG and a 2× PNG, a 1080 × 1350 LinkedIn layout in [`linkedin/`](linkedin/), and a page with business impact, components, a numbered flow, the failure symptom and next observation, a proposed validation, a rollback condition, a trade-off, related tickets, three perspectives and five interview questions.

| Diagram | What it demonstrates |
|---|---|
| 01 · [Azure Enterprise Landing Zone](architecture/01-azure-enterprise-landing-zone.md) | Enterprise cloud foundation: management groups, platform and application landing zones *(earlier reference view)* |
| 02 · [Hub-and-Spoke Networking](architecture/02-hub-and-spoke-networking.md) | Centralized connectivity: hub firewall, gateways, peered spokes, route tables, private DNS *(earlier reference view)* |
| 03 · [Azure Identity Architecture](engineering/03-azure-identity-architecture.md) | Entra ID sign-in, Conditional Access, RBAC scopes, PIM activation, managed identities *(earlier reference view)* |
| 03a · [AZ-001 Identity Failure, Annotated](engineering/03a-az-001-identity-failure-annotated.md) | A separate annotated copy of view 03: where AZ-001 fails, from sign-in to the denied resource group *(simulated evidence review, not one of the thirty views)* |
| 04 · [Azure Zero Trust Architecture](architecture/04-azure-zero-trust-architecture.md) | Identity and device signals → policy engine → apps, data, infrastructure, network; threat loop *(earlier reference view)* |
| 05 · [Azure Key Vault Integration](engineering/05-azure-key-vault-integration.md) | Secretless access via managed identity + private endpoint, CMK, rotation, auditing *(earlier reference view)* |
| 06 · [Azure Bastion Architecture](engineering/06-azure-bastion-architecture.md) | Secure admin access to private VMs: identity gate, AzureBastionSubnet NSG rules, peered spokes *(earlier reference view)* |
| 07 · [Azure Disaster Recovery](architecture/07-azure-disaster-recovery.md) | Zones vs. paired region, per-tier replication and RPO, recovery tiers, failover runbook *(earlier reference view)* |
| 08 · [Azure Governance](consulting/08-azure-governance.md) | Business problems → management groups, Azure Policy, subscription vending → measurable outcomes *(earlier reference view)* |
| 09 · [Private AKS Cluster](architecture/09-private-aks-cluster.md) | Private API, Entra integration, zonal system pool, elastic user pool, private runner and ACR, with operator access separated from workload traffic. |
| 10 · [Highly Available Web App](architecture/10-highly-available-web-app.md) | HTTPS through Application Gateway WAF to zonal Linux VMs running NGINX and the application, with SQL and shared session storage. |
| 11 · [AKS Ingress and TLS](engineering/11-aks-ingress-and-tls.md) | Front Door Premium, WAF, a proposed private origin, Application Gateway and supported ingress, with TLS boundaries, probes and controller ownership. |
| 12 · [AKS Workload Identity](engineering/12-aks-workload-identity.md) | OIDC issuer, service account, federated subject, audience and CSI delivery, with pod identity separated from kubelet access. |
| 13 · [ACR Image Supply](engineering/13-acr-image-supply.md) | Scan, digest, private registry DNS, scoped pull identity and pod start, distinguishing image access failures from startup faults. |
| 14 · [Pod, Worker and Node Scaling](engineering/14-pod-worker-and-node-scaling.md) | Web and API HPA, queue-driven KEDA workers and node capacity, with missing metrics and a recovery signal. |
| 15 · [Application Gateway Health](engineering/15-application-gateway-health.md) | Listener, path rules, backend pool, health probe and return path, comparing a bad probe with an unavailable dependency. |
| 16 · [VM Scale Set Autoscaling](engineering/16-vm-scale-set-autoscaling.md) | The 3–10 web profile, 70% and 30% CPU thresholds, cooldown and zone loss, kept separate from the hybrid 2–10 example. |
| 17 · [Private SQL and Shared Sessions](engineering/17-private-sql-and-shared-sessions.md) | Database access and Azure Managed Redis sessions across VM replacements, with private DNS and distinct cache and SQL failures. |
| 18 · [Telemetry and Log Analytics](engineering/18-telemetry-and-log-analytics.md) | Diagnostic settings, agent collection rules, Container Insights, application telemetry, workspace tables and KQL consumers. |
| 19 · [Azure Monitor Alert Routing](engineering/19-azure-monitor-alert-routing.md) | Metric or log condition, evaluation window, alert instance, action group and a simulated notification destination. |
| 20 · [Cost Governance](consulting/20-cost-governance.md) | Environment tags, cost attribution, budget thresholds and owner review, with operational metrics kept apart from billing exports. |
| 21 · [Secure Static Website](architecture/21-secure-static-website.md) | DNS, Front Door Premium, managed TLS, WAF and a private Storage static website origin, with the separate blob upload endpoint. |
| 22 · [Cache Freshness and Release Verification](engineering/22-cache-freshness-and-release-verification.md) | A changed static asset from upload through origin verification, edge cache and browser response, comparing release identifiers. |
| 23 · [PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md) | Eligibility, approval, MFA, a proposed four-hour elevation, expiry and the audit path for an unexpected assignment. |
| 24 · [Terraform Validation Pipeline](engineering/24-terraform-validation-pipeline.md) | Read-only checks for formatting, local validation, mocked tests, TFLint and Checkov, separated from inactive cloud deployment examples. |
| 25 · [Federated Delivery and State](architecture/25-federated-delivery-and-state.md) | Proposed GitHub-to-Entra OIDC trust, distinct plan and apply roles, protected environments and the state-lock decision. |
| 26 · [Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md) | Office traffic through site-to-site VPN, BGP, gateway transit and inspected routes, with return traffic and a VPN outage. |
| 27 · [Private Endpoint DNS](engineering/27-private-endpoint-dns.md) | Office and spoke name resolution, forwarding path, zone links and the endpoint IP, with DNS checked separately from routing and authorization. |
| 28 · [Two-Tier Legacy Application](architecture/28-two-tier-legacy-application.md) | A public Standard Load Balancer, two private NGINX VMs, an internal API on 8080, health probes, NSGs and NAT egress. |
| 29 · [Backup and Restore](architecture/29-backup-and-restore.md) | Recovery Services vault policies, VM restore, SQL point-in-time recovery and versioned storage, verified with synthetic records. |
| 30 · [Regional Recovery Exercise](architecture/30-regional-recovery-exercise.md) | A timeline for VM replication, SQL promotion, AKS rebuild, application checks and DNS cutover, with recovery time and data loss calculated separately. |
| Featured · [AZ-005: private endpoint DNS resolution fails](featured/featured-az-005-private-endpoint-dns.md) | A healthy and an affected client beside the same private endpoint, each resolver hop traced, then route, transport and identity checks, and a control where DNS is right but access fails. |

## Labs from the version 3 plan

Three numbering systems are kept apart: **Lab** IDs identify architecture exercises, **AZ** IDs identify incidents, and **diagram** IDs identify gallery pages.

| Lab | Original name | Diagrams |
|---|---|---|
| Lab 01 | Identity & Access (Entra ID) | diagram 03, diagram 04, diagram 05, diagram 23 |
| Lab 02 | Production AKS Cluster | diagram 09, diagram 11, diagram 12, diagram 13, diagram 14 |
| Lab 03 | Highly Available Web App | diagram 10, diagram 15, diagram 16, diagram 17 |
| Lab 04 | Monitoring & Cost Control | diagram 18, diagram 19, diagram 20 |
| Lab 05 | Secure Static Website | diagram 21, diagram 22 |
| Lab 06 | Terraform CI/CD Pipeline | diagram 24, diagram 25 |
| Lab 07 | Azure Landing Zone | diagram 01, diagram 02, diagram 08 |
| Lab 08 | Hybrid Hub-and-Spoke | diagram 02, diagram 26, diagram 27 |
| Lab 09 | Two-Tier VNet + Bastion | diagram 06, diagram 28 |
| Lab 10 | Backup & Disaster Recovery | diagram 07, diagram 29, diagram 30 |

## Featured walkthrough

[![Featured walkthrough · AZ-005: private endpoint DNS resolution fails](featured/featured-az-005-private-endpoint-dns.png)](featured/featured-az-005-private-endpoint-dns.md)

AZ-005: a healthy client and an affected client beside the same private endpoint. Each resolver, forwarding hop, private zone, record and returned IP is traced, and the first question is whether the answer matches the expected private address. Only then come the route, transport and identity checks. A proposed control case has DNS correct but a separate access check failing. Records are synthetic and the learner's fix is left undisclosed.

## Ticket cross-reference

All 25 entries are kept. AZ numbers, Lab numbers and diagram numbers are independent; the diagram links are suggested mappings. No project source files were available, so each row is a clearly labelled scenario description. AZ-005, 006, 007, 011, 014, 017, 019, 021, 023 and 025 are planned offline exercises and stay labelled planned until local evidence confirms them. Exercises stay open; resolutions are left out of the gallery.

Practice briefs with acceptance checks for all 25 tickets: [ticket index](tickets.md).

| Ticket | Scenario | Diagrams | Source or status |
|---|---|---|---|
| AZ-001 | Engineer cannot access a resource group | [03](engineering/03-azure-identity-architecture.md), [03a](engineering/03a-az-001-identity-failure-annotated.md) | [`tickets/AZ-001`](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/blob/main/tickets/AZ-001/README.md) · Evidence reviewed in simulation; access not restored |
| AZ-002 | PIM activation fails | [23](architecture/23-pim-and-privileged-role-review.md) | Scenario description (no source file available) |
| AZ-003 | Azure Policy blocks infrastructure deployment | [08](consulting/08-azure-governance.md) | Scenario description (no source file available) |
| AZ-004 | Spoke VNet cannot communicate with shared services | [02](architecture/02-hub-and-spoke-networking.md) | Scenario description (no source file available) |
| AZ-005 | Private endpoint DNS resolution fails | [27](engineering/27-private-endpoint-dns.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. Featured walkthrough. |
| AZ-006 | Application Gateway reports unhealthy backends | [15](engineering/15-application-gateway-health.md), [10](architecture/10-highly-available-web-app.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-007 | AKS workload cannot retrieve Key Vault secrets | [12](engineering/12-aks-workload-identity.md), [05](engineering/05-azure-key-vault-integration.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-008 | Azure Firewall blocks legitimate application traffic | [26](architecture/26-hybrid-connectivity-and-firewall.md) | Scenario description (no source file available) |
| AZ-009 | Log Analytics stops receiving diagnostic logs | [18](engineering/18-telemetry-and-log-analytics.md) | Scenario description (no source file available) |
| AZ-010 | Production workload requires regional failover | [07](architecture/07-azure-disaster-recovery.md) | Scenario description (no source file available) · A live-scenario decision in a fictional outage. |
| AZ-011 | Terraform remote state becomes locked | [25](architecture/25-federated-delivery-and-state.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-012 | GitHub Actions OIDC authentication fails | [25](architecture/25-federated-delivery-and-state.md) | Scenario description (no source file available) |
| AZ-013 | Terraform deployment fails a Checkov security check | [24](engineering/24-terraform-validation-pipeline.md) | Scenario description (no source file available) |
| AZ-014 | AKS pods fail to autoscale | [14](engineering/14-pod-worker-and-node-scaling.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-015 | Container image fails to pull from ACR | [13](engineering/13-acr-image-supply.md) | Scenario description (no source file available) |
| AZ-016 | Azure Front Door returns HTTP 502 | [11](engineering/11-aks-ingress-and-tls.md), [21](architecture/21-secure-static-website.md) | Scenario description (no source file available) |
| AZ-017 | Static website serves outdated content | [22](engineering/22-cache-freshness-and-release-verification.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-018 | Linux VM becomes inaccessible through Bastion | [06](engineering/06-azure-bastion-architecture.md) | Scenario description (no source file available) |
| AZ-019 | Load balancer reports unhealthy NGINX servers | [28](architecture/28-two-tier-legacy-application.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-020 | Site-to-site VPN loses connectivity | [26](architecture/26-hybrid-connectivity-and-firewall.md) | Scenario description (no source file available) |
| AZ-021 | Development environment exceeds its monthly budget | [20](consulting/20-cost-governance.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-022 | Azure Monitor fails to trigger an alert | [19](engineering/19-azure-monitor-alert-routing.md) | Scenario description (no source file available) |
| AZ-023 | Unauthorized role assignment requires investigation | [23](architecture/23-pim-and-privileged-role-review.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. |
| AZ-024 | Virtual machine backup fails | [29](architecture/29-backup-and-restore.md) | Scenario description (no source file available) |
| AZ-025 | Regional disaster recovery exercise fails its recovery objectives | [30](architecture/30-regional-recovery-exercise.md) | Scenario description (no source file available) · Planned offline exercise; not yet confirmed by local evidence. Reviews a missed target after a drill. |

## Design details carried into the views

- Access matrix (proposed): Cloud-Admins eligible for scoped Owner; Cloud-Engineers Contributor on intended workload groups; Auditors subscription Reader with no secret access. Control-plane roles never imply Key Vault data access.
- AKS: a three-node system pool, a separate 3–10 user pool, three initial web and four API replicas, and a separate worker queue. Optional networking integrations are subject to service and region checks.
- Lab 03: the illustrative 10.20.0.0/16 network must be checked for overlap; scale out by two above sustained 70% CPU, scale in by one below sustained 30%, bounds 3–10, with a cooldown. The 500-user trace is a proposed offline simulation, never a live load test.
- Hybrid Lab 08 and isolated Lab 09 stay separate.
- Recovery: proposed RTO 60 minutes and RPO 15 minutes; VM replication objective about five minutes, kept separate. AZ-010 is a live-scenario decision; AZ-025 reviews a missed drill target.

## Discrepancies with the existing repository

- Earlier view 03 names the groups Platform-Admins, App1-Team and Ops-Team; the case study uses Cloud-Admins, Cloud-Engineers and Auditors. The diagram is kept; its page and view 23 state the case study's matrix.
- `enterprise-azure-cloud-infrastructure` was not available when these views were drawn. It has since been inspected for AZ-001 only (view 03a); the other ticket titles and paths are not yet reconciled with it.

## Legend and conventions

Blue solid arrows are the normal path, red dashed arrows a failure or denied path, green arrows recovery, grey dashed arrows a return path, purple dashed arrows control or approval, gold dotted arrows telemetry or evidence. Red-tinted cards are failure states, green cards healthy or verified-in-model states, gold cards decisions, and dashed cards proposed or unverified components. Identifiers are fictional.

<sub>Christian Gallon · Czar Financial Technologies · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
