# AWS Enterprise Infrastructure — diagram set

Ten editable draw.io diagrams. Each one has a `.drawio` source (open at https://app.diagrams.net, or with the VS Code "Draw.io Integration" extension) and a `.png` preview.

All ten describe one example platform: a customer web app on ECS Fargate + Aurora in us-east-1, with disaster recovery in us-west-2 and a multi-account AWS Organizations setup. Costs and sizes are illustrative.

| # | Diagram | Category | What it demonstrates |
|---|---|---|---|
| 01 | Enterprise AWS Architecture | Architecture | Complete infrastructure overview |
| 02 | VPC Network Architecture | Engineering | Subnets, CIDRs, route tables, NAT, internet + transit gateways, endpoints |
| 03 | Multi-AZ High Availability | Architecture | Three AZs, one failing; how each tier recovers on its own |
| 04 | Application Traffic Flow | Engineering | One request in 9 numbered steps, plus a latency budget |
| 05 | AWS Security Architecture | Architecture | Five layers of defense in depth + detect/respond pipeline |
| 06 | Disaster Recovery Architecture | Architecture | DR strategy spectrum, warm-standby build, failover runbook |
| 07 | Monitoring & Observability | Engineering | Emit → collect → analyze → alert → respond → learn |
| 08 | Terraform Deployment Architecture | Engineering | PR → plan → review → staged apply via OIDC, remote state, drift |
| 09 | Dev, Staging & Production | Architecture | Account isolation, OU tree, build-once promotion, env differences |
| 10 | Cost Optimization Architecture | Consulting | Spend by area, lever per area, savings, FinOps loop |

Colors follow AWS service categories: orange compute, purple networking, magenta database, green storage, red security, pink management.
