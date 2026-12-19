# 14 · EC2 Launch and Auto Scaling

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** What has to be true for the Auto Scaling group to launch a healthy replacement?

[![EC2 Launch and Auto Scaling](14-ec2-launch-and-auto-scaling.png)](14-ec2-launch-and-auto-scaling.png)

Files: [editable source](14-ec2-launch-and-auto-scaling.drawio) · [SVG](14-ec2-launch-and-auto-scaling.svg) · [PNG](14-ec2-launch-and-auto-scaling.png) · [LinkedIn 1080 × 1350](../linkedin/14-ec2-launch-and-auto-scaling-linkedin.png)

## Business impact

During a traffic spike or a zone problem, the portal depends on Auto Scaling adding healthy instances. If launches fail or new instances never pass health checks, capacity stays flat while demand grows.

## Components

| Component | Role in this view |
|---|---|
| Launch template | t3 instance · IMDSv2 required |
| Instance profile | role for ECR, secret, logs |
| Auto Scaling group | dev 2–4 · prod 2–6 · 2 private subnets |
| User data | install Docker, pull image, start, curl /health |
| Target group | ELB health check · grace 300 s |
| Launch fails | bad profile, AMI, or no subnet capacity |
| Bootstrap fails | image pull or start command error |
| Replaced after grace | instance terminated, new launch |
| Read activity history | launch error vs bootstrap log |
| Target tracking | ASG CPU 60% · warmup 120 s |
| Healthy replacement | in service, passing /health |

## Numbered flow

1. The launch template defines the instance type (t3.micro in dev, t3.medium in prod), the image and IMDSv2.
2. It attaches the instance profile, whose role can pull from ECR, read the app secret and write logs.
3. The Auto Scaling group places instances across two private app subnets (dev 2–4, prod 2–6).
4. User data installs Docker, logs in to ECR, pulls the image, starts the portal and checks /health locally.
5. The instance registers with the target group; the ELB health check decides when it counts, after a 300-second grace period.
6. A launch can be rejected outright: invalid instance profile, unavailable image or no capacity in the subnet.
7. A launch can also succeed and then fail bootstrap; the instance fails health checks and is replaced, which can loop.
8. Read the Auto Scaling activity history and the bootstrap log group to tell the two apart.
9. Target tracking on 60% average CPU sets desired capacity, bounded by min and max.

## Failure symptom and next observation

- **Failure symptom:** Desired capacity is higher than in-service instances, or instances keep launching and terminating every few minutes.
- **Next diagnostic observation:** Auto Scaling activity history: a launch error message means the template, profile or subnet; successful launches followed by health terminations mean bootstrap or the app.

## Proposed validation

Proposed: Terraform mock tests asserting IMDSv2 required, health_check_type ELB and the min/max per environment. The repository includes bad-start-command and user-data tickets for local practice; none run here.

## Rollback condition

If a new launch template version causes failed launches, set the group back to the last known-good version and stop any instance refresh in progress.

## Design trade-off

A long grace period avoids killing slow-starting instances, but delays replacement of truly broken ones. 300 seconds fits Docker install plus image pull on small instances.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-003 | EC2 cannot read secret from Secrets Manager (IAM / EC2) |
| TKT-005 | ASG cannot launch instances (EC2 Auto Scaling) |
| TKT-024 | Container/instance crash loop from bad start command (Application) |
| TKT-025 | User data script failure (EC2) |
| TKT-034 | Seasonal peak overwhelms capacity (Auto Scaling) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Compare GroupDesiredCapacity with GroupInServiceInstances and read the last five activity entries. |
| **Consultant:** impact, cost or continuity | A scale-out that silently fails turns a traffic peak into degraded service exactly when customers are most active. |
| **Architect:** alternative and deciding constraint | An alternative is a pre-baked image with the app installed, which starts faster and avoids user data failures. It needs an image pipeline. How often the app changes, compared with how often the base image changes, decides which is cheaper to run. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between a failed launch and a failed bootstrap?
2. Why does health_check_type ELB matter for replacement?
3. How does the grace period interact with a slow user data script?
4. Why require IMDSv2 in the launch template?
5. When would you pre-bake an image instead of using user data?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
