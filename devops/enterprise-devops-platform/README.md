# 02 · Enterprise DevOps Engineering Platform

Christian Gallon · Czar Financial Technologies · Fictional fintech case study

**Status:** Proposed design unless a view says otherwise. Simulated, mock, local and verified items are labelled separately; nothing here is a live deployment, and no performance, savings or customer impact has been measured. [Back to the gallery](../../README.md)

[![02 · cover: End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.png)](architecture/01-end-to-end-cicd-pipeline.md)

## Business problem

A release of the Czar Financial Transaction API (fictional) passes its health checks but returns the wrong transaction amount. Customers in this synthetic exercise could receive incorrect information. The section shows how the team identifies the exact build, limits exposure, protects data and prevents recurrence. The proposed implementation project is `enterprise-devops-platform`; it was not available to inspect, so every view is a proposed design.

## Execution modes are distinct

| Mode | What it is | Status in this gallery |
|---|---|---|
| Windows Python simulator | deterministic fixtures and single-ticket exercises (view 11) | proposed; not run |
| Docker Compose | FastAPI, PostgreSQL and a one-shot migration (view 14) | proposed; not run |
| kind cluster (optional) | local Kubernetes for views 04 and 16–20 | proposed; not run |
| AWS reference | EKS, ECR and Secrets Manager mapping (view 29) | design only; nothing deployed |

Design decisions: Jenkins owns the full release build and GitHub Actions is lightweight PR validation; all CI examples are inactive. Build once and promote the same digest. Manual Helm and Argo CD are mutually exclusive owners of a release. Structured logs, Prometheus and Grafana separate a healthy endpoint from a correct response; request bodies are never logged. Blue-green (06) and AI-assisted delivery (10) are proposed extensions. Views 01–10 predate the case study and show a generic payments/api service; each page says how it relates.

## Recommended reading path

1. [01](architecture/01-end-to-end-cicd-pipeline.md) · End-to-End CI/CD Pipeline: the whole release path, from commit to simulated production
2. [03](engineering/03-docker-container-architecture.md) · Docker Container Architecture: the exact image: source, non-root build and digest
3. [09](architecture/09-gitops-architecture.md) · GitOps Architecture: how the desired release is reconciled, and sync versus health
4. [07](engineering/07-canary-deployment.md) · Canary Deployment: the comparison that catches a fast but wrong candidate
5. [08](engineering/08-automated-rollback.md) · Automated Rollback: returning to the last healthy digest
6. [26](architecture/26-database-migration-safety.md) · Database Migration Safety: why the database decides whether going back is safe

## Diagram index

Thirty linked views. Each has an editable `.drawio` source, an SVG and a 2× PNG, a 1080 × 1350 LinkedIn layout in [`linkedin/`](linkedin/), and a page with business impact, components, a numbered flow, the failure symptom and next observation, a proposed validation, a rollback condition, a trade-off, related tickets, three perspectives and five interview questions.

| Diagram | What it demonstrates |
|---|---|
| 01 · [End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.md) | Code commit through production deployment, gates, shared services, DORA metrics *(earlier reference view)* |
| 02 · [Jenkins Architecture](engineering/02-jenkins-architecture.md) | Controller, label-based agents (Kubernetes pods, static, autoscaling), config as code *(earlier reference view)* |
| 03 · [Docker Container Architecture](engineering/03-docker-container-architecture.md) | Multi-stage builds, image layers, registry tags vs. digests, the runtime stack on a host *(earlier reference view)* |
| 04 · [Kubernetes Architecture](engineering/04-kubernetes-architecture.md) | Control plane, worker nodes, pods, Services, Ingress, the object model, what `kubectl apply` does *(earlier reference view)* |
| 05 · [DevSecOps Pipeline](architecture/05-devsecops-pipeline.md) | A security control and gate in every stage, one findings loop, risk-based prioritization *(earlier reference view)* |
| 06 · [Blue-Green Deployment](engineering/06-blue-green-deployment.md) | Two environments, test-then-switch, instant rollback, expand/contract database changes *(earlier reference view)* |
| 07 · [Canary Deployment](engineering/07-canary-deployment.md) | Weighted traffic, automated canary analysis, progressive steps, abort path *(earlier reference view)* |
| 08 · [Automated Rollback](engineering/08-automated-rollback.md) | Health signals, agreed rollback rules, an example timeline, rollback mechanisms by layer *(earlier reference view)* |
| 09 · [GitOps Architecture](architecture/09-gitops-architecture.md) | Git as source of truth, pull-based agents per cluster, drift correction, push vs. pull *(earlier reference view)* |
| 10 · [AI-Assisted DevOps](consulting/10-ai-assisted-devops.md) | AI agents mapped to business problems, guardrails, risk-tiered approval gates, measured outcomes *(earlier reference view)* |
| 11 · [Local Release Simulator](engineering/11-local-release-simulator.md) | Deterministic fixtures, a separate editable exercise, behavior checks, evidence export and single-ticket reset. |
| 12 · [Transaction Integrity](engineering/12-transaction-integrity.md) | POST /transactions and GET /transactions/{id} through validation, integer minor units, currency and persistent read-back. |
| 13 · [Idempotency and Safe Retries](engineering/13-idempotency-and-safe-retries.md) | A first write, an identical retry and a conflicting reuse of the same key, enforced by a unique database constraint. |
| 14 · [Compose Startup and Readiness](engineering/14-compose-startup-and-readiness.md) | Database availability, one-shot migration, API startup, liveness, dependency readiness and a transaction smoke test, kept separate. |
| 15 · [Artifact Provenance](engineering/15-artifact-provenance.md) | Commit, test result, scan report, release manifest and immutable digest, with simulated values, local image IDs and registry digests kept apart. |
| 16 · [Helm and Environment Promotion](engineering/16-helm-and-environment-promotion.md) | dev, staging and prod-sim values compared without rebuilding the image, with one owner per desired release. |
| 17 · [Service and Gateway Routing](engineering/17-service-and-gateway-routing.md) | An incoming call through gateway, Service, selected endpoints and container port, distinguishing a 502 from a missing endpoint. |
| 18 · [Kubernetes Startup and Image Pulls](engineering/18-kubernetes-startup-and-image-pulls.md) | Image retrieval, process startup, restarts and readiness separated using events and container status. |
| 19 · [Capacity and Autoscaling](engineering/19-capacity-and-autoscaling.md) | Load mapped to metrics, replica decisions, requests, limits, node capacity and pending pods, separating a memory termination from insufficient scheduling capacity. |
| 20 · [Safe Rolling Updates](engineering/20-safe-rolling-updates.md) | Readiness, surge, unavailable replicas, draining and endpoint continuity during replacement. |
| 21 · [Delivery Identity and Approval](architecture/21-delivery-identity-and-approval.md) | An authorized deployment and a denied change, including an AWS role trust example built from synthetic identity records. |
| 22 · [TLS and Secrets Rotation](architecture/22-tls-and-secrets-rotation.md) | Certificate validity and hostname checks kept apart from application secret turnover, with overlap, refresh and retirement checks. |
| 23 · [Prometheus and Grafana](engineering/23-prometheus-and-grafana.md) | API metrics, release version, scrape jobs, dashboards and alerts, comparing p95 latency with business correctness. |
| 24 · [Structured Logs and Evidence](engineering/24-structured-logs-and-evidence.md) | A request ID from the API through collection and retrieval, highlighting a missing timestamp and a broken ingestion path. |
| 25 · [Pipeline Performance](consulting/25-pipeline-performance.md) | Stage timings compared for the same source and workload, showing which independent jobs can overlap while keeping required gates. |
| 26 · [Database Migration Safety](architecture/26-database-migration-safety.md) | Schema compatibility across versions, row-preservation checks and forward repair when an application-only reversal is unsafe. |
| 27 · [Terraform Staging and Drift](architecture/27-terraform-staging-and-drift.md) | Isolated state, reusable inputs, a writer lock, drift review and the approval boundary for a new staging request. |
| 28 · [Ansible Build Agent Configuration](engineering/28-ansible-build-agent-configuration.md) | A disposable Linux agent inventory, check mode, configuration tasks and a second-run idempotence check. |
| 29 · [AWS Delivery Reference](architecture/29-aws-delivery-reference.md) | kind mapped to EKS, the local registry to ECR and local secrets to Secrets Manager references, with required network and identity decisions marked. |
| 30 · [Release Incident Timeline](consulting/30-release-incident-timeline.md) | Alert, release ID, impact assessment, containment, recovery verification, stakeholder update and regression prevention, connected. |
| Featured · [DEV-006: a release that passes health checks but returns the wrong amount](featured/featured-dev-006-release-correctness.md) | Healthy control and candidate compared by transaction read-back and idempotent retry, with branches for too few samples, safe return and schema conflict. |

## Related projects

- [01 · Enterprise AWS Cloud Infrastructure](../../aws/enterprise-infrastructure/README.md): network, identity and account design behind the AWS reference (view 29).
- [03 · Enterprise Azure Cloud Infrastructure & Operations Platform](../../azure/enterprise-infrastructure/README.md): the Azure equivalent (AKS, ACR, Key Vault).
- [04 · Enterprise IAM & PAM](../../identity/enterprise-iam-pam/README.md) and [05 · Czar Intelligence](../../ai/czar-intelligence/README.md): identity, approval and model governance for the proposed release agent (view 10).

## Featured walkthrough

[![Featured walkthrough · DEV-006: a release that passes health checks but returns the wrong amount](featured/featured-dev-006-release-correctness.png)](featured/featured-dev-006-release-correctness.md)

DEV-006: a healthy control and a candidate both pass /healthz. A fictional transaction of 12,500 minor units in USD must read back identically, and an idempotent retry must leave one record. A candidate returning 1,250 must stop promotion even with HTTP 200. Separate branches cover insufficient samples, a safe return to the last compatible digest (DEV-025) and a schema conflict that needs human review (DEV-024). Numbers are illustrative.

## Ticket cross-reference

All 25 entries are kept. Ticket numbers and diagram numbers are independent; the diagram links are suggested mappings. No project source files were available, so each row is a clearly labelled scenario description. The acceptance column describes a target outcome, not recorded completion. Exercises stay open and their resolutions are left out of the gallery. DEV-018 is a change request, not an incident.

Practice briefs with acceptance checks for all 25 tickets: [ticket index](tickets.md).

| Ticket | Scenario | Acceptance check | Diagrams | Source or status |
|---|---|---|---|---|
| DEV-001 | Jenkins build fails | Identify the first failing stage. The corrected build passes and a deliberately failing test still stops it. | [02](engineering/02-jenkins-architecture.md), [01](architecture/01-end-to-end-cicd-pipeline.md) | Scenario description (no source file available) |
| DEV-002 | Critical vulnerability in a container image | Reject the affected digest, accept the clean fixture and block promotion when the report is missing. | [05](architecture/05-devsecops-pipeline.md), [15](engineering/15-artifact-provenance.md) | Scenario description (no source file available) |
| DEV-003 | Pod enters CrashLoopBackOff | Verify sustained readiness and a stable restart count after exercising the startup path. | [18](engineering/18-kubernetes-startup-and-image-pulls.md) | Scenario description (no source file available) |
| DEV-004 | Pod enters ImagePullBackOff | Confirm the expected immutable image is available to the workload and that the pod starts. | [18](engineering/18-kubernetes-startup-and-image-pulls.md), [15](engineering/15-artifact-provenance.md) | Scenario description (no source file available) |
| DEV-005 | Customers receive HTTP 502 | Trace the request through the gateway to the API. Verify both status and response content. | [17](engineering/17-service-and-gateway-routing.md) | Scenario description (no source file available) |
| DEV-006 | A bad release reaches simulated production | Detect an incorrect transaction response even when health checks pass. Prevent a repeat. | [07](engineering/07-canary-deployment.md), [12](engineering/12-transaction-integrity.md), [30](consulting/30-release-incident-timeline.md) | Scenario description (no source file available) · Featured walkthrough. |
| DEV-007 | Container is terminated for memory use | Replay the load and compare memory, termination events and request success. | [19](engineering/19-capacity-and-autoscaling.md) | Scenario description (no source file available) |
| DEV-008 | Jenkins cannot authenticate to AWS | Use synthetic identity records to show the intended role works while unrelated access stays denied. | [21](architecture/21-delivery-identity-and-approval.md), [29](architecture/29-aws-delivery-reference.md) | Scenario description (no source file available) |
| DEV-009 | Terraform state is locked | Distinguish an active writer from a stale lock and preserve concurrent work. | [27](architecture/27-terraform-staging-and-drift.md) | Scenario description (no source file available) |
| DEV-010 | Transaction latency increases | Compare p95 latency and errors under the same workload before and after the change. | [23](engineering/23-prometheus-and-grafana.md) | Scenario description (no source file available) |
| DEV-011 | Kubernetes node runs out of resources | Check scheduling events and capacity. Confirm pending workloads recover without starving existing pods. | [19](engineering/19-capacity-and-autoscaling.md) | Scenario description (no source file available) |
| DEV-012 | Argo CD reports OutOfSync | Compare desired and observed revisions. Verify sync and application health separately. | [09](architecture/09-gitops-architecture.md) | Scenario description (no source file available) |
| DEV-013 | Application cannot connect to PostgreSQL | Verify a synthetic write and read, then confirm retries do not duplicate the transaction. | [14](engineering/14-compose-startup-and-readiness.md), [13](engineering/13-idempotency-and-safe-retries.md) | Scenario description (no source file available) |
| DEV-014 | TLS certificate expires | Verify hostname, validity interval and chain using local fixtures and a fixed test clock. | [22](architecture/22-tls-and-secrets-rotation.md) | Scenario description (no source file available) |
| DEV-015 | Application secrets require rotation | Demonstrate a safe transition with synthetic values. Confirm the retired value fails and logs stay clean. | [22](architecture/22-tls-and-secrets-rotation.md) | Scenario description (no source file available) |
| DEV-016 | Autoscaling does not respond to demand | Compare demand, available metrics and replica counts through scale-up and recovery. | [19](engineering/19-capacity-and-autoscaling.md) | Scenario description (no source file available) |
| DEV-017 | A deployment causes downtime | Keep a ready endpoint serving requests through a repeated rolling update. | [20](engineering/20-safe-rolling-updates.md) | Scenario description (no source file available) |
| DEV-018 | Developers request a new staging environment | Create an isolated environment from a reusable template. Confirm no production resources change. | [27](architecture/27-terraform-staging-and-drift.md), [16](engineering/16-helm-and-environment-promotion.md) | Scenario description (no source file available) · Change request, not an incident. |
| DEV-019 | Infrastructure configuration drifts | Explain the difference, reconcile the intended configuration and verify a second comparison is clean. | [27](architecture/27-terraform-staging-and-drift.md) | Scenario description (no source file available) |
| DEV-020 | CI/CD pipeline takes too long | Compare stage durations for the same input. Keep required tests and security checks enabled. | [25](consulting/25-pipeline-performance.md) | Scenario description (no source file available) |
| DEV-021 | Kubernetes Service is unreachable | Prove that an in-cluster client can reach the expected endpoint and receive the correct transaction. | [17](engineering/17-service-and-gateway-routing.md) | Scenario description (no source file available) |
| DEV-022 | An unauthorized deployment is attempted | Verify denial and a sanitized audit trail. Confirm an approved release can still proceed. | [21](architecture/21-delivery-identity-and-approval.md) | Scenario description (no source file available) |
| DEV-023 | Application logs stop reaching monitoring | Trace a unique request ID from the application through ingestion and retrieval. | [24](engineering/24-structured-logs-and-evidence.md) | Scenario description (no source file available) |
| DEV-024 | Database migration fails during release | Preserve existing rows, check version compatibility and prove a safe retry or forward repair. | [26](architecture/26-database-migration-safety.md) | Scenario description (no source file available) |
| DEV-025 | Emergency production rollback is required | Identify the last healthy digest, verify schema compatibility, restore service and document recovery time. | [08](engineering/08-automated-rollback.md), [26](architecture/26-database-migration-safety.md) | Scenario description (no source file available) |

## Discrepancies with the existing repository

- Views 01–10 show a generic Java/Maven payments/api service on a cloud cluster. The brief's versions of those topics use Jenkins, FastAPI, PostgreSQL, kind, SonarQube, Trivy and Argo CD. The earlier diagrams are kept and each page explains the difference, rather than duplicating pages.
- `enterprise-devops-platform` was not found among the available repositories, so no titles, paths or evidence could be confirmed.

## Legend and conventions

Blue solid arrows are the normal path, red dashed arrows a failure or denied path, green arrows recovery, grey dashed arrows a return path, purple dashed arrows control or approval, gold dotted arrows telemetry or evidence. Red-tinted cards are failure states, green cards healthy or verified-in-model states, gold cards decisions, and dashed cards proposed or unverified components. Identifiers are fictional.

<sub>Christian Gallon · Czar Financial Technologies · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
