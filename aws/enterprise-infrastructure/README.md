# AWS Enterprise Infrastructure — diagram set

Ten editable draw.io diagrams. Each one has a `.drawio` source (open at https://app.diagrams.net, or with the VS Code "Draw.io Integration" extension), an SVG and a 2× PNG export, a LinkedIn 4:5 version in [`linkedin/`](linkedin/), and its own page.

Each page covers the business problem, a numbered walkthrough, one design trade-off, one realistic failure, troubleshooting steps, a proposed validation check, engineer / consultant / architect perspectives and five interview questions.

**Status:** Proposed design. Every diagram carries a status label and footer; nothing here has been deployed or measured.

All ten describe one example platform: a customer web app on ECS Fargate + Aurora in us-east-1, with disaster recovery in us-west-2 and a multi-account AWS Organizations setup. Costs and sizes are illustrative.

| # | Diagram | Category | What it demonstrates |
|---|---|---|---|
| 01 | [Enterprise AWS Architecture](architecture/01-enterprise-aws-architecture.md) | Architecture | Complete infrastructure overview |
| 02 | [VPC Network Architecture](engineering/02-vpc-network-architecture.md) | Engineering | Subnets, CIDRs, route tables, NAT, internet + transit gateways, endpoints |
| 03 | [Multi-AZ High Availability](architecture/03-multi-az-high-availability.md) | Architecture | Three AZs, one failing; how each tier recovers on its own |
| 04 | [Application Traffic Flow](engineering/04-application-traffic-flow.md) | Engineering | One request in 9 numbered steps, plus a latency budget |
| 05 | [AWS Security Architecture](architecture/05-aws-security-architecture.md) | Architecture | Five layers of defense in depth + detect/respond pipeline |
| 06 | [Disaster Recovery Architecture](architecture/06-disaster-recovery-architecture.md) | Architecture | DR strategy spectrum, warm-standby build, failover runbook |
| 07 | [Monitoring & Observability](engineering/07-monitoring-observability.md) | Engineering | Emit → collect → analyze → alert → respond → learn |
| 08 | [Terraform Deployment Architecture](engineering/08-terraform-deployment-architecture.md) | Engineering | PR → plan → review → staged apply via OIDC, remote state, drift |
| 09 | [Dev, Staging & Production](architecture/09-dev-staging-production.md) | Architecture | Account isolation, OU tree, build-once promotion, env differences |
| 10 | [Cost Optimization Architecture](consulting/10-cost-optimization-architecture.md) | Consulting | Spend by area, lever per area, savings, FinOps loop |

Colors follow AWS service categories: orange compute, purple networking, magenta database, green storage, red security, pink management.
