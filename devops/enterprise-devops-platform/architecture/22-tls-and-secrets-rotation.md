# 22 · TLS and Secrets Rotation

**Status:** Proposed design · **Category:** Architecture · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Are we checking the certificate and rotating the application secret as two separate problems?

[![TLS and Secrets Rotation](22-tls-and-secrets-rotation.png)](22-tls-and-secrets-rotation.png)

Files: [editable source](22-tls-and-secrets-rotation.drawio) · [SVG](22-tls-and-secrets-rotation.svg) · [PNG](22-tls-and-secrets-rotation.png) · [LinkedIn 1080 × 1350](../linkedin/22-tls-and-secrets-rotation-linkedin.png)

## Business impact

An expired certificate stops every client at once (DEV-014). A secret retired before the API picks up the new one stops database access (DEV-015). Both are avoidable outages.

## Components

| Component | Role in this view |
|---|---|
| Certificate | local fixture, fixed test clock |
| Checks | hostname, validity, chain |
| Expired or wrong host | clients refuse TLS |
| Secret v1 active | synthetic value |
| Add v2, overlap | both accepted |
| App refreshes | reads v2 |
| Retire v1 | v1 now fails |
| Logs stay clean | no secret values |
| Retired too early | app still on v1, errors |
| Re-enable v1 | extend overlap |

## Numbered flow

1. Certificate checks use local fixtures and a fixed test clock.
2. Each check verifies hostname, validity interval and chain.
3. An expired certificate or wrong hostname makes clients refuse the connection.
4. Secret rotation starts with v1 active (synthetic value).
5. v2 is added and both are accepted during an overlap window.
6. The API refreshes and starts using v2.
7. v1 is retired and verified to fail.
8. Logs are checked to contain no secret values.
9. If v1 is retired before the API refreshed, re-enable it and extend the overlap.

## Failure symptom and next observation

- **Failure symptom:** Clients report TLS errors, or the API cannot reach the database right after a rotation.
- **Next diagnostic observation:** For TLS: read the presented certificate's notAfter and subject names. For secrets: check which version the API last loaded.

## Proposed validation

Proposed: run the certificate checks with the fixed clock set past expiry, and a full v1 → v2 rotation with synthetic values, confirming the retired value fails. Not run.

## Rollback condition

If the API fails after v1 is retired, re-enable v1 within the overlap window and investigate why the refresh did not happen.

## Design trade-off

An overlap window means two valid secrets exist for a while, which widens exposure slightly but avoids outages. The design keeps the window short and explicit.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| DEV-014 | TLS certificate expires |
| DEV-015 | Application secrets require rotation |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: certificate notAfter and SANs; the secret version the API loaded; a failed call with the retired value. |
| **Consultant:** impact, cost or continuity | Planned rotation avoids emergency outages and satisfies key-rotation requirements. |
| **Architect:** alternative and deciding constraint | An alternative is a managed certificate service with automatic renewal and dynamic database credentials. Fewer manual steps, but a dependency on the platform. Where the service runs decides. |

<details>
<summary>Five interview questions</summary>

1. Why test certificates with a fixed clock?
2. What three things does a certificate check verify?
3. Why is an overlap window needed for secret rotation?
4. How do you confirm the retired secret no longer works?
5. How do you keep secrets out of logs during rotation?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
