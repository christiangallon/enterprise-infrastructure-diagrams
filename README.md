# Enterprise Infrastructure Diagrams

Editable cloud architecture diagrams in draw.io format, each with an SVG and PNG export, a LinkedIn 4:5 version and its own explanatory page.
Open any `.drawio` file at https://app.diagrams.net or with the VS Code "Draw.io Integration" extension.

Every set is organized into three categories:

- **Engineering:** how individual technical components work
- **Architecture:** how entire enterprise environments are designed
- **Consulting:** how technology solves business problems

## Diagram sets

| Area | Set | Diagrams |
|---|---|---|
| AWS | [Enterprise Infrastructure](aws/enterprise-infrastructure/) | 10: enterprise overview, VPC networking, multi-AZ HA, traffic flow, security, DR, observability, Terraform, environments, cost (proposed design, with pages, SVG and LinkedIn 4:5 versions) |
| Azure | [Enterprise Infrastructure](azure/enterprise-infrastructure/) | 8: landing zone, hub-and-spoke, identity, Zero Trust, Key Vault, Bastion, DR, governance (proposed design, with pages, SVG and LinkedIn 4:5 versions) |
| DevOps | [Enterprise DevOps Platform](devops/enterprise-devops-platform/) | 10: CI/CD pipeline, Jenkins, Docker, Kubernetes, DevSecOps, blue-green, canary, automated rollback, GitOps, AI-assisted DevOps (proposed design, with pages, SVG and LinkedIn 4:5 versions) |
| Identity | [Enterprise IAM & PAM](identity/enterprise-iam-pam/) | 10: enterprise IAM, joiner-mover-leaver, CyberArk PAM, privileged sessions, SSO, MFA and Conditional Access, JIT with PIM, hybrid identity, machine identity, governance (proposed design, with LinkedIn 4:5 versions) |
| AI | [Czar Intelligence](ai/czar-intelligence/) | 30: enterprise generative AI, RAG, agents, AI security, MLOps, identity-aware retrieval, validation and citations, governance, AWS and Azure options, Kubernetes, LLMOps, evaluation, cost, routing, DR, incident response (proposed design, with SVG and LinkedIn 4:5 versions) |

### Preview: 05 · Czar Intelligence

[![Enterprise Generative AI Architecture](ai/czar-intelligence/architecture/01-enterprise-generative-ai-architecture.png)](ai/czar-intelligence/README.md)

A permission-aware internal AI assistant: the model proposes, an independent control decides. [Open the gallery](ai/czar-intelligence/README.md) · [practice tickets](ai/czar-intelligence/tickets.md)

## Layout

```
<area>/<set>/
├── architecture/
├── engineering/
└── consulting/
```
