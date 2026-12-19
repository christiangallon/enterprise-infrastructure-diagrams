# 03 · CyberArk PAM Architecture

**Status:** Proposed design · **Category:** Engineering · [Back to the overview](../README.md)

[![CyberArk PAM Architecture](03-cyberark-pam-architecture.png)](03-cyberark-pam-architecture.png)

Files: [editable source](03-cyberark-pam-architecture.drawio) · [PNG](03-cyberark-pam-architecture.png) · [LinkedIn 4:5 version](../linkedin/03-cyberark-pam-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | CPM's daily verification confirms that the vaulted password for pg_maint still works, and alerts when it does not. |
| **Business consequence** | A shared admin password that never changes means one leak gives lasting, unattributable access to payment data. |
| **Architectural decision** | Privileged accounts live in a Safe that grants use, not show or retrieve. PSM brokers the session and CPM rotates after each use. |

## Business problem

Database and server admins at the firm share passwords for accounts like the Postgres maintenance user. Nobody can say who used it last, and changing it breaks scripts that copied it.

## Walkthrough

1. Priya Raman signs in to PVWA with Entra SSO and MFA.
2. The Safe PAYMENTS-DB-PROD holds pg_maint@payments-db and root@lnx-pay-01. Priya's Safe membership lets her use the accounts through PSM, not view them.
3. PSM opens the session to payments-db, injecting the credential and recording the session.
4. CPM changes the password after each use and verifies it daily. Reconciliation resets it if it drifts.
5. Break-glass accounts are sealed, need two people to open, and alert on every use.
6. The Vault audit log and PSM events go to the SIEM.

## Design trade-off

Rotating after every use removes standing knowledge of the password but breaks anything that stored it, such as old cron jobs. The design moves those jobs to their own vaulted accounts or to workload credentials (09) before turning rotation on.

## Realistic failure

A DBA changes the pg_maint password by hand during an outage. CPM's verification fails, and the next PSM session cannot log in. Reconciliation, using a separate reconcile account, sets it back and the incident is logged.

## Proposed validation check

Proposed check for a non-production CyberArk environment: confirm that Priya's Safe role cannot show or retrieve the password, and that a CPM verify run reports success. It cannot be run in the local lab.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **PAM/CyberArk engineering:** Design the Safe layout and member roles for the payments database accounts.
- **PAM/CyberArk engineering:** Write the CPM rotation and reconciliation runbook, including what happens when verification fails.

<details>
<summary>Five interview questions</summary>

1. What is the difference between the Use, Retrieve and List permissions on a Safe?
2. Why rotate the password after each use and not only on a schedule?
3. What does CPM reconciliation need, and when does it run?
4. How would you design break-glass access so that it still works when CyberArk is down?
5. Which CyberArk events would you send to the SIEM, and which would you keep out?

</details>
