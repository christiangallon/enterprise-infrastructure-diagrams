# 22 · Infrastructure Validation Pipeline

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Did the change fail on code, on policy, on a test, or on the workflow itself?

[![Infrastructure Validation Pipeline](22-infrastructure-validation-pipeline.png)](22-infrastructure-validation-pipeline.png)

Files: [editable source](22-infrastructure-validation-pipeline.drawio) · [SVG](22-infrastructure-validation-pipeline.svg) · [PNG](22-infrastructure-validation-pipeline.png) · [LinkedIn 1080 × 1350](../linkedin/22-infrastructure-validation-pipeline-linkedin.png)

## Business impact

The validation pipeline is the gate that keeps unsafe infrastructure changes away from the portal. If engineers cannot tell a policy finding from a broken runner, they either bypass the gate or waste time fixing the wrong thing.

## Components

| Component | Role in this view |
|---|---|
| terraform fmt -check | formatting |
| init + validate | no backend · syntax, references |
| TFLint | unused declarations, naming |
| Checkov | policy checks, documented skips |
| terraform test | mock providers, no AWS |
| Workflow result | inactive in this gallery |
| Formatting diff |  |
| Bad reference |  |
| Unused declaration |  |
| Policy finding | e.g. missing encryption |
| Assertion fails | plan does not match intent |
| Job never runs | runner, permissions, minutes |
| Fix in the PR | re-run the same check locally |
| Fix the workflow | not the Terraform |

## Numbered flow

1. terraform fmt -check fails on any formatting difference.
2. terraform init without a backend, then validate, catches syntax and reference errors.
3. TFLint catches unused declarations and naming problems.
4. Checkov checks security policy; accepted exceptions are documented in the repository.
5. terraform test runs the module tests against mock providers, so no AWS account is used.
6. The workflow reports the results. In this gallery CI is shown but never triggered.
7. A failing check is fixed in the pull request and re-run locally with the same command.
8. A job that never runs, or fails before any check, is a workflow or runner problem, not a Terraform problem.

## Failure symptom and next observation

- **Failure symptom:** The validation job is red on a pull request.
- **Next diagnostic observation:** Open the first failed step. A tool's own error message means a check failed; an error before any tool ran means the workflow itself failed.

## Proposed validation

Proposed: run the same five commands locally (the repository provides scripts for each) and compare with the workflow result. The project's recorded output for Checkov, TFLint-related checks and mock tests is under `evidence/raw/`; not re-run here.

## Rollback condition

If a new Checkov rule blocks every PR, revert the rule change or add a documented, time-limited skip; do not disable the whole job.

## Design trade-off

Running every check on every PR is thorough but slow. The design keeps all five because each catches a different class of defect, and caches providers to keep runs short.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-018 | CI fails on Checkov finding (Checkov) |
| TKT-019 | TFLint unused declarations (TFLint) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the first failing step and whether any tool output appears before the failure. |
| **Consultant:** impact, cost or continuity | A trusted gate lets the team change infrastructure often without raising risk; a flaky gate gets bypassed. |
| **Architect:** alternative and deciding constraint | An alternative is running these checks only in pre-commit hooks. It is faster and free of CI minutes, but cannot be enforced on every contributor. Whether merges must be blocked centrally is the constraint that decides. |

## Evidence boundary

The brief's planned TKT-023 (validation workflow fails) maps here; in the project repository TKT-023 is a NAT cost ticket. Workflows exist in the project repository but none were triggered for this gallery.

<details>
<summary>Five interview questions</summary>

1. Why run terraform init with -backend=false in validation?
2. What can Checkov find that terraform validate cannot?
3. What do mock-provider tests prove, and what can they not prove?
4. How do you tell a workflow failure from a check failure?
5. How should accepted Checkov exceptions be recorded?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
