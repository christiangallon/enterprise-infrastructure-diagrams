# 02 · Joiner-Mover-Leaver Automation

**Status:** Proposed design · **Category:** Engineering · [Back to the overview](../README.md)

[![Joiner-Mover-Leaver Automation](02-joiner-mover-leaver-automation.png)](02-joiner-mover-leaver-automation.png)

Files: [editable source](02-joiner-mover-leaver-automation.drawio) · [PNG](02-joiner-mover-leaver-automation.png) · [LinkedIn 4:5 version](../linkedin/02-joiner-mover-leaver-automation-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | After each HR event, a verification step re-reads the target systems and raises an alert for any removal that did not happen. |
| **Business consequence** | A mover who keeps payment-initiation rights after joining Treasury can create payments nobody expects them to. |
| **Architectural decision** | Removal is part of the same workflow as granting: a move removes old roles in the same run that adds new ones, then verifies both. |

## Business problem

Access piles up when people move teams, because adding access is urgent and removing it is not. Contractors are the worst case: their end date is known in advance, yet accounts often stay active after it.

## Walkthrough

1. Joiner: the HR hire event creates Jordan Lee's AD account, mailbox and birthright groups for Payments Ops.
2. SailPoint checks the new roles against SoD rules before provisioning.
3. Mover: Jordan moves to Treasury. The same run removes PAY-OPS groups and adds Treasury groups.
4. Leaver: on the leave date the account is disabled within an hour, sessions and refresh tokens are revoked, and group memberships are removed.
5. Contractor: Alex Kim's sponsor is reminded 14 days before the end date. An extension needs sponsor approval; otherwise access ends on the date.
6. Verification: each change is read back from AD, Entra and the apps. A mismatch opens an exception with the IAM Operations team.

## Design trade-off

Same-day removal on a move can break a handover, since Jordan may still need read access to Payments for a week. The design allows a time-boxed, approved overlap instead of delaying the removal by default.

## Realistic failure

The payments app connector times out during the mover run. SailPoint marks the task complete but the app role remains. The verification step finds it because it reads the app, not SailPoint's own status.

## Proposed validation check

In the lab, replay synthetic HR events (hire, transfer, leave) against Keycloak with a Python script, run it twice to show it is idempotent, then assert that Jordan's Payments group is gone after the transfer. Planned, not yet run.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **IAM administration:** Process a synthetic transfer by hand and record what had to be removed.
- **IAM engineering:** Write an idempotent mover script against the Keycloak admin REST API, with a check that fails when an old group remains.

<details>
<summary>Five interview questions</summary>

1. Why is the mover case riskier than the joiner or leaver case?
2. How do you make a provisioning script safe to run twice?
3. What should happen when a revocation fails partway through?
4. How would you handle a contractor whose end date passes while their sponsor is on leave?
5. Which systems should the verification step read, and why not trust SailPoint's task status?

</details>
