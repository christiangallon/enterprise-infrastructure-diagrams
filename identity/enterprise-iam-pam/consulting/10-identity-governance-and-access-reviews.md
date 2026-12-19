# 10 · Identity Governance and Access Reviews

**Status:** Proposed design · **Category:** Consulting · [Back to the overview](../README.md)

[![Identity Governance and Access Reviews](10-identity-governance-and-access-reviews.png)](10-identity-governance-and-access-reviews.png)

Files: [editable source](10-identity-governance-and-access-reviews.drawio) · [PNG](10-identity-governance-and-access-reviews.png) · [LinkedIn 4:5 version](../linkedin/10-identity-governance-and-access-reviews-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Revocation is only marked complete after the target system is re-read and shows the entitlement is gone. |
| **Business consequence** | If one person can both initiate and approve a payment, a single compromised or dishonest account can move money. |
| **Architectural decision** | Separation of duties is checked at request time in SailPoint and again at payment time in the payments app. |

## Business problem

Auditors ask the firm to prove that access is reviewed, that conflicting roles are prevented, and that revoked access is really gone. Today reviews are spreadsheets and nobody checks that revocations happened.

## Walkthrough

1. Jordan Lee requests PAY-APPROVER while already holding PAY-INITIATOR.
2. Jordan's manager confirms the business need and an end date.
3. The payments app owner confirms the role fits.
4. SailPoint's SoD rule PAY-01 finds the conflict. The request is denied, or Risk grants a 30-day exception with extra review.
5. Clean requests are provisioned to AD and synced to Entra (08).
6. Each quarter, managers keep or revoke every entitlement. Alex Kim's sponsor certifies before the contract end date.
7. SailPoint removes revoked entitlements and reads the target to confirm.
8. Decisions, reviewers, times and proof of removal go to the auditor as evidence.

## Design trade-off

Frequent, fine-grained reviews catch more stale access but cause review fatigue. The design certifies privileged and payment roles quarterly and other access twice a year, and flags reviewers who approve everything in under a minute.

## Realistic failure

A manager revokes an entitlement but the connector fails, so the campaign shows "revoked" while the account still has it. Re-reading the target before closing catches this.

## Proposed validation check

Lab: run the scripted review against synthetic Keycloak users, revoke one group, and check that the evidence JSON shows before and after states that match a fresh read. Planned, not yet run. The SailPoint workflow is a proposed design only.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **Enterprise IAM architecture:** Write the SoD rule set for payments (initiate, approve, release) and the exception process.
- **Enterprise IAM architecture:** Define the evidence package an auditor receives for one certification campaign.

<details>
<summary>Five interview questions</summary>

1. Why check separation of duties both at request time and at transaction time?
2. How do you reduce rubber-stamping in access reviews?
3. What makes a revocation provable to an auditor?
4. Who should own SoD exceptions, and how should they expire?
5. What can the lab script show, and what does it leave to SailPoint?

</details>
