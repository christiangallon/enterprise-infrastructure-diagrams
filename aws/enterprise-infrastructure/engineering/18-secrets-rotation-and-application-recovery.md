# 18 · Secrets Rotation and Application Recovery

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** How does the portal keep working when its database password changes?

[![Secrets Rotation and Application Recovery](18-secrets-rotation-and-application-recovery.png)](18-secrets-rotation-and-application-recovery.png)

Files: [editable source](18-secrets-rotation-and-application-recovery.drawio) · [SVG](18-secrets-rotation-and-application-recovery.svg) · [PNG](18-secrets-rotation-and-application-recovery.png) · [LinkedIn 1080 × 1350](../linkedin/18-secrets-rotation-and-application-recovery-linkedin.png)

## Business impact

If rotation breaks the portal's database login, customers lose access to balances until someone restarts the fleet. Teams then turn rotation off, which leaves a long-lived password in place.

## Components

| Component | Role in this view |
|---|---|
| Rotation starts | schedule or manual |
| AWSPENDING version | new password created |
| Database password set | portal_app role updated |
| AWSCURRENT moves | old value becomes AWSPREVIOUS |
| Portal refreshes | re-reads secret, reconnects |
| App keeps old password | cached at start-up |
| Auth failures | new connections fail |
| Alarm on auth errors | log metric filter |
| Refresh on failure | re-read secret, retry once |
| Connections recover | error rate back to baseline |

## Numbered flow

1. Rotation starts on a schedule or by hand.
2. Secrets Manager creates the AWSPENDING version with a new password.
3. The rotation step sets that password on the portal_app database role.
4. AWSCURRENT moves to the new version; the old value becomes AWSPREVIOUS.
5. The portal refreshes the secret and opens new connections with the new password.
6. If the portal cached the password at start-up, new connections fail authentication.
7. A log metric filter on authentication errors raises an alarm.
8. The app re-reads the secret on an authentication failure and retries once; connections recover.

## Failure symptom and next observation

- **Failure symptom:** Shortly after rotation, new database connections fail with authentication errors while existing ones keep working.
- **Next diagnostic observation:** Compare the secret's version stages and last rotation time with the first authentication error in the logs.

## Proposed validation

Proposed: in staging, rotate the secret during a synthetic load test and confirm no sustained authentication errors. The repository's TKT-017 ticket covers this scenario as an exercise.

## Rollback condition

If the new password does not work against the database, move AWSCURRENT back to AWSPREVIOUS and investigate before retrying.

## Design trade-off

Single-user rotation is simpler but has a short window where the old password stops working. Alternating-user rotation avoids that window but needs two database roles.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-007 | Application cannot authenticate to PostgreSQL (Database) |
| TKT-017 | Secret rotation breaks app connections (Secrets management) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: authentication failure count before and after the rotation timestamp, and the secret's version stages. |
| **Consultant:** impact, cost or continuity | Rotation that works without restarts lets the team keep it on, which is what auditors and the risk register expect. |
| **Architect:** alternative and deciding constraint | An alternative is IAM database authentication with short-lived tokens, which removes the password entirely. It needs driver support and has connection-rate limits. Driver support in the portal's stack decides. |

<details>
<summary>Five interview questions</summary>

1. What do AWSCURRENT, AWSPENDING and AWSPREVIOUS mean?
2. Why does caching a secret at start-up break rotation?
3. How would you detect a rotation problem within minutes?
4. What is the difference between single-user and alternating-user rotation?
5. When would IAM database authentication be a better choice?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
