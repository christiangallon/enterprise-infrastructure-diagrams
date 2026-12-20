# Enterprise AWS Cloud Infrastructure · Practice ticket index

[Back to the overview](README.md)

**Czar Financial Technologies** · Christian Gallon · Fictional fintech case study

The Customer Financial Portal uses private application subnets behind a load balancer. Start by contrasting a failed outbound patch request with an inbound health check failure.

The saved AWS checklist and lab notes record two passing mock tests for TKT-001. TKT-002 still needs the final repository test summary. Neither exercise measured live AWS traffic. The saved checklist identified 28 folder names and seven provisional entries, TKT-020 through TKT-026. The project repository now holds 35 ticket folders, and its TKT-020 to TKT-025 are different scenarios. This index uses the repository scenarios for those numbers and keeps the six checklist proposals, unnumbered, under [provisional scenarios](#provisional-scenarios-without-a-confirmed-number). TKT-026 matches its repository folder. The repository TKT-022 is an HTTPS certificate ticket, so the TKT-014 and TKT-022 locking overlap does not arise there; the proposed locking variation is kept among the provisional scenarios.

**Start here**  [TKT-001](#tkt-001) → [TKT-002](#tkt-002) → [TKT-003](#tkt-003)

| Track | Tickets |
| --- | ---: |
| Core infrastructure | 13 |
| Operations and tooling | 6 |
| Additional troubleshooting | 6 |
| Cost, recovery and governance | 10 |
| **Total** | **35** |

## Ticket index

Select a ticket to read its brief. Diagram links open the diagram pages in this gallery; the [gallery guide](#gallery-guide) lists the tickets for each view. All scenarios use synthetic data. Acceptance checks describe the evidence needed to close an exercise.

| Ticket | Scenario | Track | Origin | Diagram | Status |
| --- | --- | --- | --- | --- | --- |
| [TKT-001](#tkt-001) | Private subnet missing its route to the NAT gateway (VPC) | Core infrastructure | Checklist | [11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md) · [02 · VPC Network Architecture](engineering/02-vpc-network-architecture.md) | Closed in simulation |
| [TKT-002](#tkt-002) | Security group blocks Application Load Balancer traffic (Security groups / ALB) | Core infrastructure | Checklist | [12 · ALB-to-Application Security Groups](engineering/12-alb-to-application-security-groups.md) · [13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) | Verification pending |
| [TKT-003](#tkt-003) | EC2 instance profile issue (IAM / EC2) | Core infrastructure | Checklist | [15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) | Open for practice |
| [TKT-004](#tkt-004) | Decryption request denied (KMS) | Core infrastructure | Checklist | [16 · KMS and Encrypted Data Access](engineering/16-kms-and-encrypted-data-access.md) | Open for practice |
| [TKT-005](#tkt-005) | Auto Scaling group fails to launch instances (EC2 Auto Scaling) | Core infrastructure | Checklist | [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) | Open for practice |
| [TKT-006](#tkt-006) | Incorrect target group health check path (ALB) | Core infrastructure | Checklist | [13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) | Open for practice |
| [TKT-007](#tkt-007) | Database authentication fails (Database) | Core infrastructure | Checklist | [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [18 · Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md) | Open for practice |
| [TKT-008](#tkt-008) | Database reaches its connection limit (Database) | Core infrastructure | Checklist | [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) | Open for practice |
| [TKT-009](#tkt-009) | Access to an S3 resource denied (S3) | Core infrastructure | Checklist | [19 · S3 Access and Retention](engineering/19-s3-access-and-retention.md) · [15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) | Open for practice |
| [TKT-010](#tkt-010) | Port mismatch causes HTTP 502 (Application / ALB) | Core infrastructure | Checklist | [13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md) | Open for practice |
| [TKT-011](#tkt-011) | Stopped database causes HTTP 503 (Database / application) | Core infrastructure | Checklist | [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md) | Open for practice |
| [TKT-012](#tkt-012) | Expected application logs are missing (CloudWatch Logs) | Core infrastructure | Checklist | [07 · Monitoring & Observability](engineering/07-monitoring-observability.md) | Open for practice |
| [TKT-013](#tkt-013) | CPU utilization alarm (CloudWatch) | Core infrastructure | Checklist | [07 · Monitoring & Observability](engineering/07-monitoring-observability.md) · [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) | Open for practice |
| [TKT-014](#tkt-014) | Terraform state lock (Terraform) | Operations and tooling | Checklist | [20 · Terraform State and Locking](engineering/20-terraform-state-and-locking.md) | Open for practice |
| [TKT-015](#tkt-015) | Provider version drift (Terraform) | Operations and tooling | Checklist | [21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md) | Open for practice |
| [TKT-016](#tkt-016) | Manual change causes infrastructure drift (Terraform) | Operations and tooling | Checklist | [23 · Infrastructure Drift Review](engineering/23-infrastructure-drift-review.md) | Open for practice |
| [TKT-017](#tkt-017) | Secret rotation breaks application access (Secrets management) | Operations and tooling | Checklist | [18 · Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md) | Open for practice |
| [TKT-018](#tkt-018) | Infrastructure security check fails (Checkov) | Operations and tooling | Checklist | [22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md) | Open for practice |
| [TKT-019](#tkt-019) | Unused Terraform configuration (TFLint) | Operations and tooling | Checklist | [22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md) | Open for practice |
| [TKT-020](#tkt-020) | SSM Session Manager cannot connect (Systems Manager) | Additional troubleshooting | Repository | [15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) · [11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md) | Open for practice |
| [TKT-021](#tkt-021) | RDS storage nearly full (Database) | Additional troubleshooting | Repository | [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [07 · Monitoring & Observability](engineering/07-monitoring-observability.md) | Open for practice |
| [TKT-022](#tkt-022) | HTTPS listener certificate error (ALB / TLS) | Additional troubleshooting | Repository | [13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md) | Open for practice |
| [TKT-023](#tkt-023) | NAT gateway data processing spike (Networking cost) | Additional troubleshooting | Repository | [10 · Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md) · [11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md) | Open for practice |
| [TKT-024](#tkt-024) | Container/instance crash loop from bad start command (Application) | Additional troubleshooting | Repository | [24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) | Open for practice |
| [TKT-025](#tkt-025) | User data script failure (EC2) | Additional troubleshooting | Repository | [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) · [24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md) | Open for practice |
| [TKT-026](#tkt-026) | Unexpected increase in monthly AWS spending (AWS billing) | Cost, recovery and governance | Repository | [10 · Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md) | Open for practice |
| [TKT-027](#tkt-027) | Missing budget alert (AWS Budgets) | Cost, recovery and governance | Checklist | [25 · Budget and Spend Alerts](consulting/25-budget-and-spend-alerts.md) | Open for practice |
| [TKT-028](#tkt-028) | Backup job fails (AWS Backup) | Cost, recovery and governance | Checklist | [26 · Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md) | Open for practice |
| [TKT-029](#tkt-029) | Point-in-time database recovery (Database) | Cost, recovery and governance | Checklist | [26 · Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md) | Open for practice |
| [TKT-030](#tkt-030) | S3 data retention (S3) | Cost, recovery and governance | Checklist | [19 · S3 Access and Retention](engineering/19-s3-access-and-retention.md) | Open for practice |
| [TKT-031](#tkt-031) | Service control policy blocks deployment (AWS Organizations) | Cost, recovery and governance | Checklist | [27 · AWS Organizations Guardrails](architecture/27-aws-organizations-guardrails.md) | Open for practice |
| [TKT-032](#tkt-032) | Cross-account logging (Logging) | Cost, recovery and governance | Checklist | [28 · Centralized Audit Logging](architecture/28-centralized-audit-logging.md) | Open for practice |
| [TKT-033](#tkt-033) | Investigate a security finding (GuardDuty) | Cost, recovery and governance | Checklist | [29 · Security Finding Triage](architecture/29-security-finding-triage.md) | Open for practice |
| [TKT-034](#tkt-034) | Scale the application for peak traffic (Auto Scaling) | Cost, recovery and governance | Checklist | [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) | Open for practice |
| [TKT-035](#tkt-035) | Investigate degraded database performance (Database) | Cost, recovery and governance | Checklist | [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) · [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) | Open for practice |

## Ticket briefs

For each exercise, save a redacted comparison or decision record. Explain the business impact, the evidence that distinguishes likely causes and the trade-off behind your recommendation. Mark a ticket complete only when the acceptance check has supporting evidence.

### TKT-001

**Private subnet missing its route to the NAT gateway (VPC)**<br>
Configuration review · Closed in simulation

**Scenario**<br>
Only one of two private subnets can download portal patches despite a shared NAT gateway.

**Investigate**<br>
Compare each subnet association, default route and gateway target in the shared and per-zone designs.

**Acceptance check**<br>
Show both route-to-gateway assertions passing. The saved lab records two passes and zero failures. A live patch download remains unverified. The repository record `evidence/TKT-001.md` adds six routing cases passing in a local model, with no deployment.

[11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md) · [02 · VPC Network Architecture](engineering/02-vpc-network-architecture.md)<br>
[Back to ticket index](#ticket-index)

### TKT-002

**Security group blocks Application Load Balancer traffic (Security groups / ALB)**<br>
Configuration review · Verification pending

**Scenario**<br>
The portal scenario reports 504s and health check timeouts after a rule change in a lab copy.

**Investigate**<br>
Trace ALB egress and application ingress on the configured port. Compare the source group ID with the ALB and application IDs.

**Acceptance check**<br>
Record both named mock checks, alb_sends_to_app and app_accepts_from_alb, passing in the repository. The saved baseline passed both checks. The injected fault failed one. Final output is pending.

[12 · ALB-to-Application Security Groups](engineering/12-alb-to-application-security-groups.md) · [13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md)<br>
[Back to ticket index](#ticket-index)

### TKT-003

**EC2 instance profile issue (IAM / EC2)**<br>
Configuration review · Open for practice

**Scenario**<br>
A replacement EC2 instance starts, but its portal process cannot read the approved configuration object.

**Investigate**<br>
Compare the launch template, attached instance profile, role trust and requested object path against a working instance.

**Acceptance check**<br>
Capture a mock role-to-object trace showing the application reads its configuration while a neighboring private prefix remains denied.

[15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md)<br>
[Back to ticket index](#ticket-index)

### TKT-004

**Decryption request denied (KMS)**<br>
Evidence review · Open for practice

**Scenario**<br>
The portal can locate an encrypted statement but cannot open it.

**Investigate**<br>
Trace the requesting role, key identifier, applicable policies and encryption context for two synthetic requests.

**Acceptance check**<br>
The authorized statement request passes the policy model. A different context stays denied. Record which decision differs.

[16 · KMS and Encrypted Data Access](engineering/16-kms-and-encrypted-data-access.md)<br>
[Back to ticket index](#ticket-index)

### TKT-005

**Auto Scaling group fails to launch instances (EC2 Auto Scaling)**<br>
Configuration review · Open for practice

**Scenario**<br>
The group requests four web servers but only two become available during a traffic spike.

**Investigate**<br>
Compare the first failed scaling activity with the launch template revision, subnet capacity and image reference.

**Acceptance check**<br>
A launch simulation reaches four ready instances. An invalid template still produces a distinct launch failure.

[14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md)<br>
[Back to ticket index](#ticket-index)

### TKT-006

**Incorrect target group health check path (ALB)**<br>
Local simulation · Open for practice

**Scenario**<br>
Healthy application processes disappear from the load balancer after an endpoint rename.

**Investigate**<br>
Compare the configured probe path, expected status range and application routes using a local HTTP stub.

**Acceptance check**<br>
The intended readiness endpoint passes. A missing path and an unready application both remain unhealthy.

[13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md)<br>
[Back to ticket index](#ticket-index)

### TKT-007

**Database authentication fails (Database)**<br>
Local simulation · Open for practice

**Scenario**<br>
After a configuration release, login succeeds at the portal but balance lookups fail at database sign-in.

**Investigate**<br>
Separate the network connection from authentication. Compare the database name, principal and secret version in redacted traces.

**Acceptance check**<br>
A fresh connection completes a sample balance read. An invalid credential still fails with an authentication error.

[17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [18 · Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md)<br>
[Back to ticket index](#ticket-index)

### TKT-008

**Database reaches its connection limit (Database)**<br>
Local simulation · Open for practice

**Scenario**<br>
Customers wait for statements while each new application replica opens another connection pool.

**Investigate**<br>
Add up maximum pool sizes across replicas, reserved connections and concurrent jobs. Compare the total with the database limit.

**Acceptance check**<br>
A load replay stays within the connection budget and completes queued requests. Record peak connections and wait time.

[17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md)<br>
[Back to ticket index](#ticket-index)

### TKT-009

**Access to an S3 resource denied (S3)**<br>
Evidence review · Open for practice

**Scenario**<br>
An approved document worker receives AccessDenied for one statement prefix.

**Investigate**<br>
Compare the exact object ARN, requested action, bucket policy and role permissions for two sample prefixes.

**Acceptance check**<br>
Document an allowed read of the approved fixture and a denied read across the customer boundary.

[19 · S3 Access and Retention](engineering/19-s3-access-and-retention.md) · [15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md)<br>
[Back to ticket index](#ticket-index)

### TKT-010

**Port mismatch causes HTTP 502 (Application / ALB)**<br>
Local simulation · Open for practice

**Scenario**<br>
The load balancer reports 502s after the container moves to a new listening port.

**Investigate**<br>
Trace listener, target group, container mapping and actual socket. Inspect the upstream error before attributing a 502 to the port.

**Acceptance check**<br>
A local proxy returns the expected statement payload on the correct path. Save the failure observed with the mismatched port.

[13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md)<br>
[Back to ticket index](#ticket-index)

### TKT-011

**Stopped database causes HTTP 503 (Database / application)**<br>
Local simulation · Open for practice

**Scenario**<br>
A maintenance window ends with the database offline and the application returning a 503 page.

**Investigate**<br>
Compare dependency readiness, database state and application logs at the same timestamp. Identify which component emits the 503.

**Acceptance check**<br>
The local service reports dependency failure during the outage and returns valid account data after recovery.

[17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md)<br>
[Back to ticket index](#ticket-index)

### TKT-012

**Expected application logs are missing (CloudWatch Logs)**<br>
Evidence review · Open for practice

**Scenario**<br>
Support can see a failed request in the portal console but cannot find its ID in the log group.

**Investigate**<br>
Follow one synthetic ID through application output, collection, stream selection and the query time range.

**Acceptance check**<br>
Retrieve the event in the intended stream and isolate a control event in a different environment.

[07 · Monitoring & Observability](engineering/07-monitoring-observability.md)<br>
[Back to ticket index](#ticket-index)

### TKT-013

**CPU utilization alarm (CloudWatch)**<br>
Evidence review · Open for practice

**Scenario**<br>
An overnight CPU alarm coincides with a batch job, but users report normal response times.

**Investigate**<br>
Align instance-level samples with the alarm window, request rate, latency and job schedule.

**Acceptance check**<br>
Replay sustained and transient load. Record which crosses the configured evaluation window and justify the response.

[07 · Monitoring & Observability](engineering/07-monitoring-observability.md) · [30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md)<br>
[Back to ticket index](#ticket-index)

### TKT-014

**Terraform state lock (Terraform)**<br>
Configuration review · Open for practice

**Scenario**<br>
A second Terraform operation waits while an engineer is still changing the same environment.

**Investigate**<br>
Compare the lock owner, state key, run start and active job timeline.

**Acceptance check**<br>
Model two writers. The second waits for the first to finish, then proceeds with the latest state without a forced unlock.

[20 · Terraform State and Locking](engineering/20-terraform-state-and-locking.md)<br>
[Back to ticket index](#ticket-index)

### TKT-015

**Provider version drift (Terraform)**<br>
Configuration review · Open for practice

**Scenario**<br>
A teammate’s validation uses a different provider version and rejects an attribute accepted locally.

**Investigate**<br>
Compare required provider constraints, lock file selections and initialization logs from both workspaces.

**Acceptance check**<br>
Two clean fixture builds select the same reviewed version and agree on the schema check.

[21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md)<br>
[Back to ticket index](#ticket-index)

### TKT-016

**Manual change causes infrastructure drift (Terraform)**<br>
Configuration review · Open for practice

**Scenario**<br>
A console edit makes the next proposed infrastructure change larger than expected.

**Investigate**<br>
Compare an approved configuration, a synthetic resource snapshot and the proposed differences. Identify the responsible owner.

**Acceptance check**<br>
Record whether to retain or reverse the edit and show a clean second comparison with unrelated resources unchanged.

[23 · Infrastructure Drift Review](engineering/23-infrastructure-drift-review.md)<br>
[Back to ticket index](#ticket-index)

### TKT-017

**Secret rotation breaks application access (Secrets management)**<br>
Local simulation · Open for practice

**Scenario**<br>
The running portal keeps using an old secret while newly started workers connect successfully.

**Investigate**<br>
Compare each worker’s cached version, refresh interval and connection reuse against the rotation timeline.

**Acceptance check**<br>
A long-lived worker and a new worker both reconnect. A fresh attempt using the retired fixture fails without logging either value.

[18 · Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md)<br>
[Back to ticket index](#ticket-index)

### TKT-018

**Infrastructure security check fails (Checkov)**<br>
Configuration review · Open for practice

**Scenario**<br>
Checkov flags an infrastructure change and blocks the review queue.

**Investigate**<br>
Locate the policy ID and resource in a saved report. Compare the changed setting with an approved module example.

**Acceptance check**<br>
A corrected fixture clears the finding while the original fixture still fails the same enabled policy.

[22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md)<br>
[Back to ticket index](#ticket-index)

### TKT-019

**Unused Terraform configuration (TFLint)**<br>
Configuration review · Open for practice

**Scenario**<br>
TFLint reports an unused variable that an engineer believes controls database sizing.

**Investigate**<br>
Trace the input from the calling configuration through module variables to the consuming resource.

**Acceptance check**<br>
Demonstrate the intended sizing behavior or document safe removal. The lint report is clear and the expected size is preserved.

[22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md)<br>
[Back to ticket index](#ticket-index)

### TKT-020

**SSM Session Manager cannot connect (Systems Manager)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "Target not connected." Source: `tickets/B-operations-and-tooling/TKT-020-ssm-session-fail/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[15 · Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md) · [11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md)<br>
[Back to ticket index](#ticket-index)

### TKT-021

**RDS storage nearly full (Database)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "FreeStorageSpace alarm." Source: `tickets/B-operations-and-tooling/TKT-021-rds-storage-full/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md) · [07 · Monitoring & Observability](engineering/07-monitoring-observability.md)<br>
[Back to ticket index](#ticket-index)

### TKT-022

**HTTPS listener certificate error (ALB / TLS)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "Browser shows cert mismatch." Source: `tickets/B-operations-and-tooling/TKT-022-alb-tls-cert/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[13 · Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md) · [04 · Application Traffic Flow](engineering/04-application-traffic-flow.md)<br>
[Back to ticket index](#ticket-index)

### TKT-023

**NAT gateway data processing spike (Networking cost)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "NAT bytes surge." Source: `tickets/B-operations-and-tooling/TKT-023-nat-cost-spike/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[10 · Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md) · [11 · Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md)<br>
[Back to ticket index](#ticket-index)

### TKT-024

**Container/instance crash loop from bad start command (Application)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "App exits immediately." Source: `tickets/B-operations-and-tooling/TKT-024-bad-start-command/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md)<br>
[Back to ticket index](#ticket-index)

### TKT-025

**User data script failure (EC2)**<br>
Repository ticket · Open for practice

**Scenario**<br>
The repository ticket records one symptom: "Instance healthy at EC2 level, app absent." Source: `tickets/B-operations-and-tooling/TKT-025-user-data-fail/ticket.md`.

**Investigate**<br>
Not yet written for this index. Work from the repository ticket and the linked views; the gallery does not reproduce the repository solution.

**Acceptance check**<br>
The repository ticket asks for a documented root cause, a fix made through Terraform or code rather than a console edit, and verification output recorded only if a command was actually run.

[14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md) · [24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md)<br>
[Back to ticket index](#ticket-index)

### TKT-026

**Unexpected increase in monthly AWS spending (AWS billing)**<br>
Evidence review · Open for practice

**Scenario**<br>
Monthly spend rises while portal traffic stays flat.

**Investigate**<br>
Break a synthetic bill down by service, region, usage quantity and unit price. Separate one-time charges from recurring costs.

**Acceptance check**<br>
Reconcile the full increase to line items and estimate next month’s cost under one documented assumption.

Repository folder: `tickets/C-finops-governance-resilience/TKT-026-unexpected-spend` (matches this scenario).

[10 · Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md)<br>
[Back to ticket index](#ticket-index)

### TKT-027

**Missing budget alert (AWS Budgets)**<br>
Evidence review · Open for practice

**Scenario**<br>
The development budget crosses its threshold but the owner receives no message.

**Investigate**<br>
Trace the budget scope, actual versus forecast criteria, notification target and delivery state.

**Acceptance check**<br>
A matching spend record reaches the intended mock recipient and a below-threshold record stays quiet.

[25 · Budget and Spend Alerts](consulting/25-budget-and-spend-alerts.md)<br>
[Back to ticket index](#ticket-index)

### TKT-028

**Backup job fails (AWS Backup)**<br>
Evidence review · Open for practice

**Scenario**<br>
The nightly backup report omits the portal database after a tag update.

**Investigate**<br>
Compare the resource inventory with plan selection, job history and vault authorization.

**Acceptance check**<br>
Account for every in-scope database and show a successful sample job record with a recovery point. Track restore testing separately.

[26 · Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md)<br>
[Back to ticket index](#ticket-index)

### TKT-029

**Point-in-time database recovery (Database)**<br>
Tabletop · Open for practice

**Scenario**<br>
An erroneous import overwrites account labels just before reconciliation.

**Investigate**<br>
Choose a recovery point using the last valid row and first corrupt write. Plan a restore into an isolated copy.

**Acceptance check**<br>
Compare restored counts and sample labels against a known-good snapshot. Report elapsed time and any valid writes lost.

[26 · Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md)<br>
[Back to ticket index](#ticket-index)

### TKT-030

**S3 data retention (S3)**<br>
Tabletop · Open for practice

**Scenario**<br>
Finance needs statements retained longer than temporary exports.

**Investigate**<br>
Compare retention requirements with prefix filters, current and noncurrent versions, and any holds.

**Acceptance check**<br>
A boundary-date matrix preserves protected statements and identifies only eligible exports for expiration.

[19 · S3 Access and Retention](engineering/19-s3-access-and-retention.md)<br>
[Back to ticket index](#ticket-index)

### TKT-031

**Service control policy blocks deployment (AWS Organizations)**<br>
Evidence review · Open for practice

**Scenario**<br>
A delivery role has an allow policy yet a deployment request fails in one member account.

**Investigate**<br>
Trace the requested action through the applicable organization hierarchy and the role’s own permissions.

**Acceptance check**<br>
A policy comparison explains the blocked request and a permitted alternative within the approved guardrails.

[27 · AWS Organizations Guardrails](architecture/27-aws-organizations-guardrails.md)<br>
[Back to ticket index](#ticket-index)

### TKT-032

**Cross-account logging (Logging)**<br>
Evidence review · Open for practice

**Scenario**<br>
Audit events arrive from two accounts but the third is missing from the central archive.

**Investigate**<br>
Compare trail scope, delivery errors, destination permissions and expected account prefixes.

**Acceptance check**<br>
A synthetic event from each account is attributable in the central inventory. An unrelated writer stays denied.

[28 · Centralized Audit Logging](architecture/28-centralized-audit-logging.md)<br>
[Back to ticket index](#ticket-index)

### TKT-033

**Investigate a security finding (GuardDuty)**<br>
Evidence review · Open for practice

**Scenario**<br>
A GuardDuty sample flags an unfamiliar workload action during a release window.

**Investigate**<br>
Correlate the finding’s resource and time with sanitized audit records and the approved change schedule.

**Acceptance check**<br>
Produce a timeline, confidence assessment and named escalation owner. Identify what evidence would change the assessment.

[29 · Security Finding Triage](architecture/29-security-finding-triage.md)<br>
[Back to ticket index](#ticket-index)

### TKT-034

**Scale the application for peak traffic (Auto Scaling)**<br>
Local simulation · Open for practice

**Scenario**<br>
Month-end traffic saturates the web tier before new instances become ready.

**Investigate**<br>
Compare request growth, scaling signals, startup time and available database headroom.

**Acceptance check**<br>
A modeled surge meets the stated latency target, respects capacity bounds and returns to baseline after cooldown.

[30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) · [14 · EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md)<br>
[Back to ticket index](#ticket-index)

### TKT-035

**Investigate degraded database performance (Database)**<br>
Local simulation · Open for practice

**Scenario**<br>
The database slows down even when more application servers are added.

**Investigate**<br>
Compare query duration, lock waits, storage latency and pool queues under the same workload.

**Acceptance check**<br>
Show which delay dominates and compare p95 response time and result correctness before and after one modeled change.

[30 · Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md) · [17 · Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md)<br>
[Back to ticket index](#ticket-index)

## Provisional scenarios without a confirmed number

The saved checklist proposed these six scenarios as TKT-020 to TKT-025. The project repository already uses those numbers for the different tickets listed above, so the proposals keep their briefs here without a ticket number. Assign new numbers only after the repository confirms them.

| Proposed as | Scenario | Diagram | Status |
| --- | --- | --- | --- |
| [TKT-020 (proposed)](#proposed-as-tkt-020-invalid-terraform-reference-terraform) | Invalid Terraform reference (Terraform) | [21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md) | Provisional, open for practice |
| [TKT-021 (proposed)](#proposed-as-tkt-021-module-input-variable-mismatch-terraform) | Module input variable mismatch (Terraform) | [21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md) | Provisional, open for practice |
| [TKT-022 (proposed)](#proposed-as-tkt-022-state-locking-issue-terraform) | State locking issue (Terraform) | [20 · Terraform State and Locking](engineering/20-terraform-state-and-locking.md) | Provisional, open for practice |
| [TKT-023 (proposed)](#proposed-as-tkt-023-validation-workflow-fails-github-actions) | Validation workflow fails (GitHub Actions) | [22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md) · [08 · Terraform Deployment Architecture](engineering/08-terraform-deployment-architecture.md) | Provisional, open for practice |
| [TKT-024 (proposed)](#proposed-as-tkt-024-container-fails-to-start-docker) | Container fails to start (Docker) | [24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md) | Provisional, open for practice |
| [TKT-025 (proposed)](#proposed-as-tkt-025-roll-back-an-unsuccessful-application-release-release-management) | Roll back an unsuccessful application release (Release management) | [24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md) | Provisional, open for practice |

### Proposed as TKT-020: Invalid Terraform reference (Terraform)

**Invalid Terraform reference (Terraform)**<br>
Configuration review · Provisional, open for practice

**Scenario**<br>
A renamed subnet output leaves validation unable to resolve a reference.

**Investigate**<br>
Trace the unresolved address to its declaration and inspect the scope of the calling module.

**Acceptance check**<br>
A valid fixture resolves the intended subnet. A stale reference still fails validation before any deployment.

[21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

### Proposed as TKT-021: Module input variable mismatch (Terraform)

**Module input variable mismatch (Terraform)**<br>
Configuration review · Provisional, open for practice

**Scenario**<br>
The staging caller supplies one subnet ID where a module expects several.

**Investigate**<br>
Compare the caller value, declared type and validation constraints against a known-good example.

**Acceptance check**<br>
The intended list is accepted. A scalar and a list that violates the stated constraints both fail with useful diagnostics.

[21 · Terraform Module Contracts](engineering/21-terraform-module-contracts.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

### Proposed as TKT-022: State locking issue (Terraform)

**State locking issue (Terraform)**<br>
Configuration review · Provisional, open for practice

**Scenario**<br>
A canceled job appears to have left a lock, but the dashboard may be stale.

**Investigate**<br>
Reconstruct ownership, cancellation and last-write times. Compare this hypothetical case with the active writer in TKT-014.

**Acceptance check**<br>
Write a decision table for active, abandoned and uncertain ownership. Ambiguous ownership must stop recovery and trigger review.

[20 · Terraform State and Locking](engineering/20-terraform-state-and-locking.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

### Proposed as TKT-023: Validation workflow fails (GitHub Actions)

**Validation workflow fails (GitHub Actions)**<br>
Configuration review · Provisional, open for practice

**Scenario**<br>
A pull request reports successful validation even though its intended module never ran.

**Investigate**<br>
Trace changed paths, job conditions, working directory and the number of checks in a saved workflow log.

**Acceptance check**<br>
A local event replay selects the affected module, catches an invalid fixture and flags zero executed checks.

[22 · Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md) · [08 · Terraform Deployment Architecture](engineering/08-terraform-deployment-architecture.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

### Proposed as TKT-024: Container fails to start (Docker)

**Container fails to start (Docker)**<br>
Local simulation · Provisional, open for practice

**Scenario**<br>
A new portal image exits before serving its first health request.

**Investigate**<br>
Read the first startup error and compare the entrypoint, environment variable names and mounted paths with the previous revision.

**Acceptance check**<br>
A local startup fixture stays ready across repeated probes. Removing a required input gives a clear, redacted failure.

[24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

### Proposed as TKT-025: Roll back an unsuccessful application release (Release management)

**Roll back an unsuccessful application release (Release management)**<br>
Tabletop · Provisional, open for practice

**Scenario**<br>
A release passes startup checks but returns the wrong document type.

**Investigate**<br>
Compare the last healthy artifact with the candidate and check whether the current schema accepts the previous version.

**Acceptance check**<br>
A rollback rehearsal restores correct sample documents by digest and pauses if the older version is incompatible.

[24 · Container Release and Rollback](engineering/24-container-release-and-rollback.md)<br>
[Back to provisional scenarios](#provisional-scenarios-without-a-confirmed-number)

## Gallery guide

Each entry opens the diagram page in this gallery. Use the ticket links to compare exercises that share the same design.

### Diagram 02

**[VPC Network Architecture](engineering/02-vpc-network-architecture.md)**<br>
[TKT-001](#tkt-001)

### Diagram 04

**[Application Traffic Flow](engineering/04-application-traffic-flow.md)**<br>
[TKT-010](#tkt-010) · [TKT-011](#tkt-011) · [TKT-022](#tkt-022)

### Diagram 07

**[Monitoring & Observability](engineering/07-monitoring-observability.md)**<br>
[TKT-012](#tkt-012) · [TKT-013](#tkt-013) · [TKT-021](#tkt-021)

### Diagram 08

**[Terraform Deployment Architecture](engineering/08-terraform-deployment-architecture.md)**<br>
[proposed TKT-023](#proposed-as-tkt-023-validation-workflow-fails-github-actions)

### Diagram 10

**[Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md)**<br>
[TKT-023](#tkt-023) · [TKT-026](#tkt-026)

### Diagram 11

**[Private Subnet NAT Routing](engineering/11-private-subnet-nat-routing.md)**<br>
[TKT-001](#tkt-001) · [TKT-020](#tkt-020) · [TKT-023](#tkt-023)

### Diagram 12

**[ALB-to-Application Security Groups](engineering/12-alb-to-application-security-groups.md)**<br>
[TKT-002](#tkt-002)

### Diagram 13

**[Target Health and Listener Rules](engineering/13-target-health-and-listener-rules.md)**<br>
[TKT-002](#tkt-002) · [TKT-006](#tkt-006) · [TKT-010](#tkt-010) · [TKT-022](#tkt-022)

### Diagram 14

**[EC2 Launch and Auto Scaling](engineering/14-ec2-launch-and-auto-scaling.md)**<br>
[TKT-003](#tkt-003) · [TKT-005](#tkt-005) · [TKT-024](#tkt-024) · [TKT-025](#tkt-025) · [TKT-034](#tkt-034)

### Diagram 15

**[Workload Identity and Least Privilege](engineering/15-workload-identity-and-least-privilege.md)**<br>
[TKT-003](#tkt-003) · [TKT-009](#tkt-009) · [TKT-020](#tkt-020)

### Diagram 16

**[KMS and Encrypted Data Access](engineering/16-kms-and-encrypted-data-access.md)**<br>
[TKT-004](#tkt-004)

### Diagram 17

**[Database Connectivity and Pooling](engineering/17-database-connectivity-and-pooling.md)**<br>
[TKT-007](#tkt-007) · [TKT-008](#tkt-008) · [TKT-011](#tkt-011) · [TKT-021](#tkt-021) · [TKT-035](#tkt-035)

### Diagram 18

**[Secrets Rotation and Application Recovery](engineering/18-secrets-rotation-and-application-recovery.md)**<br>
[TKT-007](#tkt-007) · [TKT-017](#tkt-017)

### Diagram 19

**[S3 Access and Retention](engineering/19-s3-access-and-retention.md)**<br>
[TKT-009](#tkt-009) · [TKT-030](#tkt-030)

### Diagram 20

**[Terraform State and Locking](engineering/20-terraform-state-and-locking.md)**<br>
[TKT-014](#tkt-014) · [proposed TKT-022](#proposed-as-tkt-022-state-locking-issue-terraform)

### Diagram 21

**[Terraform Module Contracts](engineering/21-terraform-module-contracts.md)**<br>
[TKT-015](#tkt-015) · [proposed TKT-020](#proposed-as-tkt-020-invalid-terraform-reference-terraform) · [proposed TKT-021](#proposed-as-tkt-021-module-input-variable-mismatch-terraform)

### Diagram 22

**[Infrastructure Validation Pipeline](engineering/22-infrastructure-validation-pipeline.md)**<br>
[TKT-018](#tkt-018) · [TKT-019](#tkt-019) · [proposed TKT-023](#proposed-as-tkt-023-validation-workflow-fails-github-actions)

### Diagram 23

**[Infrastructure Drift Review](engineering/23-infrastructure-drift-review.md)**<br>
[TKT-016](#tkt-016)

### Diagram 24

**[Container Release and Rollback](engineering/24-container-release-and-rollback.md)**<br>
[TKT-024](#tkt-024) · [TKT-025](#tkt-025) · [proposed TKT-024](#proposed-as-tkt-024-container-fails-to-start-docker) · [proposed TKT-025](#proposed-as-tkt-025-roll-back-an-unsuccessful-application-release-release-management)

### Diagram 25

**[Budget and Spend Alerts](consulting/25-budget-and-spend-alerts.md)**<br>
[TKT-027](#tkt-027)

### Diagram 26

**[Backup Job and Database Restore](architecture/26-backup-job-and-database-restore.md)**<br>
[TKT-028](#tkt-028) · [TKT-029](#tkt-029)

### Diagram 27

**[AWS Organizations Guardrails](architecture/27-aws-organizations-guardrails.md)**<br>
[TKT-031](#tkt-031)

### Diagram 28

**[Centralized Audit Logging](architecture/28-centralized-audit-logging.md)**<br>
[TKT-032](#tkt-032)

### Diagram 29

**[Security Finding Triage](architecture/29-security-finding-triage.md)**<br>
[TKT-033](#tkt-033)

### Diagram 30

**[Peak Traffic and Database Bottlenecks](architecture/30-peak-traffic-and-database-bottlenecks.md)**<br>
[TKT-008](#tkt-008) · [TKT-013](#tkt-013) · [TKT-034](#tkt-034) · [TKT-035](#tkt-035)

[Back to ticket index](#ticket-index)
