# 20 · Terraform State and Locking

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Is this state lock held by an active writer, or is it stale?

[![Terraform State and Locking](20-terraform-state-and-locking.png)](20-terraform-state-and-locking.png)

Files: [editable source](20-terraform-state-and-locking.drawio) · [SVG](20-terraform-state-and-locking.svg) · [PNG](20-terraform-state-and-locking.png) · [LinkedIn 1080 × 1350](../linkedin/20-terraform-state-and-locking-linkedin.png)

## Business impact

Terraform state is the record of every portal resource. Two writers at once can corrupt it; a forced unlock while a run is active can leave half-applied changes that break production.

## Components

| Component | Role in this view |
|---|---|
| Writer A | plan / apply running |
| Lock file | S3 use_lockfile · lock ID, who, when |
| State object | versioned, KMS encrypted |
| Writer B | second apply |
| Lock error | lock already held |
| Is the holder active? | check run, owner, start time |
| Wait or cancel | holder finishes or stops |
| Owner confirms dead run | recorded in the ticket |
| force-unlock <lock ID> | then plan before apply |
| Clean plan | no unexpected changes |

## Numbered flow

1. Writer A starts a plan or apply and acquires the lock (the repository's backend uses the S3 lock file, use_lockfile = true).
2. The lock records an ID, the holder and the start time; state is versioned and encrypted.
3. Writer B tries to apply and receives a lock error.
4. Decide whether the holder is active: check the CI run or the person, and the start time.
5. If it is active, wait or cancel that run properly.
6. If not, the lock owner confirms the run is dead and records it in the ticket.
7. Only then run force-unlock with that exact lock ID, then plan before any apply.

## Failure symptom and next observation

- **Failure symptom:** terraform plan or apply fails with a lock error naming a lock ID, holder and time.
- **Next diagnostic observation:** Look up the holder and start time in the lock information, then the matching CI run or person. That separates an active writer from a stale lock.

## Proposed validation

Proposed: in a sandbox backend, start one apply, attempt a second and confirm it is refused; then simulate a killed run and practise the ownership check. Mock tests cannot exercise a real backend lock.

## Rollback condition

If a force-unlock was done while a run was active, stop all writers, restore the previous state version from S3 versioning and re-plan.

## Design trade-off

The S3 lock file removes the DynamoDB table but needs Terraform 1.10 or later. The earlier view 08 draws a DynamoDB lock table, which the repository keeps only as a commented alternative.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-014 | Terraform state lock not released (Terraform) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the lock ID, holder and timestamp, matched to an active or finished CI run. |
| **Consultant:** impact, cost or continuity | A corrupted state can turn a routine change into hours of recovery; the ownership check costs minutes. |
| **Architect:** alternative and deciding constraint | An alternative is a managed run service that serialises applies so humans never hold locks. It removes most stale locks but adds a platform dependency. Team size and change frequency decide whether that is worth it. |

## Evidence boundary

The brief's planned TKT-022 (state locking) overlapped TKT-014. In the project repository TKT-022 is a TLS certificate ticket, so only TKT-014 maps here.

<details>
<summary>Five interview questions</summary>

1. What does a state lock protect against?
2. How do you prove a lock is stale?
3. Why plan again right after a force-unlock?
4. What is the difference between the S3 lock file and a DynamoDB lock table?
5. How would you recover if two applies had both written state?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
