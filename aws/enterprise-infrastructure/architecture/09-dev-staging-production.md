# 09 · Dev, Staging & Production

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Do dev, staging and production differ only in size, and is the same artifact promoted through them?

[![Dev, Staging & Production](09-dev-staging-production.png)](09-dev-staging-production.png)

Files: [editable source](09-dev-staging-production.drawio) · [SVG](09-dev-staging-production.svg) · [PNG](09-dev-staging-production.png) · [LinkedIn 1080 × 1350](../linkedin/09-dev-staging-production-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

Engineers shared one account for dev and prod, a test script once deleted production data, and releases behaved differently in prod than in testing. Building separately for each environment means prod runs something staging never tested.

## Components

| Component | Role in this view |
|---|---|
| CI build | one image in ECR: app:sha-4f2c1 |
| Dev account | 1 Spot task · Aurora Serverless v2 · synthetic data |
| Staging account | prod config · masked prod copy · read-only engineers |
| Prod account | 6–12 tasks · 3 AZs · no standing human access |
| SCPs per OU | two regions only · prod cannot delete backups or logs |

## Numbered flow

1. A commit to main runs CI build and tests and pushes one image to ECR (app:sha-4f2c1).
2. AWS Organizations places dev and staging in the Non-prod OU and prod in the Prod OU. SCPs allow only us-east-1 and us-west-2, and the Prod OU denies deleting backups or logs.
3. Dev (VPC 10.10.0.0/16): 2 AZs, one shared NAT, one Fargate Spot task, Aurora Serverless v2, synthetic data, engineers have PowerUser, auto-stop at night.
4. Staging (10.20.0.0/16): NAT per AZ, 2 tasks with prod's config, Aurora db.r6g.large, masked prod copy refreshed weekly, engineers read-only.
5. Prod (10.30.0.0/16): 3 AZs, 6 to 12 tasks, Aurora db.r6g.2xlarge with Global Database, hourly backups, no standing human access.
6. The same image is promoted: automatic to dev, to staging after integration and load tests, to prod after manual approval with a 10% canary and auto-rollback.
7. Costs scale with the environment: about $600, $2,500 and $12,000 a month in this example.

## Failure symptom and next observation

- **Failure symptom:** A change works in staging and fails in production.
- **Next diagnostic observation:** Diff the environment roots' variables (instance types, NAT mode, endpoints, Multi-AZ) and compare the image digest deployed in each.

Failure scenario: Staging's masked prod copy is refreshed by a script that skips one new table containing email addresses. Real customer emails now sit in an account where engineers have read access. A Macie scan of staging exports would find it.

Diagnostic order:

1. Compare the image digest deployed in each account.
2. Diff the environment config (task count, instance size, feature flags) to separate expected size differences from real drift.
3. Check which SCPs apply to the account when an action is unexpectedly denied.
4. Review the masking job's table list against the current schema.

## Proposed validation

Proposed: a pipeline check that fails the prod deploy when the digest differs from the one approved in staging. Not built; costs and sizes are illustrative.

## Rollback condition

If production differs from staging in an unplanned way, stop the promotion and bring the environment roots back into agreement first.

## Design trade-off

Separate accounts give hard limits on blast radius, quotas and billing, but add cross-account plumbing for networking, logging and deployment roles. The design accepts that cost because a dev mistake must never reach prod.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | The image digest running in prod is compared with the digest that passed staging; a mismatch blocks the release. |
| **Consultant:** impact, cost or continuity | Building separately for each environment means prod runs something staging never tested. What each environment costs and what a failure there costs the business. |
| **Architect:** alternative and deciding constraint | Current decision: One AWS account per environment, the same architecture at different sizes, one image built once and promoted, and SCPs that make prod the strictest. Alternative: One account with three environment roots, as the Terraform examples imply, instead of one account per environment. Simpler billing and access; account separation is worth its cost once production holds real customer data or needs separate guardrails. |

<details>
<summary>Five interview questions</summary>

1. Why build the image once instead of per environment?
2. What does an AWS account boundary give you that a VPC does not?
3. Which differences between staging and prod are acceptable?
4. How would you give staging realistic data without exposing customers?
5. What would you put in the Prod OU's SCPs?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
