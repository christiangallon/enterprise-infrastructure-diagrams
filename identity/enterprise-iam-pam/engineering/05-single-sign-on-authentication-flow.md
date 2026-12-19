# 05 · Single Sign-On Authentication Flow

**Status:** Proposed design · local lab · **Category:** Engineering · [Back to the overview](../README.md)

[![Single Sign-On Authentication Flow](05-single-sign-on-authentication-flow.png)](05-single-sign-on-authentication-flow.png)

Files: [editable source](05-single-sign-on-authentication-flow.drawio) · [PNG](05-single-sign-on-authentication-flow.png) · [LinkedIn 4:5 version](../linkedin/05-single-sign-on-authentication-flow-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A test tries to approve a payment as Jordan Lee and expects 403. Another sends a token issued for a different audience and expects 401. |
| **Business consequence** | If the API trusts any valid token, a signed-in analyst could approve their own payments. |
| **Architectural decision** | Use OIDC authorization code with PKCE for every client, keep tokens on the server side, and make the API check audience and role on each call. |

## Business problem

Jordan Lee uses several internal apps. Separate passwords per app lead to reuse and weak resets. Single sign-on fixes that, but only if each app and API still checks what the user may do.

## Walkthrough

1. Jordan opens the payments app with no session. The app creates a PKCE verifier, keeps it, and redirects to Keycloak with only the challenge, state and nonce.
2. Jordan signs in to Keycloak with a password and a one-time code. Keycloak starts its own SSO session.
3. Keycloak redirects back with a one-time code. The app checks state.
4. The app sends the code and verifier to Keycloak's token endpoint on the back channel and receives ID, access and refresh tokens.
5. The app validates the ID token and sets an HttpOnly session cookie. Tokens never reach the browser.
6. The app calls the payments API with the access token. The API checks signature, issuer, audience, expiry and role.
7. Jordan opens the reports app. It runs its own PKCE flow, but Keycloak's session means no new password prompt.
8. Jordan tries to approve a payment. The token is valid, but the payments-analyst role lacks payments:approve, so the API returns 403 and logs the decision.

## Design trade-off

Short access tokens (5 minutes) limit damage from a stolen token, but they mean more refresh traffic and a dependency on Keycloak being available. The lab keeps 5 minutes; a production design would tune this with the app owners.

## Realistic failure

A developer configures the API to accept any token signed by the realm, without checking audience. A token issued to the reports app then works against the payments API. The audience test in the validation check catches this.

## Proposed validation check

Proposed pytest suite against the lab: PKCE is required (a request without code_challenge fails), a wrong-audience token gets 401, and the analyst approval gets 403. Not yet run; the lab is a plan.

## Related proposed exercises

These are proposed practice exercises. No tickets exist yet.

- **IAM administration:** Create the payments-app and reports-app clients in Keycloak and assign realm roles to synthetic users.
- **IAM engineering:** Manage the realm, clients and roles with the Terraform Keycloak provider and write the token tests.

<details>
<summary>Five interview questions</summary>

1. What attack does PKCE prevent, and why do confidential clients still use it?
2. Why should tokens stay on the server instead of in browser storage?
3. What must a resource server check on every access token?
4. How does the second app avoid a new password prompt, and what is the risk of that?
5. Why is a 403 for an authenticated user the right result in step 8?

</details>
