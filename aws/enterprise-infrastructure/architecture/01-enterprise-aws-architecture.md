# 01 · Enterprise AWS Architecture

**Status:** Proposed design · **Category:** Architecture · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Enterprise AWS Architecture](01-enterprise-aws-architecture.png)](01-enterprise-aws-architecture.png)

Files: [editable source](01-enterprise-aws-architecture.drawio) · [SVG](01-enterprise-aws-architecture.svg) · [PNG](01-enterprise-aws-architecture.png) · [LinkedIn 4:5 version](../linkedin/01-enterprise-aws-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A scheduled Route 53 health check and a synthetic request through CloudFront confirm the primary path; a separate check confirms the us-west-2 replicas are current. |
| **Business consequence** | If one zone, one service or one account mistake can take the customer app down, every outage is a revenue and trust problem. |
| **Architectural decision** | Production runs in two AZs in us-east-1 with private app and data subnets, a pilot-light copy in us-west-2, and every account governed by AWS Organizations, Control Tower and SCPs. |

## Business problem

An example company runs a customer web and mobile app. It needs the app to survive the loss of a data center, keep customer data private, reach on-premises systems over an encrypted link, and give admins one controlled way into every account.

## Walkthrough

1. Customers resolve the app name in Route 53, which returns a CloudFront alias.
2. CloudFront terminates TLS at the edge; AWS WAF and Shield inspect the request before it goes further.
3. Static assets come from S3 as a CloudFront origin. API calls go to the Application Load Balancer, which spans both AZs.
4. The ALB forwards to ECS Fargate tasks in private app subnets (10.0.10.0/24 and 10.0.11.0/24).
5. Tasks read and write Aurora PostgreSQL (writer in us-east-1a, reader for failover in us-east-1b) and cache in ElastiCache Redis.
6. Outbound calls leave through a NAT gateway per AZ; AWS APIs (S3, ECR, Secrets Manager, CloudWatch) are reached through VPC endpoints.
7. Employees and the corporate data center connect over Site-to-Site VPN or Direct Connect.
8. Data replicates to us-west-2: Aurora Global Database (async), S3 Cross-Region Replication, and an ECS service scaled to zero as a pilot light.
9. Every account sits under AWS Organizations; IAM Identity Center provides SSO, and the Log Archive and Security accounts collect CloudTrail, Config, GuardDuty and Security Hub findings.

## Design trade-off

A pilot light in us-west-2 costs far less than a second full stack, but recovery takes longer because compute must scale from zero and the Aurora secondary must be promoted. Diagram 06 shows the warm-standby option for the tier that needs faster recovery.

## Realistic failure

Someone removes the S3 VPC endpoint route from one private route table. Tasks in that AZ now reach S3 through the NAT gateway: it still works, so nobody notices, but NAT data charges rise and S3 bucket policies that require the endpoint start denying requests from that AZ only.

## Troubleshooting steps

1. Compare ALB target health per AZ to see whether the problem is limited to one zone.
2. Check the private route tables for the S3 gateway endpoint and the 0.0.0.0/0 route to the local NAT gateway.
3. Read CloudTrail in the Log Archive account for recent route-table or endpoint changes.
4. Check VPC Flow Logs for traffic to S3 public ranges leaving through the NAT gateway.

## Proposed validation check

Proposed: run a game day in a non-production copy that stops all tasks in one AZ and confirm the ALB keeps serving from the other; separately check Aurora Global Database replication lag in CloudWatch. Not run; the platform is an example design.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Subnet layout, route tables, endpoints and how each tier reaches the next on a named port. |
| **Consultant** | What the platform costs to run, how much a regional outage would cost the business, and whether pilot light is enough for the app's tier. |
| **Architect** | Account boundaries, the failure domains (AZ, region, account) and which decisions are fixed early versus easy to change later. |

<details>
<summary>Five interview questions</summary>

1. Why put the ECS tasks and the database in private subnets?
2. What does a VPC endpoint give you that the NAT gateway does not?
3. What has to happen in us-west-2 before it can serve traffic in a pilot-light design?
4. Why separate Log Archive and Security accounts from the workload account?
5. Where would you put AWS WAF, and what does it not protect against?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
