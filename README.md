# Enterprise Infrastructure Diagrams

Editable cloud architecture diagrams in draw.io format, each with a PNG preview.
Open any `.drawio` file at https://app.diagrams.net or with the VS Code "Draw.io Integration" extension.

Every set is organized into three categories:

- **Engineering:** how individual technical components work
- **Architecture:** how entire enterprise environments are designed
- **Consulting:** how technology solves business problems

## Diagram sets

| Area | Set | Diagrams |
|---|---|---|
| AWS | [Enterprise Infrastructure](aws/enterprise-infrastructure/) | 10: enterprise overview, VPC networking, multi-AZ HA, traffic flow, security, DR, observability, Terraform, environments, cost |
| Azure | [Enterprise Infrastructure](azure/enterprise-infrastructure/) | 8: landing zone, hub-and-spoke, identity, Zero Trust, Key Vault, Bastion, DR, governance |
| DevOps | [Enterprise DevOps Platform](devops/enterprise-devops-platform/) | 10: CI/CD pipeline, Jenkins, Docker, Kubernetes, DevSecOps, blue-green, canary, automated rollback, GitOps, AI-assisted DevOps |

## Layout

```
<area>/<set>/
├── architecture/
├── engineering/
└── consulting/
```
