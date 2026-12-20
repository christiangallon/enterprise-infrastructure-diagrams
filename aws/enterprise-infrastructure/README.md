# 01 · Enterprise AWS Cloud Infrastructure

Christian Gallon · Czar Financial Technologies · Fictional fintech case study

**Status:** Proposed design unless a view says otherwise. Simulated, mock, local and verified items are labelled separately; nothing here is a live deployment, and no performance, savings or customer impact has been measured. [Back to the gallery](../../README.md)

[![01 · cover: Enterprise AWS Architecture](architecture/01-enterprise-aws-architecture.png)](architecture/01-enterprise-aws-architecture.md)

## Business problem

Czar Financial Technologies (fictional) runs a Customer Financial Portal where customers check balances and download statements. The portal must keep serving balances and documents reliably during traffic spikes, keep customer data private and encrypted, and let a small team change the infrastructure safely. The implementation reference is the project's Terraform: reusable modules (networking, security groups, ALB, compute, database, storage, IAM, monitoring, backup, budgets, organizations) and dev, staging and production environment roots. Those modules are the source of truth for views 11–30.

## Cloud design and local exercises are separate

- **Cloud design (proposed):** what the Terraform would build in AWS: EC2 Auto Scaling behind an Application Load Balancer, RDS PostgreSQL, S3, KMS and Secrets Manager in a 10.0.0.0/16 VPC across two Availability Zones. Nothing has been deployed.
- **Local mock-provider exercises:** `terraform test` runs against mock providers with no AWS account. A passing mock test shows the code declares a route or rule; it does not show live reachability.
- **Local simulations:** Docker Compose fault scenarios in the project's `local/simulations/` folder (port mismatch, bad start command, CPU stress, stopped database, dropped index, low max connections, wrong password). Each is labelled *simulated* where a view uses it.

Views 01–10 predate the case study. They show a generic ECS Fargate, Aurora and ElastiCache reference design and are kept as alternatives; each page says where it differs from the Terraform. Existing screenshots and portfolio diagrams elsewhere in the repository are unchanged.

## Recommended reading path

1. [01](architecture/01-enterprise-aws-architecture.md) · Enterprise AWS Architecture: the whole platform and its failure domains
2. [02](engineering/02-vpc-network-architecture.md) · VPC Network Architecture: the address plan and how each tier is routed
3. [11](engineering/11-private-subnet-nat-routing.md) · Private Subnet NAT Routing: how a private instance reaches the internet, and what breaks when the route is missing
4. [12](engineering/12-alb-to-application-security-groups.md) · ALB-to-Application Security Groups: the security group chain between the load balancer and the application
5. [04](engineering/04-application-traffic-flow.md) · Application Traffic Flow: one customer request end to end
6. [07](engineering/07-monitoring-observability.md) · Monitoring & Observability: which signals tell the team customers are affected

## Diagram index

Thirty linked views. Each has an editable `.drawio` source, an SVG and a 2× PNG, a 1080 × 1350 LinkedIn layout in [`linkedin/`](linkedin/), and a page with business impact, components, a numbered flow, the failure symptom and next observation, a proposed validation, a rollback condition, a trade-off, related tickets, three perspectives and five interview questions.

| Diagram | What it demonstrates |
|---|---|
| 01 · [Enterprise AWS Architecture](architecture/01-enterprise-aws-architecture.md) | Complete infrastructure overview *(earlier reference view)* |
| 02 · [VPC Network Architecture](engineering/02-vpc-network-architecture.md) | Subnets, CIDRs, route tables, NAT, internet + transit gateways, endpoints *(earlier reference view)* |
| 03 · [Multi-AZ High Availability](architecture/03-multi-az-high-availability.md) | Three AZs, one failing; how each tier recovers on its own *(earlier reference view)* |
| 04 · [Application Traffic Flow](engineering/04-application-traffic-flow.md) | One request in 9 numbered steps, plus a latency budget *(earlier reference view)* |
| 05 · [AWS Security Architecture](architecture/05-aws-security-architecture.md) | Five layers of defense in depth + detect/respond pipeline *(earlier reference view)* |
| 06 · [Disaster Recovery Architecture](architecture/06-disaster-recovery-architecture.md) | DR strategy spectrum, warm-standby build, failover runbook *(earlier reference view)* |
| 07 · [Monitoring & Observability](engineering/07-monitoring-observability.md) | Emit → collect → analyze → alert → respond → learn *(earlier reference view)* |
| 08 · [Terraform Deployment Architecture](engineering/08-terraform-deployment-architecture.md) | PR → plan → review → staged apply via OIDC, remote state, drift *(earlier reference view)* |
| 09 · [Dev, Staging & Production](architecture/09-dev-staging-production.md) | Account isolation, OU tree, build-once promotion, env differences *(earlier reference view)* |
| 10 · [Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md) | Spend by area, lever per area, savings, FinOps loop *(earlier reference view)* |
| 11 · [Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md) | A missing default route compared with the intended private route to a NAT gateway and on to the internet gateway. |
| 12 · [ALB-to-Application Security Groups](engineering/12-alb-to-application-security-groups.md) | The load balancer's outbound rule and the target's inbound source-group rule on TCP 8000, with the failure when one side is missing. |
| 13 · [Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) | A decision tree that separates connection timeouts, path mismatches, status matchers and backend port errors. |
| 14 · [EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) | Launch template, image, instance profile, subnet capacity, health replacement and scale-out limits. |
| 15 · [Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) | The instance profile, its role and a scoped request: one allowed action and one denied action. |
| 16 · [KMS and Encrypted Data Access](engineering/16-kms-and-encrypted-data-access.md) | The caller, key policy, identity permissions and data service involved in one decryption request, with fictional key references. |
| 17 · [Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) | Four database failure modes separated by the different observation each one produces. |
| 18 · [Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md) | The database credential lifecycle: new secret version, database update, application refresh, reconnection and monitoring. |
| 19 · [S3 Access and Retention](engineering/19-s3-access-and-retention.md) | Read authorization, encryption, object versioning, retention and lifecycle decisions for synthetic customer documents. |
| 20 · [Terraform State and Locking](engineering/20-terraform-state-and-locking.md) | Two writers, an active lock and the stale-lock decision, with ownership verified before any recovery action. |
| 21 · [Terraform Module Contracts](engineering/21-terraform-module-contracts.md) | References, variables, outputs, provider constraints and dependency locks, and the check that catches each mismatch. |
| 22 · [Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md) | Syntax and reference validation, TFLint, Checkov, mock-provider tests and workflow orchestration failures, kept separate. |
| 23 · [Infrastructure Drift Review](engineering/23-infrastructure-drift-review.md) | Intended configuration, recorded state and a simulated out-of-band change, with review before reconciliation. |
| 24 · [Container Release and Rollback](engineering/24-container-release-and-rollback.md) | Image selection, runtime configuration, startup, readiness and restoration of a compatible previous release. |
| 25 · [Budget and Spend Alerts](consulting/25-budget-and-spend-alerts.md) | A budget threshold through recipient routing and alert review; a notification is not a spending limit. |
| 26 · [Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md) | Backup policy, completion evidence, point-in-time selection, isolated recovery and record reconciliation. |
| 27 · [AWS Organizations Guardrails](architecture/27-aws-organizations-guardrails.md) | A proposed deployment across account, role and organization policy boundaries, and the effect of an explicit deny. |
| 28 · [Centralized Audit Logging](architecture/28-centralized-audit-logging.md) | A proposed cross-account CloudTrail event to protected storage and an authorized audit reader, kept apart from application logs. |
| 29 · [Security Finding Triage](architecture/29-security-finding-triage.md) | A synthetic GuardDuty finding through context gathering, owner review, containment approval and evidence retention. |
| 30 · [Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) | Request count, healthy targets, app CPU, database connections and query latency compared to decide when scaling out makes things worse. |
| Featured · [TKT-001 and TKT-002](featured/featured-tkt-001-and-tkt-002.md) | Two tickets side by side: an outbound route question and an ALB-to-target question. |

## Featured walkthrough

[![Featured walkthrough · TKT-001 and TKT-002](featured/featured-tkt-001-and-tkt-002.png)](featured/featured-tkt-001-and-tkt-002.md)

TKT-001 and TKT-002 side by side, each drawn as source, rule and destination. TKT-001 asks whether a private instance has an outbound route; TKT-002 asks whether the load balancer can reach a target on port 8000. The walkthrough asks which single observation separates a routing defect, a security group fault and a bad health-check path, and explains why a passing configuration assertion alone cannot establish live reachability. Evidence boundary: the TKT-001 checklist reports two passing mock tests, not reproduced here; the TKT-002 write-up has a baseline and an intentionally introduced fault, with final output pending.

## Ticket cross-reference

The project repository holds 35 training tickets, TKT-001 to TKT-035, in three folders. Ticket numbers and diagram numbers are independent; the diagram column is a suggested mapping. Titles are the repository's own. Folders are listed as paths only, because the implementation repository is separate and private; the gallery does not reproduce ticket solutions.

Practice briefs with acceptance checks for all 35 tickets, plus the six checklist proposals that collide with repository numbers TKT-020 to TKT-025: [ticket index](tickets.md).

| Ticket | Scenario | Diagrams | Source or status |
|---|---|---|---|
| TKT-001 | Private subnet has no route to NAT gateway (VPC) | [11](engineering/11-private-subnet-nat-routing.md), [02](engineering/02-vpc-network-architecture.md) | `tickets/A-core-infrastructure/TKT-001-vpc-route-missing` |
| TKT-002 | ALB returns 504 because app SG blocks ALB (Security groups / ALB) | [12](engineering/12-alb-to-application-security-groups.md), [13](engineering/13-target-health-and-listener-rules.md) | `tickets/A-core-infrastructure/TKT-002-sg-blocks-alb` |
| TKT-003 | EC2 cannot read secret from Secrets Manager (IAM / EC2) | [15](engineering/15-workload-identity-and-least-privilege.md), [14](engineering/14-ec2-launch-and-auto-scaling.md) | `tickets/A-core-infrastructure/TKT-003-iam-instance-profile` |
| TKT-004 | KMS decrypt denied for RDS secret (KMS) | [16](engineering/16-kms-and-encrypted-data-access.md) | `tickets/A-core-infrastructure/TKT-004-kms-decrypt-denied` |
| TKT-005 | ASG cannot launch instances (EC2 Auto Scaling) | [14](engineering/14-ec2-launch-and-auto-scaling.md) | `tickets/A-core-infrastructure/TKT-005-asg-launch-failure` |
| TKT-006 | Targets unhealthy due to wrong health check path (ALB) | [13](engineering/13-target-health-and-listener-rules.md) | `tickets/A-core-infrastructure/TKT-006-alb-health-path` |
| TKT-007 | Application cannot authenticate to PostgreSQL (Database) | [17](engineering/17-database-connectivity-and-pooling.md), [18](engineering/18-secrets-rotation-and-application-recovery.md) | `tickets/A-core-infrastructure/TKT-007-db-auth-failure` |
| TKT-008 | Too many connections to PostgreSQL (Database) | [17](engineering/17-database-connectivity-and-pooling.md), [30](architecture/30-peak-traffic-and-database-bottlenecks.md) | `tickets/A-core-infrastructure/TKT-008-db-max-connections` |
| TKT-009 | Application cannot write to S3 documents bucket (S3) | [19](engineering/19-s3-access-and-retention.md), [15](engineering/15-workload-identity-and-least-privilege.md) | `tickets/A-core-infrastructure/TKT-009-s3-access-denied` |
| TKT-010 | 502 Bad Gateway from proxy: port mismatch (Application / ALB) | [13](engineering/13-target-health-and-listener-rules.md), [04](engineering/04-application-traffic-flow.md) | `tickets/A-core-infrastructure/TKT-010-port-mismatch-502` |
| TKT-011 | Database unavailable returns 503 (Database / application) | [17](engineering/17-database-connectivity-and-pooling.md), [04](engineering/04-application-traffic-flow.md) | `tickets/A-core-infrastructure/TKT-011-db-stopped-503` |
| TKT-012 | No application logs in CloudWatch (CloudWatch Logs) | [07](engineering/07-monitoring-observability.md) | `tickets/A-core-infrastructure/TKT-012-cloudwatch-no-logs` |
| TKT-013 | CPU alarm firing, scaling too slow (CloudWatch) | [07](engineering/07-monitoring-observability.md), [30](architecture/30-peak-traffic-and-database-bottlenecks.md) | `tickets/A-core-infrastructure/TKT-013-cpu-alarm` |
| TKT-014 | Terraform state lock not released (Terraform) | [20](engineering/20-terraform-state-and-locking.md), [08](engineering/08-terraform-deployment-architecture.md) | `tickets/B-operations-and-tooling/TKT-014-terraform-state-lock` |
| TKT-015 | Provider version mismatch across environments (Terraform) | [21](engineering/21-terraform-module-contracts.md) | `tickets/B-operations-and-tooling/TKT-015-provider-version-drift` |
| TKT-016 | Manual console change causes drift (Terraform) | [23](engineering/23-infrastructure-drift-review.md) | `tickets/B-operations-and-tooling/TKT-016-drift-manual-change` |
| TKT-017 | Secret rotation breaks app connections (Secrets management) | [18](engineering/18-secrets-rotation-and-application-recovery.md) | `tickets/B-operations-and-tooling/TKT-017-secret-rotation-break` |
| TKT-018 | CI fails on Checkov finding (Checkov) | [22](engineering/22-infrastructure-validation-pipeline.md), [08](engineering/08-terraform-deployment-architecture.md) | `tickets/B-operations-and-tooling/TKT-018-checkov-failure` |
| TKT-019 | TFLint unused declarations (TFLint) | [22](engineering/22-infrastructure-validation-pipeline.md) | `tickets/B-operations-and-tooling/TKT-019-tflint-unused` |
| TKT-020 | SSM Session Manager cannot connect (Systems Manager) | [15](engineering/15-workload-identity-and-least-privilege.md), [11](engineering/11-private-subnet-nat-routing.md) | `tickets/B-operations-and-tooling/TKT-020-ssm-session-fail` · Brief listed TKT-020 as a planned "Invalid Terraform reference" entry (diagram 21). |
| TKT-021 | RDS storage nearly full (Database) | [17](engineering/17-database-connectivity-and-pooling.md), [07](engineering/07-monitoring-observability.md) | `tickets/B-operations-and-tooling/TKT-021-rds-storage-full` · Brief listed TKT-021 as a planned "Module input variable mismatch" entry (diagram 21). |
| TKT-022 | HTTPS listener certificate error (ALB / TLS) | [13](engineering/13-target-health-and-listener-rules.md), [04](engineering/04-application-traffic-flow.md) | `tickets/B-operations-and-tooling/TKT-022-alb-tls-cert` · Brief listed TKT-022 as a planned "State locking issue" overlapping TKT-014. The repository's TKT-022 is a TLS certificate ticket, so no locking overlap exists in the repository. |
| TKT-023 | NAT gateway data processing spike (Networking cost) | [10](consulting/10-cost-optimization-architecture.md), [11](engineering/11-private-subnet-nat-routing.md) | `tickets/B-operations-and-tooling/TKT-023-nat-cost-spike` · Brief listed TKT-023 as a planned "Validation workflow fails" entry (diagrams 22, 08). |
| TKT-024 | Container/instance crash loop from bad start command (Application) | [24](engineering/24-container-release-and-rollback.md), [14](engineering/14-ec2-launch-and-auto-scaling.md) | `tickets/B-operations-and-tooling/TKT-024-bad-start-command` · Brief listed TKT-024 as a planned "Container fails to start" entry; the scenario is close. |
| TKT-025 | User data script failure (EC2) | [14](engineering/14-ec2-launch-and-auto-scaling.md), [24](engineering/24-container-release-and-rollback.md) | `tickets/B-operations-and-tooling/TKT-025-user-data-fail` · Brief listed TKT-025 as a planned "Roll back an unsuccessful application release" entry (diagram 24). |
| TKT-026 | Unexpected monthly spend increase (AWS billing) | [10](consulting/10-cost-optimization-architecture.md), [25](consulting/25-budget-and-spend-alerts.md) | `tickets/C-finops-governance-resilience/TKT-026-unexpected-spend` · Matches the brief's planned TKT-026. |
| TKT-027 | Budget alert not received (AWS Budgets) | [25](consulting/25-budget-and-spend-alerts.md) | `tickets/C-finops-governance-resilience/TKT-027-budget-alert-missing` |
| TKT-028 | AWS Backup job failed (AWS Backup) | [26](architecture/26-backup-job-and-database-restore.md) | `tickets/C-finops-governance-resilience/TKT-028-backup-job-failed` |
| TKT-029 | Accidental data deletion requires point-in-time recovery (Database) | [26](architecture/26-backup-job-and-database-restore.md) | `tickets/C-finops-governance-resilience/TKT-029-db-point-in-time` |
| TKT-030 | S3 objects deleted earlier than retention policy (S3) | [19](engineering/19-s3-access-and-retention.md) | `tickets/C-finops-governance-resilience/TKT-030-s3-retention` |
| TKT-031 | SCP blocks legitimate deployment (AWS Organizations) | [27](architecture/27-aws-organizations-guardrails.md) | `tickets/C-finops-governance-resilience/TKT-031-scp-denies-deploy` |
| TKT-032 | CloudTrail logs not arriving in log archive account (Logging) | [28](architecture/28-centralized-audit-logging.md) | `tickets/C-finops-governance-resilience/TKT-032-cross-account-logging` |
| TKT-033 | GuardDuty finding: unusual API calls (GuardDuty) | [29](architecture/29-security-finding-triage.md), [05](architecture/05-aws-security-architecture.md) | `tickets/C-finops-governance-resilience/TKT-033-guardduty-finding` |
| TKT-034 | Seasonal peak overwhelms capacity (Auto Scaling) | [30](architecture/30-peak-traffic-and-database-bottlenecks.md), [14](engineering/14-ec2-launch-and-auto-scaling.md) | `tickets/C-finops-governance-resilience/TKT-034-peak-scaling` |
| TKT-035 | Slow queries after index dropped (Database) | [30](architecture/30-peak-traffic-and-database-bottlenecks.md), [17](engineering/17-database-connectivity-and-pooling.md) | `tickets/C-finops-governance-resilience/TKT-035-db-performance` |

## Discrepancies with the brief

- **TKT-020 to TKT-025 titles.** The brief lists TKT-020 to TKT-026 as planned entries with different titles (invalid Terraform reference, module input mismatch, state locking issue, validation workflow fails, container fails to start, release rollback, unexpected spend). The repository already uses TKT-020 to TKT-025 for other scenarios, shown above with notes. TKT-026 matches. The planned scenarios are still drawn, in views 20–24, without ticket numbers.
- **TKT-014 and TKT-022 locking overlap.** The brief notes an overlap; in the repository TKT-022 is an ALB certificate ticket, so the only locking ticket is TKT-014 (view 20).
- **State locking.** Earlier view 08 shows a DynamoDB lock table. The Terraform uses the S3 backend's native lockfile (`use_lockfile = true`); view 20 shows that.
- **Compute and data.** Earlier views 01–10 show ECS Fargate, Aurora and ElastiCache. The Terraform builds EC2 Auto Scaling and RDS PostgreSQL and has no cache; earlier view 02 also uses port 8080 where the Terraform uses 8000.
- **Optional services.** The example variables leave DNS, CDN, WAF, GuardDuty, Security Hub, Config, Backup and Budgets switched off. Views that use them say *proposed*.

## Evidence notes

- `evidence/README.md` in the project repository states that no AWS, Docker, Trivy, Gitleaks, Windows PowerShell or GitHub Actions evidence exists.
- `evidence/TKT-001.md` records a local routing model with a fault introduced in a disposable copy and six routing cases passing. No deployment.
- `evidence/raw/terraform-test.txt` records mock-provider test passes per module. Neither was re-run for this gallery.
- No TKT-002 evidence file exists yet; the write-up's final output is pending.

## Legend and conventions

Blue solid arrows are the normal path, red dashed arrows a failure or denied path, green arrows recovery, grey dashed arrows a return path, purple dashed arrows control or approval, gold dotted arrows telemetry or evidence. Red-tinted cards are failure states, green cards healthy or verified-in-model states, gold cards decisions, and dashed cards proposed or unverified components. Identifiers are fictional.

<sub>Christian Gallon · Czar Financial Technologies · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
