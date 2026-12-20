# 27 · Terraform Staging and Drift

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we create a new staging environment and review drift without touching production or another writer's work?

[![Terraform Staging and Drift](27-terraform-staging-and-drift.png)](27-terraform-staging-and-drift.png)

Files: [editable source](27-terraform-staging-and-drift.drawio) · [SVG](27-terraform-staging-and-drift.svg) · [PNG](27-terraform-staging-and-drift.png) · [LinkedIn 1080 × 1350](../linkedin/27-terraform-staging-and-drift-linkedin.png)

## Business impact

A staging environment created from the production state, or a forced unlock during someone else's apply, can change production. DEV-018, DEV-009 and DEV-019 all depend on these boundaries.

## Components

| Component | Role in this view |
|---|---|
| Staging request | DEV-018 change request |
| Reusable module | same inputs, new values |
| Isolated state | staging-2 key, not prod |
| Writer lock | one apply at a time |
| Approval boundary | plan reviewed first |
| Lock held | active writer or stale? |
| Drift detected | plan shows unexpected diff |
| Review and reconcile | second plan clean |
| Wait or confirm owner | never force blindly |

## Numbered flow

1. A developer raises a change request for a new staging environment (DEV-018).
2. The environment reuses the same module with new values.
3. It writes to its own state key, never the production key.
4. A writer lock allows one apply at a time.
5. The plan is reviewed and approved before apply.
6. If the lock is held, confirm whether a writer is active or the lock is stale (DEV-009).
7. If plan shows an unexpected diff, review and reconcile, then confirm a clean second plan (DEV-019).

## Failure symptom and next observation

- **Failure symptom:** terraform apply waits on a lock, or plan shows changes nobody made in code.
- **Next diagnostic observation:** Read the lock's owner and creation time, and check whether that run is still active.

## Proposed validation

Proposed: plan a new staging environment from the module and confirm the plan touches no production resources. No Terraform was run.

## Rollback condition

If the plan for the new environment lists any production resource, stop and fix the backend key before applying.

## Design trade-off

Separate state per environment adds backend configuration but limits the blast radius of every apply.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-009 | Terraform state is locked |
| DEV-018 | Developers request a new staging environment |
| DEV-019 | Infrastructure configuration drifts |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: state key in the backend configuration and the resource addresses in the plan. |
| **Consultant:** impact, cost or continuity | Self-service environments speed up developers without risking production. |
| **Architect:** alternative and deciding constraint | An alternative is Terraform workspaces in one backend. Less configuration, but easier to apply to the wrong workspace. Team size and access separation decide. |

<details>
<summary>Five interview questions</summary>

1. Why must each environment have its own state?
2. How do you tell an active writer from a stale lock?
3. What should a plan for a new environment never contain?
4. When is force-unlock acceptable?
5. Workspaces or separate backends: which would you choose, and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
