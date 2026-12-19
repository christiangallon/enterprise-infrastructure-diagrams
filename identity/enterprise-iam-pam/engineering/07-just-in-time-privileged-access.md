# 07 · Just-in-Time Privileged Access with Entra PIM

**Status:** Proposed design · **Category:** Engineering · [Back to the overview](../README.md)

[![Just-in-Time Privileged Access with Entra PIM](07-just-in-time-privileged-access.png)](07-just-in-time-privileged-access.png)

Files: [editable source](07-just-in-time-privileged-access.drawio) · [PNG](07-just-in-time-privileged-access.png) · [LinkedIn 4:5 version](../linkedin/07-just-in-time-privileged-access-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | After each activation expires, a script lists all active role assignments at the scope; any assignment not made by PIM raises an alert. |
| **Business consequence** | Standing admin roles turn every stolen admin session into full control of production data. |
| **Architectural decision** | Privileged Azure and Entra roles are eligible, not active. Activation is time-boxed, scoped to a resource group, and approved for production data. |

## Business problem

Engineers need admin rights for short tasks, but standing roles stay active for years. The firm wants zero standing access to production data roles without slowing down urgent work.

## Walkthrough

1. Priya Raman is eligible, not active, for SQL DB Contributor on rg-payments-data, with a 4-hour maximum.
2. She requests activation for 2 hours with a justification and a change reference.
3. PIM checks MFA now (CA03), that the eligibility has not expired, and that the duration is within the maximum.
4. A data platform owner approves. Self-approval is not allowed.
5. The role becomes active on rg-payments-data only, until 12:05.
6. Priya works as herself in the Azure portal or CLI. There is no shared password.
7. PIM removes the assignment at the end time.
8. A post-expiry check confirms that no active assignment remains.

## Design trade-off

Approval for every activation adds delay. The design requires approval for production data roles only, and uses self-activation with MFA and justification in lower environments, so approvers do not start rubber-stamping.

## Realistic failure

An old active assignment created before PIM onboarding is never converted to eligible, so Priya has standing access anyway. The post-expiry check finds it because it lists every active assignment, not only those PIM created.

## Proposed validation check

Proposed: in a non-production subscription, activate, wait for expiry, then run the assignment listing and expect zero active privileged assignments for Priya. In the lab, the same logic can be tested against a synthetic assignment file.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **PAM/CyberArk engineering:** Compare PIM activation with a CyberArk PSM session for one admin task and decide which control fits.
- **Enterprise IAM architecture:** Define PIM role settings (maximum duration, approval, MFA) for each privileged role tier.

<details>
<summary>Five interview questions</summary>

1. What is the difference between an eligible and an active assignment?
2. Why scope the role to a resource group instead of the subscription?
3. When would you require approval, and when is MFA plus justification enough?
4. How is PIM activation different from a CyberArk PSM session?
5. How do you find standing assignments that were created outside PIM?

</details>
