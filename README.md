# Enterprise Infrastructure Diagrams

Editable cloud architecture diagrams in draw.io format, each with an SVG and PNG export, a LinkedIn version and its own explanatory page.
Open any `.drawio` file at https://app.diagrams.net or with the VS Code "Draw.io Integration" extension.

Every set is organized into three categories:

- **Engineering:** how individual technical components work
- **Architecture:** how entire enterprise environments are designed
- **Consulting:** how technology solves business problems

## Diagram sets

| Area | Set | Diagrams |
|---|---|---|
| AWS | [01 · Enterprise AWS Cloud Infrastructure](aws/enterprise-infrastructure/README.md) | 30 views plus a featured walkthrough (TKT-001 and TKT-002): the Czar Customer Financial Portal on EC2 Auto Scaling, ALB and RDS PostgreSQL, from NAT routing and security groups to Terraform state, drift, budgets, backup, guardrails and peak load. 35 tickets cross-referenced, with [practice briefs](aws/enterprise-infrastructure/tickets.md) (proposed design) |
| Azure | [03 · Enterprise Azure Cloud Infrastructure & Operations Platform](azure/enterprise-infrastructure/README.md) | 30 views plus a featured walkthrough (AZ-005): landing zone, hub-and-spoke, private AKS, web app scale set, private endpoint DNS, hybrid firewall, PIM, Terraform delivery, backup and regional recovery. 10 labs and 25 tickets cross-referenced, with [practice briefs](azure/enterprise-infrastructure/tickets.md) (proposed design) |
| DevOps | [02 · Enterprise DevOps Engineering Platform](devops/enterprise-devops-platform/README.md) | 30 views plus a featured walkthrough (DEV-006): a Transaction API release that passes health checks but returns the wrong amount, from Jenkins and provenance to canary correctness, rollback and migration safety. 25 tickets with acceptance checks and [practice briefs](devops/enterprise-devops-platform/tickets.md) (proposed design) |
| Identity | [Enterprise IAM & PAM](identity/enterprise-iam-pam/) | 10: enterprise IAM, joiner-mover-leaver, CyberArk PAM, privileged sessions, SSO, MFA and Conditional Access, JIT with PIM, hybrid identity, machine identity, governance. 35 proposed [practice tickets](identity/enterprise-iam-pam/tickets.md) (proposed design, with LinkedIn 4:5 versions) |
| AI | [Czar Intelligence](ai/czar-intelligence/) | 30: enterprise generative AI, RAG, agents, AI security, MLOps, identity-aware retrieval, validation and citations, governance, AWS and Azure options, Kubernetes, LLMOps, evaluation, cost, routing, DR, incident response (proposed design, with SVG and LinkedIn 4:5 versions) |

### Preview: 01 · Enterprise AWS Cloud Infrastructure

[![01 · Enterprise AWS Architecture](aws/enterprise-infrastructure/architecture/01-enterprise-aws-architecture.png)](aws/enterprise-infrastructure/README.md)

Keep the Czar Customer Financial Portal serving balances and documents during traffic spikes. [Open the section](aws/enterprise-infrastructure/README.md) · [practice tickets](aws/enterprise-infrastructure/tickets.md)

### Preview: 02 · Enterprise DevOps Engineering Platform

[![02 · End-to-End CI/CD Pipeline](devops/enterprise-devops-platform/architecture/01-end-to-end-cicd-pipeline.png)](devops/enterprise-devops-platform/README.md)

A release passes every health check and returns the wrong amount: find the build, limit exposure, prevent a repeat. [Open the section](devops/enterprise-devops-platform/README.md) · [practice tickets](devops/enterprise-devops-platform/tickets.md)

### Preview: 03 · Enterprise Azure Cloud Infrastructure & Operations Platform

[![03 · Azure Enterprise Landing Zone](azure/enterprise-infrastructure/architecture/01-azure-enterprise-landing-zone.png)](azure/enterprise-infrastructure/README.md)

Migrate legacy services to Azure, and see how a private dependency can be unreachable while the application is healthy. [Open the section](azure/enterprise-infrastructure/README.md) · [practice tickets](azure/enterprise-infrastructure/tickets.md)

### Preview: 05 · Czar Intelligence

[![Enterprise Generative AI Architecture](ai/czar-intelligence/architecture/01-enterprise-generative-ai-architecture.png)](ai/czar-intelligence/README.md)

A permission-aware internal AI assistant: the model proposes, an independent control decides. [Open the gallery](ai/czar-intelligence/README.md) · [practice tickets](ai/czar-intelligence/tickets.md)

## Layout

```
<area>/<set>/
├── README.md        section index, reading path, ticket cross-reference
├── architecture/
├── engineering/
├── consulting/
├── featured/        featured walkthrough (where present)
└── linkedin/        1080 × 1350 layouts
```
