# Enterprise DevOps Platform — diagram set

Ten editable draw.io diagrams. Each one has a `.drawio` source (open at https://app.diagrams.net, or with the VS Code "Draw.io Integration" extension), an SVG and a 2× PNG export, a LinkedIn 4:5 version in [`linkedin/`](linkedin/), and its own page.

Each page covers the business problem, a numbered walkthrough, one design trade-off, one realistic failure, troubleshooting steps, a proposed validation check, engineer / consultant / architect perspectives and five interview questions.

**Status:** Proposed design. Every diagram carries a status label and footer; nothing here has been deployed or measured.

All ten follow one example service, `payments/api`, from commit to production: built by CI, packaged as a container, run on Kubernetes, released progressively, and managed through Git. Versions, thresholds and timings are illustrative.

| # | Diagram | Category | What it demonstrates |
|---|---|---|---|
| 01 | [End-to-End CI/CD Pipeline](architecture/01-end-to-end-cicd-pipeline.md) | Architecture | Code commit through production deployment, gates, shared services, DORA metrics |
| 02 | [Jenkins Architecture](engineering/02-jenkins-architecture.md) | Engineering | Controller, label-based agents (Kubernetes pods, static, autoscaling), config as code |
| 03 | [Docker Container Architecture](engineering/03-docker-container-architecture.md) | Engineering | Multi-stage builds, image layers, registry tags vs. digests, the runtime stack on a host |
| 04 | [Kubernetes Architecture](engineering/04-kubernetes-architecture.md) | Engineering | Control plane, worker nodes, pods, Services, Ingress, the object model, what `kubectl apply` does |
| 05 | [DevSecOps Pipeline](architecture/05-devsecops-pipeline.md) | Architecture | A security control and gate in every stage, one findings loop, risk-based prioritization |
| 06 | [Blue-Green Deployment](engineering/06-blue-green-deployment.md) | Engineering | Two environments, test-then-switch, instant rollback, expand/contract database changes |
| 07 | [Canary Deployment](engineering/07-canary-deployment.md) | Engineering | Weighted traffic, automated canary analysis, progressive steps, abort path |
| 08 | [Automated Rollback](engineering/08-automated-rollback.md) | Engineering | Health signals, agreed rollback rules, an example timeline, rollback mechanisms by layer |
| 09 | [GitOps Architecture](architecture/09-gitops-architecture.md) | Architecture | Git as source of truth, pull-based agents per cluster, drift correction, push vs. pull |
| 10 | [AI-Assisted DevOps](consulting/10-ai-assisted-devops.md) | Consulting | AI agents mapped to business problems, guardrails, risk-tiered approval gates, measured outcomes |

Kubernetes objects use the official Kubernetes icons bundled with draw.io; other tools are shown as labeled badges.
