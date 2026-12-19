# 02 · VPC Network Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![VPC Network Architecture](02-vpc-network-architecture.png)](02-vpc-network-architecture.png)

Files: [editable source](02-vpc-network-architecture.drawio) · [SVG](02-vpc-network-architecture.svg) · [PNG](02-vpc-network-architecture.png) · [LinkedIn 4:5 version](../linkedin/02-vpc-network-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A script compares every route table and security group with the intended layout (rt-public, rt-app-a, rt-app-b, rt-data; alb-sg → app-sg → db-sg) and reports differences. |
| **Business consequence** | A route or rule added by hand can put the database on the internet, or send all egress through one AZ so a single NAT failure takes both zones down. |
| **Architectural decision** | Three tiers across two AZs with a /24 per tier per AZ, a route table per app subnet so egress stays in-zone, and a data tier with no default route at all. |

## Business problem

The team needs a network where only the load balancer and NAT gateways are public, each tier can reach the next on one port, AWS APIs are reached privately, and the corporate network is reachable through the Transit Gateway.

## Walkthrough

1. Internet clients reach the ALB nodes in Public A (10.0.0.0/24) and Public B (10.0.1.0/24) on 443 through the internet gateway igw-0a1b.
2. rt-public sends 0.0.0.0/0 to the internet gateway; only the ALB and NAT gateways live in these subnets.
3. The ALB forwards to the app tier in App A (10.0.10.0/24) and App B (10.0.11.0/24) on 8080.
4. rt-app-a and rt-app-b send 0.0.0.0/0 to the NAT gateway in the same AZ, so losing one AZ does not break egress in the other.
5. The app tier reaches Aurora and ElastiCache in Data A and Data B on 5432 and the Redis port.
6. rt-data has no default route. Its only non-local route is 172.16.0.0/12 to the Transit Gateway.
7. S3 is reached through a free gateway endpoint; ECR, Secrets Manager and CloudWatch Logs through interface endpoints.
8. Security groups chain alb-sg → app-sg → db-sg; network ACLs add a stateless subnet-level allow or deny.
9. The Transit Gateway connects the shared services VPC (10.1.0.0/16) and, over IPsec VPN, the corporate network (172.16.0.0/12).

## Design trade-off

One NAT gateway per AZ costs more than a single shared one, but a shared NAT makes the other AZ depend on it. The design pays for two in production; diagram 09 shows dev using one shared NAT to save money.

## Realistic failure

An engineer opens 5432 on db-sg to 10.0.0.0/16 to debug a connection. The ALB subnets can now reach the database. Nothing breaks, so it stays. The drift script flags it because db-sg should only allow app-sg as a source.

## Troubleshooting steps

1. Use VPC Reachability Analyzer from the source ENI to the destination to see which route or rule blocks or allows the path.
2. Check that the subnet is associated with the route table you expect, not the main route table.
3. Compare security group references (source = app-sg) with CIDR-based rules that may be too broad.
4. Read VPC Flow Logs for REJECT records on the destination port to separate security group from NACL problems.

## Proposed validation check

Proposed: run Reachability Analyzer for four paths (internet to ALB allowed, internet to app denied, app to db allowed, ALB to db denied) in a non-production VPC. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Exact CIDRs, route table associations, endpoint policies and the security group chain. |
| **Consultant** | Network cost drivers (NAT data processing, cross-AZ traffic, interface endpoints per AZ) and how much isolation the business needs. |
| **Architect** | IP address planning across accounts and on-premises, so VPCs never overlap and can always join the Transit Gateway. |

<details>
<summary>Five interview questions</summary>

1. Why does each app subnet have its own route table?
2. What is the difference between a security group and a network ACL?
3. Why does the data tier have no default route?
4. When would you choose an interface endpoint over the NAT gateway?
5. How would you plan CIDRs so this VPC can later connect to others through the Transit Gateway?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
