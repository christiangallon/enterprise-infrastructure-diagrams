# 08 · Terraform Deployment Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Terraform Deployment Architecture](08-terraform-deployment-architecture.png)](08-terraform-deployment-architecture.png)

Files: [editable source](08-terraform-deployment-architecture.drawio) · [SVG](08-terraform-deployment-architecture.svg) · [PNG](08-terraform-deployment-architecture.png) · [LinkedIn 4:5 version](../linkedin/08-terraform-deployment-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A nightly terraform plan with -detailed-exitcode runs against every environment; exit code 2 opens an issue and posts to chat. |
| **Business consequence** | Manual console changes and unreviewed applies cause outages nobody can explain and environments that drift apart. |
| **Architectural decision** | Every change is a pull request, CI plans and policy-checks it, the same plan is applied through dev, staging and prod, and CI assumes roles through OIDC with no stored keys. |

## Business problem

Infrastructure was changed in the console and by laptops with long-lived keys. The team needs reviewed changes, the same code in every environment and a record of who applied what.

## Walkthrough

1. An engineer edits .tf files on a feature branch and opens a pull request.
2. CI runs fmt, validate, tflint and Checkov, then terraform plan, and posts the plan diff to the PR.
3. A peer reviews the plan and approves.
4. Merging to main applies to dev automatically.
5. After dev smoke tests pass, the same plan artifact is applied to staging.
6. Production needs manual approval from two reviewers, then applies the saved plan.
7. Each apply assumes a TerraformDeploy role in the target account through OIDC.
8. State lives in a versioned S3 bucket in the shared-services account, locked with DynamoDB and encrypted with KMS.
9. A nightly plan on every environment detects drift and raises an alert.

## Design trade-off

Applying a saved plan guarantees prod gets exactly what was reviewed, but the plan can go stale if prod changes in between. The apply step fails on a stale plan and the pipeline re-plans rather than forcing it.

## Realistic failure

A failed apply leaves a DynamoDB lock behind. Every later run waits, then fails. Someone runs force-unlock while another apply is genuinely running, and two writers corrupt the state. The runbook requires confirming no run is active first.

## Troubleshooting steps

1. Read the lock item in DynamoDB to see who holds it and since when.
2. Check the CI run history for an apply still in progress before any force-unlock.
3. Restore the previous state version from the S3 bucket if state was damaged.
4. Run terraform plan locally with read-only credentials to inspect drift without changing anything.

## Proposed validation check

Proposed: in a sandbox account, apply the same module twice and expect no changes on the second run; break a resource by hand and confirm the nightly plan detects it. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Module layout, state locking, OIDC role trust and how a plan becomes an apply. |
| **Consultant** | Change risk, audit evidence and how much faster reviewed changes reach production. |
| **Architect** | Where state lives, who can read it and how environments stay identical. |

<details>
<summary>Five interview questions</summary>

1. Why apply a saved plan instead of re-planning in production?
2. What does the DynamoDB lock table prevent?
3. Why is OIDC better than access keys stored in CI?
4. How do you detect drift, and what do you do when you find it?
5. Why is access to Terraform state restricted?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
