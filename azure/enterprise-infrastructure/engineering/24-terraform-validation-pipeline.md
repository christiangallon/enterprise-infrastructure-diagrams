# 24 · Terraform Validation Pipeline

**Status:** Proposed design · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Which read-only check failed, and could any of them have changed Azure?

[![Terraform Validation Pipeline](24-terraform-validation-pipeline.png)](24-terraform-validation-pipeline.png)

Files: [editable source](24-terraform-validation-pipeline.drawio) · [SVG](24-terraform-validation-pipeline.svg) · [PNG](24-terraform-validation-pipeline.png) · [LinkedIn 1080 × 1350](../linkedin/24-terraform-validation-pipeline-linkedin.png)

> **Note:** Lab 06 · Terraform CI/CD Pipeline.

## Business impact

A pipeline that can only read is safe to run on every pull request; a Checkov finding (AZ-013) blocks a misconfiguration before it reaches Azure.

## Components

| Component | Role in this view |
|---|---|
| terraform fmt -check |  |
| init -backend=false + validate |  |
| terraform test | mocked providers |
| TFLint | azurerm ruleset |
| Checkov | policy checks |
| Deploy example | inactive |
| Checkov finding | e.g. public network access (AZ-013) |
| Fix in code or document skip |  |

## Numbered flow

1. terraform fmt -check enforces formatting.
2. init without a backend, then validate, checks syntax and references.
3. terraform test runs against mocked providers; no Azure call is made.
4. TFLint with the azurerm ruleset catches invalid values and unused declarations.
5. Checkov checks security policy.
6. Deployment examples exist but are inactive in this gallery.
7. A Checkov finding is fixed in code or recorded as a documented skip.

## Failure symptom and next observation

- **Failure symptom:** The validation job fails on a Checkov check.
- **Next diagnostic observation:** Read the check ID and the resource it names; decide whether the configuration is wrong or the exception is intended.

## Proposed validation

Proposed: run the five commands locally on the Terraform; none needs credentials. Not run for this gallery; CI is inactive.

## Rollback condition

If a new policy rule blocks every pull request, revert the rule or add a time-limited documented skip.

## Design trade-off

Mocked tests are fast and safe but cannot prove Azure accepts the configuration. Plan against a real subscription is a separate, credentialed step.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| AZ-013 | Terraform deployment fails a Checkov security check |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the first failing command and the Checkov check ID. |
| **Consultant:** impact, cost or continuity | A safe-to-run gate lets reviewers trust every pull request. |
| **Architect:** alternative and deciding constraint | An alternative is adding terraform plan against a test subscription on every PR. Catches more, but needs credentials in CI (view 25). Credential risk decides. |

<details>
<summary>Five interview questions</summary>

1. Why can these checks run without credentials?
2. What does a mocked test prove?
3. How do you record an accepted Checkov exception?
4. What does TFLint add for azurerm?
5. When would you add a credentialed plan?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
