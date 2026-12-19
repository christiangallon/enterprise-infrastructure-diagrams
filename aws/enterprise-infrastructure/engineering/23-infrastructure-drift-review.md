# 23 · Infrastructure Drift Review

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** What changed outside Terraform, and should the code adopt it or undo it?

[![Infrastructure Drift Review](23-infrastructure-drift-review.png)](23-infrastructure-drift-review.png)

Files: [editable source](23-infrastructure-drift-review.drawio) · [SVG](23-infrastructure-drift-review.svg) · [PNG](23-infrastructure-drift-review.png) · [LinkedIn 1080 × 1350](../linkedin/23-infrastructure-drift-review-linkedin.png)

## Business impact

A console change to a portal security group can open access or break traffic without any review. Applying blindly can undo an emergency fix; ignoring drift leaves the code describing something that no longer exists.

## Components

| Component | Role in this view |
|---|---|
| Intended configuration | Git · reviewed modules |
| Recorded state | what Terraform last applied |
| Real resource | security group in the account |
| terraform plan | refresh compares all three |
| Out-of-band change | simulated console edit |
| Plan shows a diff | unexpected change listed |
| Review with owner | why was it changed? |
| Adopt into code | PR that matches reality |
| Revert via apply | after approval |
| Second plan clean | no changes |

## Numbered flow

1. The intended configuration lives in Git as reviewed modules.
2. State records what Terraform last applied.
3. The real resource is what exists in the account now.
4. terraform plan refreshes and compares all three.
5. A simulated console edit changes the real security group.
6. Plan lists the unexpected difference.
7. The owner reviews why it changed.
8. Either a pull request adopts the change into code, or an approved apply reverts it.
9. A second plan shows no changes.

## Failure symptom and next observation

- **Failure symptom:** terraform plan shows changes on a pull request that did not touch those resources.
- **Next diagnostic observation:** Find the resource's CloudTrail events since the last apply. A console or CLI call by a person confirms out-of-band drift rather than a code change.

## Proposed validation

Proposed: simulate the edit in a sandbox, run plan, record the diff, then reconcile and confirm a clean second plan. The repository's TKT-016 ticket frames the exercise; not run here.

## Rollback condition

If the out-of-band change was an emergency fix, do not revert it; adopt it into code first, then review.

## Design trade-off

Scheduled drift detection finds changes early but needs read access to every environment. The design accepts that because silent drift undermines every later plan.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-016 | Manual console change causes drift (Terraform) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: plan output for resources not in the PR, and CloudTrail events by person since the last apply. |
| **Consultant:** impact, cost or continuity | Catching drift before it becomes an incident avoids audit findings about unreviewed production changes. |
| **Architect:** alternative and deciding constraint | An alternative is denying console write access with SCPs or permission boundaries so drift cannot happen. That removes the problem but also removes emergency access. Whether a break-glass path exists decides. |

<details>
<summary>Five interview questions</summary>

1. What are the three things a plan compares?
2. Why should a person decide between adopting and reverting drift?
3. How do you find who made an out-of-band change?
4. When is reverting drift the wrong choice?
5. How would you prevent console changes without losing emergency access?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
