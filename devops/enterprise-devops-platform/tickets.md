# Enterprise DevOps Engineering Platform · Practice ticket index

[Back to the overview](README.md)

**Czar Financial Technologies** · Christian Gallon · Fictional fintech case study

The Czar Financial Transaction API must return the right amount and currency, including after a retry. Start with DEV-006, then decide whether the release needs a schema repair or a rollback.

Jenkins owns the proposed release build. GitHub Actions covers pull request validation. Promote the same qualified image digest between stages. Choose either manual Helm delivery or Argo CD reconciliation for a given release. DEV-018 is a change request. All production references describe a fictional environment.

**Start here**  [DEV-006](#dev-006) → [DEV-024](#dev-024) → [DEV-025](#dev-025)

| Track | Tickets |
| --- | ---: |
| Build and supply chain | 4 |
| Kubernetes operations | 6 |
| Release engineering | 4 |
| Identity and infrastructure | 7 |
| API reliability | 4 |
| **Total** | **25** |

## Ticket index

Select a ticket to read its brief. Diagram links open the diagram pages in this gallery; the [gallery guide](#gallery-guide) lists the tickets for each view. All scenarios use synthetic data. Acceptance checks describe the evidence needed to close an exercise.

| Ticket | Scenario | Track | Origin | Diagram | Status |
| --- | --- | --- | --- | --- | --- |
| [DEV-001](#dev-001) | Jenkins build fails | Build and supply chain | Project plan | [02 · Jenkins Architecture](engineering/02-jenkins-architecture.md) · [01 · End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.md) | Open for practice |
| [DEV-002](#dev-002) | Critical vulnerability in a container image | Build and supply chain | Project plan | [05 · DevSecOps Pipeline](architecture/05-devsecops-pipeline.md) · [15 · Artifact Provenance](engineering/15-artifact-provenance.md) | Open for practice |
| [DEV-003](#dev-003) | Pod enters CrashLoopBackOff | Kubernetes operations | Project plan | [18 · Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md) | Open for practice |
| [DEV-004](#dev-004) | Pod enters ImagePullBackOff | Build and supply chain | Project plan | [18 · Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md) · [15 · Artifact Provenance](engineering/15-artifact-provenance.md) | Open for practice |
| [DEV-005](#dev-005) | Customers receive HTTP 502 | API reliability | Project plan | [17 · Service and Gateway Routing](engineering/17-service-and-gateway-routing.md) | Open for practice |
| [DEV-006](#dev-006) | A bad release reaches simulated production | Release engineering | Project plan | [07 · Canary Deployment](engineering/07-canary-deployment.md) · [12 · Transaction Integrity](engineering/12-transaction-integrity.md) · [30 · Release Incident Timeline](consulting/30-release-incident-timeline.md) | Open for practice |
| [DEV-007](#dev-007) | Container is terminated for memory use | Kubernetes operations | Project plan | [19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md) | Open for practice |
| [DEV-008](#dev-008) | Jenkins cannot authenticate to AWS | Identity and infrastructure | Project plan | [21 · Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md) · [29 · AWS Delivery Reference](architecture/29-aws-delivery-reference.md) | Open for practice |
| [DEV-009](#dev-009) | Terraform state is locked | Identity and infrastructure | Project plan | [27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md) | Open for practice |
| [DEV-010](#dev-010) | Transaction latency increases | API reliability | Project plan | [23 · Prometheus and Grafana](engineering/23-prometheus-and-grafana.md) | Open for practice |
| [DEV-011](#dev-011) | Kubernetes node runs out of resources | Kubernetes operations | Project plan | [19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md) | Open for practice |
| [DEV-012](#dev-012) | Argo CD reports OutOfSync | Release engineering | Project plan | [09 · GitOps Architecture](architecture/09-gitops-architecture.md) | Open for practice |
| [DEV-013](#dev-013) | Application cannot connect to PostgreSQL | API reliability | Project plan | [14 · Compose Startup and Readiness](engineering/14-compose-startup-and-readiness.md) · [13 · Idempotency and Safe Retries](engineering/13-idempotency-and-safe-retries.md) | Open for practice |
| [DEV-014](#dev-014) | TLS certificate expires | Identity and infrastructure | Project plan | [22 · TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md) | Open for practice |
| [DEV-015](#dev-015) | Application secrets require rotation | Identity and infrastructure | Project plan | [22 · TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md) | Open for practice |
| [DEV-016](#dev-016) | Autoscaling does not respond to demand | Kubernetes operations | Project plan | [19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md) | Open for practice |
| [DEV-017](#dev-017) | A deployment causes downtime | Kubernetes operations | Project plan | [20 · Safe Rolling Updates](engineering/20-safe-rolling-updates.md) | Open for practice |
| [DEV-018](#dev-018) | Developers request a new staging environment | Identity and infrastructure | Project plan | [27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md) · [16 · Helm and Environment Promotion](engineering/16-helm-and-environment-promotion.md) | Open for practice |
| [DEV-019](#dev-019) | Infrastructure configuration drifts | Identity and infrastructure | Project plan | [27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md) | Open for practice |
| [DEV-020](#dev-020) | CI/CD pipeline takes too long | Build and supply chain | Project plan | [25 · Pipeline Performance](consulting/25-pipeline-performance.md) | Open for practice |
| [DEV-021](#dev-021) | Kubernetes Service is unreachable | Kubernetes operations | Project plan | [17 · Service and Gateway Routing](engineering/17-service-and-gateway-routing.md) | Open for practice |
| [DEV-022](#dev-022) | An unauthorized deployment is attempted | Identity and infrastructure | Project plan | [21 · Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md) | Open for practice |
| [DEV-023](#dev-023) | Application logs stop reaching monitoring | API reliability | Project plan | [24 · Structured Logs and Evidence](engineering/24-structured-logs-and-evidence.md) | Open for practice |
| [DEV-024](#dev-024) | Database migration fails during release | Release engineering | Project plan | [26 · Database Migration Safety](architecture/26-database-migration-safety.md) | Open for practice |
| [DEV-025](#dev-025) | Emergency production rollback is required | Release engineering | Project plan | [08 · Automated Rollback](engineering/08-automated-rollback.md) · [26 · Database Migration Safety](architecture/26-database-migration-safety.md) | Open for practice |

## Ticket briefs

For each exercise, save a redacted comparison or decision record. Explain the business impact, the evidence that distinguishes likely causes and the trade-off behind your recommendation. Mark a ticket complete only when the acceptance check has supporting evidence.

### DEV-001

**Jenkins build fails**<br>
Local simulation · Open for practice

**Scenario**<br>
A change to the transaction API stops the Jenkins build before an image is published.

**Investigate**<br>
Compare the first failed command, agent tools and test report with the last successful build. Separate skipped stages from failed ones.

**Acceptance check**<br>
Identify the first failing stage. The corrected build passes and a deliberately failing test still stops it.

[02 · Jenkins Architecture](engineering/02-jenkins-architecture.md) · [01 · End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.md)<br>
[Back to ticket index](#ticket-index)

### DEV-002

**Critical vulnerability in a container image**<br>
Local simulation · Open for practice

**Scenario**<br>
A release candidate carries a critical finding in its base image.

**Investigate**<br>
Match the scan report to the exact digest, affected package and policy threshold. Include a fixture with no report.

**Acceptance check**<br>
Reject the affected digest, accept the clean fixture and block promotion when the report is missing.

[05 · DevSecOps Pipeline](architecture/05-devsecops-pipeline.md) · [15 · Artifact Provenance](engineering/15-artifact-provenance.md)<br>
[Back to ticket index](#ticket-index)

### DEV-003

**Pod enters CrashLoopBackOff**<br>
Local simulation · Open for practice

**Scenario**<br>
An API container starts repeatedly and never stays ready long enough to accept traffic.

**Investigate**<br>
Compare the previous exit reason, startup logs, probe timing and required configuration for the same pod.

**Acceptance check**<br>
Verify sustained readiness and a stable restart count after exercising the startup path.

[18 · Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md)<br>
[Back to ticket index](#ticket-index)

### DEV-004

**Pod enters ImagePullBackOff**<br>
Evidence review · Open for practice

**Scenario**<br>
The deployment refers to a release image that nodes cannot download.

**Investigate**<br>
Compare the manifest digest with a mock registry inventory and distinguish a missing image from a denied pull.

**Acceptance check**<br>
Confirm the expected immutable image is available to the workload and that the pod starts.

[18 · Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md) · [15 · Artifact Provenance](engineering/15-artifact-provenance.md)<br>
[Back to ticket index](#ticket-index)

### DEV-005

**Customers receive HTTP 502**<br>
Local simulation · Open for practice

**Scenario**<br>
A gateway returns 502 even though the API answers a direct request.

**Investigate**<br>
Trace the gateway route, Service port, endpoint port and upstream protocol. Compare direct and routed response bodies.

**Acceptance check**<br>
Trace the request through the gateway to the API. Verify both status and response content.

[17 · Service and Gateway Routing](engineering/17-service-and-gateway-routing.md)<br>
[Back to ticket index](#ticket-index)

### DEV-006

**A bad release reaches simulated production**<br>
Local simulation · Open for practice

**Scenario**<br>
Two candidates pass /healthz, but one returns 1,250 for a transaction submitted as 12,500 USD minor units.

**Investigate**<br>
Replay the same idempotency key twice. Compare stored amount, currency and row count. Route incompatible schemas to DEV-024 and safe recovery to DEV-025.

**Acceptance check**<br>
Only the exact 12,500 value in USD with one record qualifies. Block the incorrect response even on HTTP 200 and hold promotion if there are too few samples.

[07 · Canary Deployment](engineering/07-canary-deployment.md) · [12 · Transaction Integrity](engineering/12-transaction-integrity.md) · [30 · Release Incident Timeline](consulting/30-release-incident-timeline.md)<br>
[Back to ticket index](#ticket-index)

### DEV-007

**Container is terminated for memory use**<br>
Local simulation · Open for practice

**Scenario**<br>
A batch of larger requests coincides with repeated container terminations.

**Investigate**<br>
Compare the last termination reason with memory limits, working-set peaks and node pressure during the batch.

**Acceptance check**<br>
Replay the load and compare memory, termination events and request success.

[19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md)<br>
[Back to ticket index](#ticket-index)

### DEV-008

**Jenkins cannot authenticate to AWS**<br>
Evidence review · Open for practice

**Scenario**<br>
The Jenkins delivery stage cannot obtain its intended AWS deployment identity.

**Investigate**<br>
Trace the job principal, requested role, trust conditions and target account using redacted request fixtures.

**Acceptance check**<br>
Use synthetic identity records to show the intended role works while unrelated access stays denied.

[21 · Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md) · [29 · AWS Delivery Reference](architecture/29-aws-delivery-reference.md)<br>
[Back to ticket index](#ticket-index)

### DEV-009

**Terraform state is locked**<br>
Evidence review · Open for practice

**Scenario**<br>
Two pipeline runs appear to target the same staging state key.

**Investigate**<br>
Correlate job IDs, lock metadata and termination timestamps. Identify which runs may safely overlap.

**Acceptance check**<br>
Distinguish an active writer from a stale lock and preserve concurrent work.

[27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md)<br>
[Back to ticket index](#ticket-index)

### DEV-010

**Transaction latency increases**<br>
Local simulation · Open for practice

**Scenario**<br>
Transactions remain correct but the slowest requests now exceed the release objective.

**Investigate**<br>
Align gateway, API and database spans by request ID. Compare the same traffic mix and sample size across versions.

**Acceptance check**<br>
Compare p95 latency and errors under the same workload before and after the change.

[23 · Prometheus and Grafana](engineering/23-prometheus-and-grafana.md)<br>
[Back to ticket index](#ticket-index)

### DEV-011

**Kubernetes node runs out of resources**<br>
Evidence review · Open for practice

**Scenario**<br>
New pods remain Pending while one worker reports resource pressure.

**Investigate**<br>
Compare requested resources with allocatable capacity, placement rules and scheduling events before changing replica counts.

**Acceptance check**<br>
Check scheduling events and capacity. Confirm pending workloads recover without starving existing pods.

[19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md)<br>
[Back to ticket index](#ticket-index)

### DEV-012

**Argo CD reports OutOfSync**<br>
Evidence review · Open for practice

**Scenario**<br>
The GitOps dashboard disagrees with the version the release owner expects.

**Investigate**<br>
Compare the approved Git revision, rendered manifest and observed resource. Determine whether Argo CD or a manual Helm change owns this release.

**Acceptance check**<br>
Compare desired and observed revisions. Verify sync and application health separately.

[09 · GitOps Architecture](architecture/09-gitops-architecture.md)<br>
[Back to ticket index](#ticket-index)

### DEV-013

**Application cannot connect to PostgreSQL**<br>
Local simulation · Open for practice

**Scenario**<br>
The API starts before its database is ready and fails its first transaction.

**Investigate**<br>
Compare startup order, database readiness, connection target and retry behavior with a delayed database fixture.

**Acceptance check**<br>
Verify a synthetic write and read, then confirm retries do not duplicate the transaction.

[14 · Compose Startup and Readiness](engineering/14-compose-startup-and-readiness.md) · [13 · Idempotency and Safe Retries](engineering/13-idempotency-and-safe-retries.md)<br>
[Back to ticket index](#ticket-index)

### DEV-014

**TLS certificate expires**<br>
Local simulation · Open for practice

**Scenario**<br>
Users see a certificate warning on the gateway even though a renewal job succeeded.

**Investigate**<br>
Compare the served certificate with the renewed one, including hostname, expiry, issuer chain and gateway binding.

**Acceptance check**<br>
Verify hostname, validity interval and chain using local fixtures and a fixed test clock.

[22 · TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md)<br>
[Back to ticket index](#ticket-index)

### DEV-015

**Application secrets require rotation**<br>
Local simulation · Open for practice

**Scenario**<br>
A credential is due for replacement during a busy transaction window.

**Investigate**<br>
Map consumers, refresh behavior and connection lifetimes. Prepare a staged rehearsal with two synthetic versions.

**Acceptance check**<br>
Demonstrate a safe transition with synthetic values. Confirm the retired value fails and logs stay clean.

[22 · TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md)<br>
[Back to ticket index](#ticket-index)

### DEV-016

**Autoscaling does not respond to demand**<br>
Local simulation · Open for practice

**Scenario**<br>
Queued transactions grow faster than available workers during a load test.

**Investigate**<br>
Inspect the scaling metric, target, resource requests, current replicas and upper bound over successive intervals.

**Acceptance check**<br>
Compare demand, available metrics and replica counts through scale-up and recovery.

[19 · Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md)<br>
[Back to ticket index](#ticket-index)

### DEV-017

**A deployment causes downtime**<br>
Local simulation · Open for practice

**Scenario**<br>
A short outage occurs between the old pods terminating and the replacements becoming ready.

**Investigate**<br>
Trace ready endpoints across a rollout. Check readiness and drain timing against the surge and unavailability settings.

**Acceptance check**<br>
Keep a ready endpoint serving requests through a repeated rolling update.

[20 · Safe Rolling Updates](engineering/20-safe-rolling-updates.md)<br>
[Back to ticket index](#ticket-index)

### DEV-018

**Developers request a new staging environment**<br>
Change request · Open for practice

**Scenario**<br>
Developers need a temporary staging environment for a new API version.

**Investigate**<br>
Review a template with isolated state, namespace, service identity, cost owner and removal date. Compare target names against production.

**Acceptance check**<br>
Create an isolated environment from a reusable template. Confirm no production resources change.

[27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md) · [16 · Helm and Environment Promotion](engineering/16-helm-and-environment-promotion.md)<br>
[Back to ticket index](#ticket-index)

### DEV-019

**Infrastructure configuration drifts**<br>
Evidence review · Open for practice

**Scenario**<br>
A staging resource differs from the approved infrastructure definition.

**Investigate**<br>
Compare the intended template, observed snapshot and change record. Decide which source should own the disputed setting.

**Acceptance check**<br>
Explain the difference, reconcile the intended configuration and verify a second comparison is clean.

[27 · Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md)<br>
[Back to ticket index](#ticket-index)

### DEV-020

**CI/CD pipeline takes too long**<br>
Local simulation · Open for practice

**Scenario**<br>
The queue doubles after a dependency update and engineers wait too long for feedback.

**Investigate**<br>
Separate queue time from execution time. Compare checkout, dependency fetch, test and scan durations on the same commit.

**Acceptance check**<br>
Compare stage durations for the same input. Keep required tests and security checks enabled.

[25 · Pipeline Performance](consulting/25-pipeline-performance.md)<br>
[Back to ticket index](#ticket-index)

### DEV-021

**Kubernetes Service is unreachable**<br>
Local simulation · Open for practice

**Scenario**<br>
An internal client cannot reach the transaction API by its Service name.

**Investigate**<br>
Compare DNS output, selectors, ready EndpointSlices, target ports and permitted traffic from that client.

**Acceptance check**<br>
Prove that an in-cluster client can reach the expected endpoint and receive the correct transaction.

[17 · Service and Gateway Routing](engineering/17-service-and-gateway-routing.md)<br>
[Back to ticket index](#ticket-index)

### DEV-022

**An unauthorized deployment is attempted**<br>
Evidence review · Open for practice

**Scenario**<br>
A staging-only principal requests promotion to the production environment.

**Investigate**<br>
Review the principal, approval record, branch conditions and digest. Model both an approved request and a request without authorization.

**Acceptance check**<br>
Verify denial and a sanitized audit trail. Confirm an approved release can still proceed.

[21 · Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md)<br>
[Back to ticket index](#ticket-index)

### DEV-023

**Application logs stop reaching monitoring**<br>
Local simulation · Open for practice

**Scenario**<br>
Operators can see a request in local output but the monitoring search is empty.

**Investigate**<br>
Trace one request ID across structured output, collector filters, destination labels and the retrieval window.

**Acceptance check**<br>
Trace a unique request ID from the application through ingestion and retrieval.

[24 · Structured Logs and Evidence](engineering/24-structured-logs-and-evidence.md)<br>
[Back to ticket index](#ticket-index)

### DEV-024

**Database migration fails during release**<br>
Local simulation · Open for practice

**Scenario**<br>
A schema change stops halfway through a release while the old API is still running.

**Investigate**<br>
Compare the migration ledger with actual fixture columns and rows. Evaluate both API versions before choosing retry or repair.

**Acceptance check**<br>
Preserve existing rows, check version compatibility and prove a safe retry or forward repair.

[26 · Database Migration Safety](architecture/26-database-migration-safety.md)<br>
[Back to ticket index](#ticket-index)

### DEV-025

**Emergency production rollback is required**<br>
Local simulation · Open for practice

**Scenario**<br>
A release corrupts transaction responses and incident command requests immediate recovery.

**Investigate**<br>
Identify the qualified artifact and current schema. Rehearse both the compatible rollback and the stop-and-escalate path for an incompatible migration.

**Acceptance check**<br>
Identify the last healthy digest, verify schema compatibility, restore service and document recovery time.

[08 · Automated Rollback](engineering/08-automated-rollback.md) · [26 · Database Migration Safety](architecture/26-database-migration-safety.md)<br>
[Back to ticket index](#ticket-index)

## Gallery guide

Each entry opens the diagram page in this gallery. Use the ticket links to compare exercises that share the same design.

### Diagram 01

**[End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.md)**<br>
[DEV-001](#dev-001)

### Diagram 02

**[Jenkins Architecture](engineering/02-jenkins-architecture.md)**<br>
[DEV-001](#dev-001)

### Diagram 05

**[DevSecOps Pipeline](architecture/05-devsecops-pipeline.md)**<br>
[DEV-002](#dev-002)

### Diagram 07

**[Canary Deployment](engineering/07-canary-deployment.md)**<br>
[DEV-006](#dev-006)

### Diagram 08

**[Automated Rollback](engineering/08-automated-rollback.md)**<br>
[DEV-025](#dev-025)

### Diagram 09

**[GitOps Architecture](architecture/09-gitops-architecture.md)**<br>
[DEV-012](#dev-012)

### Diagram 12

**[Transaction Integrity](engineering/12-transaction-integrity.md)**<br>
[DEV-006](#dev-006)

### Diagram 13

**[Idempotency and Safe Retries](engineering/13-idempotency-and-safe-retries.md)**<br>
[DEV-013](#dev-013)

### Diagram 14

**[Compose Startup and Readiness](engineering/14-compose-startup-and-readiness.md)**<br>
[DEV-013](#dev-013)

### Diagram 15

**[Artifact Provenance](engineering/15-artifact-provenance.md)**<br>
[DEV-002](#dev-002) · [DEV-004](#dev-004)

### Diagram 16

**[Helm and Environment Promotion](engineering/16-helm-and-environment-promotion.md)**<br>
[DEV-018](#dev-018)

### Diagram 17

**[Service and Gateway Routing](engineering/17-service-and-gateway-routing.md)**<br>
[DEV-005](#dev-005) · [DEV-021](#dev-021)

### Diagram 18

**[Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md)**<br>
[DEV-003](#dev-003) · [DEV-004](#dev-004)

### Diagram 19

**[Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md)**<br>
[DEV-007](#dev-007) · [DEV-011](#dev-011) · [DEV-016](#dev-016)

### Diagram 20

**[Safe Rolling Updates](engineering/20-safe-rolling-updates.md)**<br>
[DEV-017](#dev-017)

### Diagram 21

**[Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md)**<br>
[DEV-008](#dev-008) · [DEV-022](#dev-022)

### Diagram 22

**[TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md)**<br>
[DEV-014](#dev-014) · [DEV-015](#dev-015)

### Diagram 23

**[Prometheus and Grafana](engineering/23-prometheus-and-grafana.md)**<br>
[DEV-010](#dev-010)

### Diagram 24

**[Structured Logs and Evidence](engineering/24-structured-logs-and-evidence.md)**<br>
[DEV-023](#dev-023)

### Diagram 25

**[Pipeline Performance](consulting/25-pipeline-performance.md)**<br>
[DEV-020](#dev-020)

### Diagram 26

**[Database Migration Safety](architecture/26-database-migration-safety.md)**<br>
[DEV-024](#dev-024) · [DEV-025](#dev-025)

### Diagram 27

**[Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md)**<br>
[DEV-009](#dev-009) · [DEV-018](#dev-018) · [DEV-019](#dev-019)

### Diagram 29

**[AWS Delivery Reference](architecture/29-aws-delivery-reference.md)**<br>
[DEV-008](#dev-008)

### Diagram 30

**[Release Incident Timeline](consulting/30-release-incident-timeline.md)**<br>
[DEV-006](#dev-006)

[Back to ticket index](#ticket-index)
