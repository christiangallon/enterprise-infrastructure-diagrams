# 16 · KMS and Encrypted Data Access

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Why can a caller read the secret but not decrypt it?

[![KMS and Encrypted Data Access](16-kms-and-encrypted-data-access.png)](16-kms-and-encrypted-data-access.png)

Files: [editable source](16-kms-and-encrypted-data-access.drawio) · [SVG](16-kms-and-encrypted-data-access.svg) · [PNG](16-kms-and-encrypted-data-access.png) · [LinkedIn 1080 × 1350](../linkedin/16-kms-and-encrypted-data-access-linkedin.png)

## Business impact

Customer documents and database credentials are encrypted with customer-managed keys. A key permission mistake can lock the portal out of its own data, and a loose key policy can let other principals read it.

## Components

| Component | Role in this view |
|---|---|
| Portal role | calls GetSecretValue |
| Secrets Manager | secret encrypted with the CMK |
| KMS key alias/czar-portal-dev | fictional key reference |
| Identity policy | kms:Decrypt on this key ARN |
| Key policy | allows the account's IAM delegation |
| Plaintext returned | to Secrets Manager, then the app |
| Decrypt denied | identity policy names another key |
| CloudTrail kms:Decrypt | errorCode and key ARN |
| Compare both policies | which side said no? |

## Numbered flow

1. The portal role calls GetSecretValue on the app secret.
2. Secrets Manager asks KMS to decrypt the secret with the customer-managed key on the caller's behalf.
3. KMS checks the caller's identity policy: kms:Decrypt must be allowed on this key's ARN.
4. KMS checks the key policy: it must allow the account to delegate access through IAM, or name the role.
5. If both allow, the plaintext goes back through Secrets Manager to the app.
6. If the identity policy names another key, or the key policy lacks the delegation statement, the call fails with AccessDenied.
7. CloudTrail records the kms:Decrypt call with its error code and key ARN; compare both policies to find which said no.

## Failure symptom and next observation

- **Failure symptom:** GetSecretValue fails with an AccessDenied or KMS error even though secretsmanager:GetSecretValue is allowed.
- **Next diagnostic observation:** Find the kms:Decrypt event in CloudTrail for the same request. Its presence shows Secrets Manager reached KMS; its error code and key ARN show whether the key or the identity policy blocked it.

## Proposed validation

Proposed: in a sandbox account, check both policies with the policy simulator for the portal role and one unrelated role, expecting allow and deny. Key names here are fictional.

## Rollback condition

If a key policy edit removes the account delegation statement, restore the previous key policy version at once; a broken key policy can lock out administrators too.

## Design trade-off

Customer-managed keys give control and audit over who decrypts, but add a second policy that must stay correct. AWS-managed keys are simpler but cannot be scoped the same way.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-004 | KMS decrypt denied for RDS secret (KMS) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the kms:Decrypt CloudTrail event and its error code for the failing request. |
| **Consultant:** impact, cost or continuity | Key mistakes can cause outages that look like application bugs; clear ownership of key policies shortens those incidents. |
| **Architect:** alternative and deciding constraint | An alternative is one key per data class (secrets, documents, logs) instead of one per environment. It limits blast radius but multiplies policies. The regulatory need to separate data classes decides. |

<details>
<summary>Five interview questions</summary>

1. Why does decryption need both the identity policy and the key policy?
2. What does kms:ViaService restrict?
3. How do you find which policy denied a decrypt call?
4. Why is editing a key policy risky?
5. When would you split one key into several?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
