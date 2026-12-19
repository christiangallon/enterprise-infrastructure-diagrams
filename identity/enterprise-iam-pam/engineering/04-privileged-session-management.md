# 04 · Privileged Session Management

**Status:** Proposed design · **Category:** Engineering · [Back to the overview](../README.md)

[![Privileged Session Management](04-privileged-session-management.png)](04-privileged-session-management.png)

Files: [editable source](04-privileged-session-management.drawio) · [PNG](04-privileged-session-management.png) · [LinkedIn 4:5 version](../linkedin/04-privileged-session-management-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Every PSM session has a matching approved request and a CPM rotation after it ends. A session without either raises an alert. |
| **Business consequence** | Without brokered, recorded sessions, a change to payment data during maintenance cannot be attributed to a person. |
| **Architectural decision** | Human privileged sessions go through CyberArk PSM. A secrets manager alone can issue credentials but cannot broker or record a session. |

## Business problem

Priya Raman needs two hours on the payments database to fix an index. The firm must allow that work, limit it to the window, keep the password hidden, and be able to show afterwards what was done.

## Walkthrough

1. Priya signs in to PVWA with SSO and MFA.
2. She requests pg_maint for 2 hours with the reason "index maintenance".
3. The payments database owner approves the reason and the window, or denies it.
4. PVWA enables the Connect action for the approved window only.
5. Priya launches the session; her client connects to PSM and no password is shown.
6. PSM fetches pg_maint from the Vault and injects it.
7. PSM logs in to payments-db as pg_maint. The database accepts this account only from PSM hosts.
8. PSM monitors and records; security can suspend or end the session.
9. The session ends at logoff or 2 hours. CPM rotates the password.
10. A reviewer watches the flagged parts of the recording and signs off.

## Design trade-off

Recording every session gives strong evidence, but recordings are large and contain sensitive data. The design keeps them in the Vault with restricted access, sends only metadata to the SIEM, and reviews flagged parts rather than every minute.

## Realistic failure

A network rule still allows direct connections to payments-db from the admin subnet. Priya, or an attacker with her laptop, could bypass PSM entirely. The design limits database logins to PSM source addresses and alerts on any pg_maint login from elsewhere.

## Proposed validation check

Proposed: in a non-production setup, attempt a direct connection as pg_maint from an admin workstation and confirm it is refused and alerted. Not run.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **PAM/CyberArk engineering:** Write the approval workflow settings for a dual-control Safe.
- **PAM/CyberArk engineering:** Define which session events trigger live review or automatic termination.

<details>
<summary>Five interview questions</summary>

1. What does PSM provide that a password vault alone does not?
2. How do you stop users from bypassing PSM and connecting directly?
3. What metadata from a session should go to the SIEM, and what should stay in the Vault?
4. Who should review recordings, and how do you avoid reviewing everything?
5. How does this control differ from Entra PIM activation in diagram 07?

</details>
