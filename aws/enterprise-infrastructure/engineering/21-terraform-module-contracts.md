# 21 · Terraform Module Contracts

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Which check catches each kind of mismatch between modules?

[![Terraform Module Contracts](21-terraform-module-contracts.png)](21-terraform-module-contracts.png)

Files: [editable source](21-terraform-module-contracts.drawio) · [SVG](21-terraform-module-contracts.svg) · [PNG](21-terraform-module-contracts.png) · [LinkedIn 1080 × 1350](../linkedin/21-terraform-module-contracts-linkedin.png)

## Business impact

The portal's three environments reuse the same modules. A broken contract between modules stops every environment's pipeline, and a provider upgrade that slips past the lock can change resources nobody meant to change.

## Components

| Component | Role in this view |
|---|---|
| versions.tf | aws >= 5.70, < 6.0 · Terraform >= 1.7 |
| .terraform.lock.hcl | pinned provider version + hashes |
| Environment root | environments/dev/main.tf |
| networking outputs | private_app_subnet_ids |
| compute inputs | variables with types |
| Constraint vs lock conflict | e.g. lock pins 6.x |
| Unused variable | declared, never referenced |
| Invalid reference | output name does not exist |
| Input mismatch | missing or wrong type |
| terraform init | fails on the conflict |
| TFLint | terraform_unused_declarations |
| terraform validate | unsupported attribute |

## Numbered flow

1. versions.tf sets the allowed range: Terraform 1.7 or later and the AWS provider at least 5.70 and below 6.0.
2. terraform init resolves a version inside that range and records it, with hashes, in .terraform.lock.hcl.
3. The environment root wires modules together, for example networking into compute.
4. networking exposes outputs such as private_app_subnet_ids.
5. compute declares typed input variables that receive those outputs.
6. A lock file outside the constraint fails at terraform init.
7. An unused variable is legal Terraform; TFLint's unused-declarations rule catches it.
8. A reference to an output that does not exist fails terraform validate.
9. A missing required input or wrong type also fails terraform validate.

## Failure symptom and next observation

- **Failure symptom:** The validation job fails on one environment after a module change, or environments resolve different provider versions.
- **Next diagnostic observation:** Note which command failed first. init points to providers and locks; validate points to references and types; TFLint points to declarations.

## Proposed validation

Proposed: introduce each mismatch in a disposable copy and confirm the expected command fails, then restore. The project's recorded validate and mock-test output is in `evidence/raw/terraform-test.txt`; it was not re-run here.

## Rollback condition

If a provider upgrade changes resources unexpectedly in plan, restore the previous lock file and constraint before any apply.

## Design trade-off

A narrow provider range with a committed lock file makes runs repeatable but needs deliberate upgrade work. A loose range picks up fixes automatically but risks unreviewed changes.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-015 | Provider version mismatch across environments (Terraform) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the first failing command and its error, per environment. |
| **Consultant:** impact, cost or continuity | Consistent provider versions across environments mean staging results predict production, which protects change success rates. |
| **Architect:** alternative and deciding constraint | An alternative is publishing modules to a private registry with semantic versions instead of local paths. It decouples environments but adds release overhead. The number of teams consuming the modules decides. |

## Evidence boundary

The brief's planned TKT-020 (invalid reference) and TKT-021 (input variable mismatch) map here. In the project repository those IDs are different tickets (SSM session failure and RDS storage), so this view has no repository ticket for those two scenarios.

<details>
<summary>Five interview questions</summary>

1. What does the dependency lock file record that versions.tf does not?
2. Why does TFLint catch problems that terraform validate does not?
3. How would you upgrade the AWS provider across three environments safely?
4. What error does a reference to a missing output produce?
5. When would you move modules to a registry?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
