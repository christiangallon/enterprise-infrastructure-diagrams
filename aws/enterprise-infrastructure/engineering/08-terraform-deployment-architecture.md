# 08 · Terraform Deployment Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** How does a Terraform change travel from a pull request to production, and what stops a bad one?

[![Terraform Deployment Architecture](08-terraform-deployment-architecture.png)](08-terraform-deployment-architecture.png)

Files: [editable source](08-terraform-deployment-architecture.drawio) · [SVG](08-terraform-deployment-architecture.svg) · [PNG](08-terraform-deployment-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/08-terraform-deployment-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design. This view also shows a DynamoDB lock table; the project's backend uses the S3 backend with use_lockfile = true and keeps DynamoDB only as a commented alternative. View 20 shows the implemented locking.

## Business impact

Infrastructure was changed in the console and by laptops with long-lived keys. The team needs reviewed changes, the same code in every environment and a record of who applied what. Manual console changes and unreviewed applies cause outages nobody can explain and environments that drift apart.

## Components

| Component | Role in this view |
|---|---|
| Pull request | engineer edits .tf files on a branch |
| CI plan | fmt, validate, tflint, Checkov · plan posted to the PR |
| Apply to dev, then staging | same plan artifact · OIDC role per account |
| Apply to prod | saved plan, no stored keys |
| Remote state | S3 + DynamoDB lock + KMS in shared services |
| Drift detection | nightly plan on every environment |

## Numbered flow

1. An engineer edits .tf files on a feature branch and opens a pull request.
2. CI runs fmt, validate, tflint and Checkov, then terraform plan, and posts the plan diff to the PR.
3. A peer reviews the plan and approves.
4. Merging to main applies to dev automatically.
5. After dev smoke tests pass, the same plan artifact is applied to staging.
6. Production needs manual approval from two reviewers, then applies the saved plan.
7. Each apply assumes a TerraformDeploy role in the target account through OIDC.
8. State lives in a versioned S3 bucket in the shared-services account, locked with DynamoDB and encrypted with KMS.
9. A nightly plan on every environment detects drift and raises an alert.

## Failure symptom and next observation

- **Failure symptom:** A plan in CI differs from what was reviewed, or an apply waits on a lock.
- **Next diagnostic observation:** Compare the plan file's hash with the one approved, and read the lock's owner and creation time.

Failure scenario: A failed apply leaves a DynamoDB lock behind. Every later run waits, then fails. Someone runs force-unlock while another apply is genuinely running, and two writers corrupt the state. The runbook requires confirming no run is active first.

Diagnostic order:

1. Read the lock item in DynamoDB to see who holds it and since when.
2. Check the CI run history for an apply still in progress before any force-unlock.
3. Restore the previous state version from the S3 bucket if state was damaged.
4. Run terraform plan locally with read-only credentials to inspect drift without changing anything.

## Proposed validation

Proposed: in a sandbox account, apply the same module twice and expect no changes on the second run; break a resource by hand and confirm the nightly plan detects it. Not run.

## Rollback condition

If an apply fails halfway, do not force-unlock until the owning run is confirmed stopped; re-plan from the current state.

## Design trade-off

Applying a saved plan guarantees prod gets exactly what was reviewed, but the plan can go stale if prod changes in between. The apply step fails on a stale plan and the pipeline re-plans rather than forcing it.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-014 | Terraform state lock not released (Terraform) |
| TKT-018 | CI fails on Checkov finding (Checkov) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A nightly terraform plan with -detailed-exitcode runs against every environment; exit code 2 opens an issue and posts to chat. |
| **Consultant:** impact, cost or continuity | Manual console changes and unreviewed applies cause outages nobody can explain and environments that drift apart. Change risk, audit evidence and how much faster reviewed changes reach production. |
| **Architect:** alternative and deciding constraint | Current decision: Every change is a pull request, CI plans and policy-checks it, the same plan is applied through dev, staging and prod, and CI assumes roles through OIDC with no stored keys. Alternative: S3 native lockfile instead of DynamoDB, as the Terraform uses. One fewer resource to secure and pay for; it requires Terraform 1.10 or later for the lockfile feature and S3 conditional writes. |

<details>
<summary>Five interview questions</summary>

1. Why apply a saved plan instead of re-planning in production?
2. What does the DynamoDB lock table prevent?
3. Why is OIDC better than access keys stored in CI?
4. How do you detect drift, and what do you do when you find it?
5. Why is access to Terraform state restricted?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
