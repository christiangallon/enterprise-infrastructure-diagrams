# Enterprise Azure Cloud Infrastructure & Operations Platform · Practice ticket index

[Back to the overview](README.md)

**Czar Financial Technologies** · Christian Gallon · Fictional fintech case study

Czar is migrating workloads to Azure. Start by separating name resolution from network reachability and resource authorization. In the recovery exercises, the proposed service targets are 60 minutes to restore service (RTO) and 15 minutes of tolerable data loss (RPO).

The ten priority offline exercises are AZ-005, AZ-006, AZ-007, AZ-011, AZ-014, AZ-017, AZ-019, AZ-021, AZ-023 and AZ-025. AZ-010 asks for a decision during a fictional outage. AZ-025 reviews a drill afterward. Lab, ticket and diagram numbers are independent.

**Start here**  [AZ-005](#az-005) → [AZ-007](#az-007) → [AZ-025](#az-025)

| Track | Tickets |
| --- | ---: |
| Identity and governance | 4 |
| Networking and delivery | 9 |
| AKS and containers | 3 |
| Infrastructure automation | 3 |
| Monitoring and cost | 3 |
| Business continuity | 3 |
| **Total** | **25** |

## Ticket index

Select a ticket to read its brief. Diagram links open the diagram pages in this gallery; the [gallery guide](#gallery-guide) lists the tickets for each view. All scenarios use synthetic data. Acceptance checks describe the evidence needed to close an exercise.

| Ticket | Scenario | Track | Origin | Diagram | Status |
| --- | --- | --- | --- | --- | --- |
| [AZ-001](#az-001) | Engineer cannot access a resource group | Identity and governance | Project plan | [03 · Azure Identity Architecture](engineering/03-azure-identity-architecture.md) · [03a · annotated](engineering/03a-az-001-identity-failure-annotated.md) | Open for practice |
| [AZ-002](#az-002) | PIM activation fails | Identity and governance | Project plan | [23 · PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md) | Open for practice |
| [AZ-003](#az-003) | Azure Policy blocks infrastructure deployment | Identity and governance | Project plan | [08 · Azure Governance](consulting/08-azure-governance.md) | Open for practice |
| [AZ-004](#az-004) | Spoke VNet cannot communicate with shared services | Networking and delivery | Project plan | [02 · Hub-and-Spoke Networking](architecture/02-hub-and-spoke-networking.md) | Open for practice |
| [AZ-005](#az-005) | Private endpoint DNS resolution fails | Networking and delivery | Project plan | [27 · Private Endpoint DNS](engineering/27-private-endpoint-dns.md) | Open for practice |
| [AZ-006](#az-006) | Application Gateway reports unhealthy backends | Networking and delivery | Project plan | [15 · Application Gateway Health](engineering/15-application-gateway-health.md) · [10 · Highly Available Web App](architecture/10-highly-available-web-app.md) | Open for practice |
| [AZ-007](#az-007) | AKS workload cannot retrieve Key Vault secrets | AKS and containers | Project plan | [12 · AKS Workload Identity](engineering/12-aks-workload-identity.md) · [05 · Azure Key Vault Integration](engineering/05-azure-key-vault-integration.md) | Open for practice |
| [AZ-008](#az-008) | Azure Firewall blocks legitimate application traffic | Networking and delivery | Project plan | [26 · Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md) | Open for practice |
| [AZ-009](#az-009) | Log Analytics stops receiving diagnostic logs | Monitoring and cost | Project plan | [18 · Telemetry and Log Analytics](engineering/18-telemetry-and-log-analytics.md) | Open for practice |
| [AZ-010](#az-010) | Production workload requires regional failover | Business continuity | Project plan | [07 · Azure Disaster Recovery](architecture/07-azure-disaster-recovery.md) | Open for practice |
| [AZ-011](#az-011) | Terraform remote state becomes locked | Infrastructure automation | Project plan | [25 · Federated Delivery and State](architecture/25-federated-delivery-and-state.md) | Open for practice |
| [AZ-012](#az-012) | GitHub Actions OIDC authentication fails | Infrastructure automation | Project plan | [25 · Federated Delivery and State](architecture/25-federated-delivery-and-state.md) | Open for practice |
| [AZ-013](#az-013) | Terraform deployment fails a Checkov security check | Infrastructure automation | Project plan | [24 · Terraform Validation Pipeline](engineering/24-terraform-validation-pipeline.md) | Open for practice |
| [AZ-014](#az-014) | AKS pods fail to autoscale | AKS and containers | Project plan | [14 · Pod, Worker and Node Scaling](engineering/14-pod-worker-and-node-scaling.md) | Open for practice |
| [AZ-015](#az-015) | Container image fails to pull from ACR | AKS and containers | Project plan | [13 · ACR Image Supply](engineering/13-acr-image-supply.md) | Open for practice |
| [AZ-016](#az-016) | Azure Front Door returns HTTP 502 | Networking and delivery | Project plan | [11 · AKS Ingress and TLS](engineering/11-aks-ingress-and-tls.md) · [21 · Secure Static Website](architecture/21-secure-static-website.md) | Open for practice |
| [AZ-017](#az-017) | Static website serves outdated content | Networking and delivery | Project plan | [22 · Cache Freshness and Release Verification](engineering/22-cache-freshness-and-release-verification.md) | Open for practice |
| [AZ-018](#az-018) | Linux VM becomes inaccessible through Bastion | Networking and delivery | Project plan | [06 · Azure Bastion Architecture](engineering/06-azure-bastion-architecture.md) | Open for practice |
| [AZ-019](#az-019) | Load balancer reports unhealthy NGINX servers | Networking and delivery | Project plan | [28 · Two-Tier Legacy Application](architecture/28-two-tier-legacy-application.md) | Open for practice |
| [AZ-020](#az-020) | Site-to-site VPN loses connectivity | Networking and delivery | Project plan | [26 · Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md) | Open for practice |
| [AZ-021](#az-021) | Development environment exceeds its monthly budget | Monitoring and cost | Project plan | [20 · Cost Governance](consulting/20-cost-governance.md) | Open for practice |
| [AZ-022](#az-022) | Azure Monitor fails to trigger an alert | Monitoring and cost | Project plan | [19 · Azure Monitor Alert Routing](engineering/19-azure-monitor-alert-routing.md) | Open for practice |
| [AZ-023](#az-023) | Unauthorized role assignment requires investigation | Identity and governance | Project plan | [23 · PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md) | Open for practice |
| [AZ-024](#az-024) | Virtual machine backup fails | Business continuity | Project plan | [29 · Backup and Restore](architecture/29-backup-and-restore.md) | Open for practice |
| [AZ-025](#az-025) | Regional disaster recovery exercise fails its recovery objectives | Business continuity | Project plan | [30 · Regional Recovery Exercise](architecture/30-regional-recovery-exercise.md) | Open for practice |

## Ticket briefs

For each exercise, save a redacted comparison or decision record. Explain the business impact, the evidence that distinguishes likely causes and the trade-off behind your recommendation. Mark a ticket complete only when the acceptance check has supporting evidence.

### AZ-001

**Engineer cannot access a resource group**<br>
Evidence review · Open for practice

**Scenario**<br>
An engineer is denied even read access to the workload resource group, while a colleague on the same team can deploy.

**Investigate**<br>
Compare tenant, signed-in principal, inherited role assignments and the exact action at the target scope.

**Acceptance check**<br>
The model permits the approved workload change and denies the same operation in a neighboring group.

[03 · Azure Identity Architecture](engineering/03-azure-identity-architecture.md) · [03a · AZ-001 Identity Failure, Annotated](engineering/03a-az-001-identity-failure-annotated.md)<br>
Implementation: [ticket](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/blob/main/tickets/AZ-001/README.md) · [incident report](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/blob/main/tickets/AZ-001/incident-report.md)<br>
[Back to ticket index](#ticket-index)

### AZ-002

**PIM activation fails**<br>
Evidence review · Open for practice

**Scenario**<br>
An eligible administrator cannot activate a temporary role for a maintenance window.

**Investigate**<br>
Trace eligibility, requested scope, authentication, approval and activation time against the planned PIM policy.

**Acceptance check**<br>
A complete request activates only for the approved window. Missing approval and an expired assignment both deny access.

[23 · PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md)<br>
[Back to ticket index](#ticket-index)

### AZ-003

**Azure Policy blocks infrastructure deployment**<br>
Evidence review · Open for practice

**Scenario**<br>
A deployment is denied even though the engineer has Contributor access.

**Investigate**<br>
Match the policy assignment and effect to the resource properties in a synthetic deployment error.

**Acceptance check**<br>
A compliant request passes the same policy that still denies the original fixture. Record the property that changed.

[08 · Azure Governance](consulting/08-azure-governance.md)<br>
[Back to ticket index](#ticket-index)

### AZ-004

**Spoke VNet cannot communicate with shared services**<br>
Evidence review · Open for practice

**Scenario**<br>
A new spoke cannot reach the central service used for reconciliation.

**Investigate**<br>
Trace forward and return routes, peering settings and firewall decisions. Check for an assumption that traffic can cross two peerings automatically.

**Acceptance check**<br>
Document both directions for the intended flow and show that an unrelated spoke remains isolated.

[02 · Hub-and-Spoke Networking](architecture/02-hub-and-spoke-networking.md)<br>
[Back to ticket index](#ticket-index)

### AZ-005

**Private endpoint DNS resolution fails**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
Two clients query the same private service. One receives the expected private IP and the other receives a public address.

**Investigate**<br>
Compare resolver choice, forwarding path, private zone visibility and the final record. Check the address before testing transport or identity.

**Acceptance check**<br>
Both intended clients resolve to the expected private IP. A third fixture resolves correctly but fails authorization, proving the checks are separate.

[27 · Private Endpoint DNS](engineering/27-private-endpoint-dns.md)<br>
[Back to ticket index](#ticket-index)

### AZ-006

**Application Gateway reports unhealthy backends**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
Application Gateway removes backends that work when tested directly.

**Investigate**<br>
Compare probe host, path, port, protocol and expected response with a local backend stub.

**Acceptance check**<br>
The intended host and path pass. A wrong host and an unready backend fail for distinguishable reasons.

[15 · Application Gateway Health](engineering/15-application-gateway-health.md) · [10 · Highly Available Web App](architecture/10-highly-available-web-app.md)<br>
[Back to ticket index](#ticket-index)

### AZ-007

**AKS workload cannot retrieve Key Vault secrets**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
An AKS workload starts but cannot retrieve a specific Key Vault secret.

**Investigate**<br>
Trace the service account, token issuer, subject, audience and vault data permissions. Check private connectivity separately.

**Acceptance check**<br>
The authorized workload can read the designated mock secret. Another service account and an unrelated secret remain denied.

[12 · AKS Workload Identity](engineering/12-aks-workload-identity.md) · [05 · Azure Key Vault Integration](engineering/05-azure-key-vault-integration.md)<br>
[Back to ticket index](#ticket-index)

### AZ-008

**Azure Firewall blocks legitimate application traffic**<br>
Evidence review · Open for practice

**Scenario**<br>
A firewall change interrupts a legitimate outbound payment integration.

**Investigate**<br>
Compare source subnet, destination name, protocol, rule ordering and the logged decision for one request.

**Acceptance check**<br>
An approved flow passes the proposed rule set while an unrelated destination and port remain blocked.

[26 · Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md)<br>
[Back to ticket index](#ticket-index)

### AZ-009

**Log Analytics stops receiving diagnostic logs**<br>
Evidence review · Open for practice

**Scenario**<br>
The operations team sees a sudden gap in resource logs after a workspace migration.

**Investigate**<br>
Compare diagnostic categories, destination ID, event timestamps and query scope before blaming ingestion.

**Acceptance check**<br>
Locate a tagged sample event in the intended workspace and show where the missing interval begins and ends.

[18 · Telemetry and Log Analytics](engineering/18-telemetry-and-log-analytics.md)<br>
[Back to ticket index](#ticket-index)

### AZ-010

**Production workload requires regional failover**<br>
Tabletop · Open for practice

**Scenario**<br>
The primary region is unavailable and the service owner must decide whether to fail over.

**Investigate**<br>
Assess replication age, secondary readiness, write ownership and the time left against the proposed 60-minute RTO and 15-minute RPO.

**Acceptance check**<br>
Record a go or hold decision, the accountable lead and the conditions for safe failback. Escalate a recovery point outside the agreed limit.

[07 · Azure Disaster Recovery](architecture/07-azure-disaster-recovery.md)<br>
[Back to ticket index](#ticket-index)

### AZ-011

**Terraform remote state becomes locked**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
A staging pipeline stalls while trying to obtain the remote state lease.

**Investigate**<br>
Compare the state blob key, lease record and job timeline. Distinguish a running writer from an interrupted job.

**Acceptance check**<br>
The model prevents simultaneous writes and allows the queued job after release. Uncertain ownership triggers review.

[25 · Federated Delivery and State](architecture/25-federated-delivery-and-state.md)<br>
[Back to ticket index](#ticket-index)

### AZ-012

**GitHub Actions OIDC authentication fails**<br>
Evidence review · Open for practice

**Scenario**<br>
A GitHub Actions deployment cannot exchange its OIDC token after a change to the environment name.

**Investigate**<br>
Compare synthetic issuer, subject and audience values against the expected federated credential and intended branch or environment.

**Acceptance check**<br>
The intended identity matches its trust conditions and a pull request from an unapproved context fails.

[25 · Federated Delivery and State](architecture/25-federated-delivery-and-state.md)<br>
[Back to ticket index](#ticket-index)

### AZ-013

**Terraform deployment fails a Checkov security check**<br>
Evidence review · Open for practice

**Scenario**<br>
A pull request proposes storage settings that violate the project’s Checkov rule.

**Investigate**<br>
Compare the finding ID and affected resource with the expected Terraform module defaults.

**Acceptance check**<br>
A compliant fixture passes the enabled rule. The original insecure fixture still blocks the validation gate.

[24 · Terraform Validation Pipeline](engineering/24-terraform-validation-pipeline.md)<br>
[Back to ticket index](#ticket-index)

### AZ-014

**AKS pods fail to autoscale**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
API requests back up while the web pods appear lightly loaded.

**Investigate**<br>
Separate the API metric from web traffic, worker queue depth and node availability. Inspect the scaling target and resource requests.

**Acceptance check**<br>
A time series shows API replicas responding to demand within bounds. Missing metrics trigger a separate diagnosis from insufficient node capacity.

[14 · Pod, Worker and Node Scaling](engineering/14-pod-worker-and-node-scaling.md)<br>
[Back to ticket index](#ticket-index)

### AZ-015

**Container image fails to pull from ACR**<br>
Evidence review · Open for practice

**Scenario**<br>
An AKS deployment cannot retrieve its expected image from Azure Container Registry.

**Investigate**<br>
Compare the image digest, registry DNS result, network path and kubelet pull identity with the workload identity used inside the pod.

**Acceptance check**<br>
A model accepts an existing image for the approved pull identity and distinguishes a missing digest from denied access.

[13 · ACR Image Supply](engineering/13-acr-image-supply.md)<br>
[Back to ticket index](#ticket-index)

### AZ-016

**Azure Front Door returns HTTP 502**<br>
Evidence review · Open for practice

**Scenario**<br>
Front Door returns 502 while a direct request to the origin succeeds.

**Investigate**<br>
Compare the origin hostname, host header, certificate name and backend response along the routed request path.

**Acceptance check**<br>
The expected host returns the correct page in a proxy fixture. A certificate-name mismatch still fails validation.

[11 · AKS Ingress and TLS](engineering/11-aks-ingress-and-tls.md) · [21 · Secure Static Website](architecture/21-secure-static-website.md)<br>
[Back to ticket index](#ticket-index)

### AZ-017

**Static website serves outdated content**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
A release succeeds at the origin but users still load an old static page.

**Investigate**<br>
Compare release markers, cached headers, asset names and expiry times at the origin and edge.

**Acceptance check**<br>
The new page and its matching assets appear after the modeled refresh. A stale combination fails the release check.

[22 · Cache Freshness and Release Verification](engineering/22-cache-freshness-and-release-verification.md)<br>
[Back to ticket index](#ticket-index)

### AZ-018

**Linux VM becomes inaccessible through Bastion**<br>
Evidence review · Open for practice

**Scenario**<br>
An operator opens Bastion but cannot start an SSH session to a private Linux VM.

**Investigate**<br>
Trace the operator’s access, target private IP, subnet rules, SSH listener and guest login result in sequence.

**Acceptance check**<br>
The authorized Bastion path reaches the mock host. Direct public SSH stays unavailable and a rejected guest login is distinguishable.

[06 · Azure Bastion Architecture](engineering/06-azure-bastion-architecture.md)<br>
[Back to ticket index](#ticket-index)

### AZ-019

**Load balancer reports unhealthy NGINX servers**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
A load balancer removes both NGINX instances in the legacy application tier.

**Investigate**<br>
Compare the health probe protocol and port with the NGINX listener, backend membership and network rules.

**Acceptance check**<br>
Two healthy fixtures join the pool. When one stops serving, only the healthy instance receives traffic.

[28 · Two-Tier Legacy Application](architecture/28-two-tier-legacy-application.md)<br>
[Back to ticket index](#ticket-index)

### AZ-020

**Site-to-site VPN loses connectivity**<br>
Evidence review · Open for practice

**Scenario**<br>
The branch office loses access to a workload even though the VPN tunnel reports connected.

**Investigate**<br>
Compare address ranges, advertised prefixes, effective next hops and the return route across the hybrid network.

**Acceptance check**<br>
A route matrix shows the authorized branch prefix working in both directions and identifies the failure for a missing return route.

[26 · Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md)<br>
[Back to ticket index](#ticket-index)

### AZ-021

**Development environment exceeds its monthly budget**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
Development costs exceed the monthly target after a temporary environment remains in use.

**Investigate**<br>
Group sample charges by owner, resource and day. Separate the effect of runtime from the unit rate.

**Acceptance check**<br>
Reconcile the overage, estimate a reduced schedule and name an owner for the next alert. Show any remaining budget gap.

[20 · Cost Governance](consulting/20-cost-governance.md)<br>
[Back to ticket index](#ticket-index)

### AZ-022

**Azure Monitor fails to trigger an alert**<br>
Evidence review · Open for practice

**Scenario**<br>
A customer-facing error spike produces no on-call notification.

**Investigate**<br>
Replay the metric window, threshold, dimension filters and action group delivery record.

**Acceptance check**<br>
A sustained breach generates one intended notification in the replay. A brief spike stays quiet and a failed delivery is identifiable.

[19 · Azure Monitor Alert Routing](engineering/19-azure-monitor-alert-routing.md)<br>
[Back to ticket index](#ticket-index)

### AZ-023

**Unauthorized role assignment requires investigation**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
A privileged role assignment appears outside its approved change window.

**Investigate**<br>
Match caller, assignee, role, scope and timestamp to approval and PIM records. Distinguish permanent assignment from temporary activation.

**Acceptance check**<br>
Produce a redacted timeline and escalation decision. Show an approved control and flag the unmatched assignment for owner review.

[23 · PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md)<br>
[Back to ticket index](#ticket-index)

### AZ-024

**Virtual machine backup fails**<br>
Evidence review · Open for practice

**Scenario**<br>
A protected VM misses its scheduled backup after maintenance.

**Investigate**<br>
Compare policy schedule, VM status, last successful recovery point and the first failed job step.

**Acceptance check**<br>
A sample replacement job produces an eligible recovery point. Document restore validation separately from job completion.

[29 · Backup and Restore](architecture/29-backup-and-restore.md)<br>
[Back to ticket index](#ticket-index)

### AZ-025

**Regional disaster recovery exercise fails its recovery objectives**<br>
Priority offline exercise · Open for practice

**Scenario**<br>
A drill starts at 10:00, service returns at 11:12 and the latest recoverable transaction is from 09:38.

**Investigate**<br>
Calculate time to restore service and the age of recoverable data at the outage. Compare each with its own target.

**Acceptance check**<br>
Report 72 minutes against a 60-minute RTO and 22 minutes against a 15-minute RPO. Assign distinct improvement actions and schedule a repeat drill.

[30 · Regional Recovery Exercise](architecture/30-regional-recovery-exercise.md)<br>
[Back to ticket index](#ticket-index)

## Gallery guide

Each entry opens the diagram page in this gallery. Use the ticket links to compare exercises that share the same design.

### Diagram 02

**[Hub-and-Spoke Networking](architecture/02-hub-and-spoke-networking.md)**<br>
[AZ-004](#az-004)

### Diagram 03

**[Azure Identity Architecture](engineering/03-azure-identity-architecture.md)**<br>
[AZ-001](#az-001)

### Diagram 05

**[Azure Key Vault Integration](engineering/05-azure-key-vault-integration.md)**<br>
[AZ-007](#az-007)

### Diagram 06

**[Azure Bastion Architecture](engineering/06-azure-bastion-architecture.md)**<br>
[AZ-018](#az-018)

### Diagram 07

**[Azure Disaster Recovery](architecture/07-azure-disaster-recovery.md)**<br>
[AZ-010](#az-010)

### Diagram 08

**[Azure Governance](consulting/08-azure-governance.md)**<br>
[AZ-003](#az-003)

### Diagram 10

**[Highly Available Web App](architecture/10-highly-available-web-app.md)**<br>
[AZ-006](#az-006)

### Diagram 11

**[AKS Ingress and TLS](engineering/11-aks-ingress-and-tls.md)**<br>
[AZ-016](#az-016)

### Diagram 12

**[AKS Workload Identity](engineering/12-aks-workload-identity.md)**<br>
[AZ-007](#az-007)

### Diagram 13

**[ACR Image Supply](engineering/13-acr-image-supply.md)**<br>
[AZ-015](#az-015)

### Diagram 14

**[Pod, Worker and Node Scaling](engineering/14-pod-worker-and-node-scaling.md)**<br>
[AZ-014](#az-014)

### Diagram 15

**[Application Gateway Health](engineering/15-application-gateway-health.md)**<br>
[AZ-006](#az-006)

### Diagram 18

**[Telemetry and Log Analytics](engineering/18-telemetry-and-log-analytics.md)**<br>
[AZ-009](#az-009)

### Diagram 19

**[Azure Monitor Alert Routing](engineering/19-azure-monitor-alert-routing.md)**<br>
[AZ-022](#az-022)

### Diagram 20

**[Cost Governance](consulting/20-cost-governance.md)**<br>
[AZ-021](#az-021)

### Diagram 21

**[Secure Static Website](architecture/21-secure-static-website.md)**<br>
[AZ-016](#az-016)

### Diagram 22

**[Cache Freshness and Release Verification](engineering/22-cache-freshness-and-release-verification.md)**<br>
[AZ-017](#az-017)

### Diagram 23

**[PIM and Privileged Role Review](architecture/23-pim-and-privileged-role-review.md)**<br>
[AZ-002](#az-002) · [AZ-023](#az-023)

### Diagram 24

**[Terraform Validation Pipeline](engineering/24-terraform-validation-pipeline.md)**<br>
[AZ-013](#az-013)

### Diagram 25

**[Federated Delivery and State](architecture/25-federated-delivery-and-state.md)**<br>
[AZ-011](#az-011) · [AZ-012](#az-012)

### Diagram 26

**[Hybrid Connectivity and Firewall](architecture/26-hybrid-connectivity-and-firewall.md)**<br>
[AZ-008](#az-008) · [AZ-020](#az-020)

### Diagram 27

**[Private Endpoint DNS](engineering/27-private-endpoint-dns.md)**<br>
[AZ-005](#az-005)

### Diagram 28

**[Two-Tier Legacy Application](architecture/28-two-tier-legacy-application.md)**<br>
[AZ-019](#az-019)

### Diagram 29

**[Backup and Restore](architecture/29-backup-and-restore.md)**<br>
[AZ-024](#az-024)

### Diagram 30

**[Regional Recovery Exercise](architecture/30-regional-recovery-exercise.md)**<br>
[AZ-025](#az-025)

[Back to ticket index](#ticket-index)
