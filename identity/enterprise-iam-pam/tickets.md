# Enterprise Identity & Privileged Access Management · Practice ticket index

[Back to the overview](README.md)

**Czar Financial Technologies** · Christian Gallon · Fictional fintech case study

Follow Jordan Lee, a payments analyst, Priya Raman, a database administrator, and the reconciliation workload recon-svc through access requests, approvals, use and removal. The four track sizes follow the IAM project plan. The IAM IDs, scenario wording and diagram pairings are proposed for this gallery.

Keycloak, OpenBao, scripts and synthetic records support the local exercises. CyberArk PAM Self-Hosted, SailPoint, Entra ID, PIM, AWS IAM Identity Center and Azure RBAC appear in enterprise design reviews. A local exercise demonstrates a concept and provides no evidence of a vendor deployment.

**Start here**  [IAM-001](#iam-001) → [IAM-015](#iam-015) → [IAM-028](#iam-028)

| Track | Tickets |
| --- | ---: |
| IAM administration | 5 |
| IAM engineering | 7 |
| PAM and CyberArk engineering | 13 |
| Enterprise IAM architecture | 10 |
| **Total** | **35** |

## Ticket index

Select a ticket to read its brief. Diagram links open the diagram pages in this gallery; the [gallery guide](#gallery-guide) lists the tickets for each view. All scenarios use synthetic data. Acceptance checks describe the evidence needed to close an exercise.

| Ticket | Scenario | Track | Origin | Diagram | Status |
| --- | --- | --- | --- | --- | --- |
| [IAM-001](#iam-001) | New analyst cannot read payment records | IAM administration | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | Proposed |
| [IAM-002](#iam-002) | Transfer leaves old payment access active | IAM administration | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-003](#iam-003) | Departed employee retains an application session | IAM administration | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | Proposed |
| [IAM-004](#iam-004) | Contractor access survives the end date | IAM administration | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-005](#iam-005) | Payment initiator requests approval rights | IAM administration | Proposed ID | [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) | Proposed |
| [IAM-006](#iam-006) | Missing role claim after successful sign-in | IAM engineering | Proposed ID | [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) | Proposed |
| [IAM-007](#iam-007) | Second application repeatedly asks for sign-in | IAM engineering | Proposed ID | [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | Proposed |
| [IAM-008](#iam-008) | MFA enrollment interrupts the onboarding flow | IAM engineering | Proposed ID | [06 · MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | Proposed |
| [IAM-009](#iam-009) | Repeated HR events create duplicate grants | IAM engineering | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) | Proposed |
| [IAM-010](#iam-010) | Partial offboarding leaves a downstream account active | IAM engineering | Proposed ID | [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-011](#iam-011) | Hybrid synchronization creates a duplicate identity | IAM engineering | Proposed ID | [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) | Proposed |
| [IAM-012](#iam-012) | Access review misses inherited permissions | IAM engineering | Proposed ID | [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) | Proposed |
| [IAM-013](#iam-013) | Privileged account missing from the onboarding inventory | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) | Proposed |
| [IAM-014](#iam-014) | Approved administrator cannot request a Safe account | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md) | Proposed |
| [IAM-015](#iam-015) | Scheduled password rotation fails | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) | Proposed |
| [IAM-016](#iam-016) | Vault and target verification disagree | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) | Proposed |
| [IAM-017](#iam-017) | Service stops after a managed credential changes | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) | Proposed |
| [IAM-018](#iam-018) | Approved brokered session fails before target login | PAM and CyberArk engineering | Proposed ID | [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) | Proposed |
| [IAM-019](#iam-019) | Privileged session lacks a recording reference | PAM and CyberArk engineering | Proposed ID | [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-020](#iam-020) | Expired approval still permits new sessions | PAM and CyberArk engineering | Proposed ID | [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md) | Proposed |
| [IAM-021](#iam-021) | Emergency access lacks post-use review | PAM and CyberArk engineering | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-022](#iam-022) | Privileged access request goes to the wrong approver | PAM and CyberArk engineering | Proposed ID | [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-023](#iam-023) | Reconciliation workload holds an expired database lease | PAM and CyberArk engineering | Proposed ID | [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) | Proposed |
| [IAM-024](#iam-024) | Machine identity can access an unrelated secret path | PAM and CyberArk engineering | Proposed ID | [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-025](#iam-025) | Privileged session cannot be traced to an individual | PAM and CyberArk engineering | Proposed ID | [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-026](#iam-026) | Choose an authoritative identity source | Enterprise IAM architecture | Proposed ID | [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) | Proposed |
| [IAM-027](#iam-027) | Design federated AWS and Azure access | Enterprise IAM architecture | Proposed ID | [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) | Proposed |
| [IAM-028](#iam-028) | Replace standing administrator roles with time-limited access | Enterprise IAM architecture | Proposed ID | [07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md) | Proposed |
| [IAM-029](#iam-029) | Protect emergency access during an identity outage | Enterprise IAM architecture | Proposed ID | [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md) | Proposed |
| [IAM-030](#iam-030) | Plan device and risk-based access decisions | Enterprise IAM architecture | Proposed ID | [06 · MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | Proposed |
| [IAM-031](#iam-031) | Set ownership for privileged account recovery | Enterprise IAM architecture | Proposed ID | [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) | Proposed |
| [IAM-032](#iam-032) | Migrate long-lived application credentials | Enterprise IAM architecture | Proposed ID | [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) | Proposed |
| [IAM-033](#iam-033) | Design a quarterly access certification | Enterprise IAM architecture | Proposed ID | [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) | Proposed |
| [IAM-034](#iam-034) | Limit an AI agent’s payment permissions | Enterprise IAM architecture | Proposed ID | [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |
| [IAM-035](#iam-035) | Unify identity evidence for an audit | Enterprise IAM architecture | Proposed ID | [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | Proposed |

## Ticket briefs

For each exercise, save a redacted comparison or decision record. Explain the business impact, the evidence that distinguishes likely causes and the trade-off behind your recommendation. Mark a ticket complete only when the acceptance check has supporting evidence.

### IAM-001

**New analyst cannot read payment records**<br>
Local lab · Proposed

**Scenario**<br>
Jordan Lee joins Payments Ops and signs in successfully, but the application denies their first read.

**Investigate**<br>
Compare the synthetic hire event, approved group, application role and effective permissions.

**Acceptance check**<br>
Jordan Lee can view a sample payment and cannot submit or approve one.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)<br>
[Back to ticket index](#ticket-index)

### IAM-002

**Transfer leaves old payment access active**<br>
Local lab · Proposed

**Scenario**<br>
Jordan Lee moves to Treasury and retains the Payments group alongside their new access.

**Investigate**<br>
Compare the before-and-after role matrix with the transfer date and any approved exceptions.

**Acceptance check**<br>
Only the new baseline remains. An attempted use of the old entitlement fails in the access model.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-003

**Departed employee retains an application session**<br>
Local lab · Proposed

**Scenario**<br>
Jordan Lee leaves the company. Their directory account is disabled, but a sample application session still works.

**Investigate**<br>
Map account disablement, identity provider sessions, application sessions and token lifetime separately.

**Acceptance check**<br>
Record the final access cutoff for each path. Verify new sign-in is denied and residual access is removed within the proposed window.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)<br>
[Back to ticket index](#ticket-index)

### IAM-004

**Contractor access survives the end date**<br>
Local lab · Proposed

**Scenario**<br>
A contractor appears on the active roster the morning after an engagement ends.

**Investigate**<br>
Compare the approved end time, time zone, extension record and group membership.

**Acceptance check**<br>
Test just before and at expiry. Only a separately approved extension preserves access beyond the original cutoff.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-005

**Payment initiator requests approval rights**<br>
Local lab · Proposed

**Scenario**<br>
A manager approves an additional role that would let one person initiate and approve a payment.

**Investigate**<br>
Compare direct and inherited permissions with the separation-of-duties matrix.

**Acceptance check**<br>
Flag the conflicting request before provisioning. A separate authorized reviewer can still approve the transaction.

[10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-006

**Missing role claim after successful sign-in**<br>
Local lab · Proposed

**Scenario**<br>
The payments app accepts Jordan Lee’s sign-in, but the API cannot find their approved reader role.

**Investigate**<br>
Compare the local Keycloak client scope, role mapping and sanitized access-token claims with the API’s expected field.

**Acceptance check**<br>
The reader fixture passes for a read. A missing claim and a write request remain denied.

[05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md)<br>
[Back to ticket index](#ticket-index)

### IAM-007

**Second application repeatedly asks for sign-in**<br>
Local lab · Proposed

**Scenario**<br>
Two local applications share an identity provider, yet switching between them starts another login prompt.

**Investigate**<br>
Trace browser redirects, realm selection, client settings and identity provider session lifetime.

**Acceptance check**<br>
Both applications establish separate sessions from one valid sign-in. An expired identity session prompts again.

[05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)<br>
[Back to ticket index](#ticket-index)

### IAM-008

**MFA enrollment interrupts the onboarding flow**<br>
Local lab · Proposed

**Scenario**<br>
A first-time user lands in an enrollment loop and never reaches the sample application.

**Investigate**<br>
Compare the local realm’s required actions with the authentication steps for a new and an enrolled user.

**Acceptance check**<br>
The new user completes enrollment once. The enrolled user is challenged as designed and an incomplete challenge grants no access.

[06 · MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)<br>
[Back to ticket index](#ticket-index)

### IAM-009

**Repeated HR events create duplicate grants**<br>
Local lab · Proposed

**Scenario**<br>
A delayed acknowledgement causes a hire event to arrive twice in the local provisioning script.

**Investigate**<br>
Compare event IDs, employee IDs, existing memberships and audit entries before the retry.

**Acceptance check**<br>
Replay the same event twice and show one account, one intended membership and a traceable duplicate decision.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md)<br>
[Back to ticket index](#ticket-index)

### IAM-010

**Partial offboarding leaves a downstream account active**<br>
Local lab · Proposed

**Scenario**<br>
The directory update succeeds while the application connector times out on removal.

**Investigate**<br>
Compare each target’s acknowledgement against the removal checklist and identify the owner of failed steps.

**Acceptance check**<br>
The record stays open until every target confirms removal. Retrying the failed step leaves completed removals intact.

[02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-011

**Hybrid synchronization creates a duplicate identity**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A renamed employee appears twice in a synthetic directory export following a synchronization delay.

**Investigate**<br>
Compare stable source identifiers, old and new names, and synchronization timestamps before proposing a match.

**Acceptance check**<br>
One source maps to one intended identity. An ambiguous match is held for review without merging unrelated people.

[08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md)<br>
[Back to ticket index](#ticket-index)

### IAM-012

**Access review misses inherited permissions**<br>
Local lab · Proposed

**Scenario**<br>
A scripted review lists direct application grants but misses rights inherited through nested groups.

**Investigate**<br>
Trace group memberships through a synthetic graph and compare effective access with the direct assignment list.

**Acceptance check**<br>
The export identifies the inheritance path, avoids double counting and flags a revoked grant still reachable through another group.

[10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-013

**Privileged account missing from the onboarding inventory**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A production database administrator account appears in the target inventory but has no corresponding management record.

**Investigate**<br>
Compare the account identifier, target, Safe ownership and assigned policy in synthetic exports.

**Acceptance check**<br>
Every in-scope account has one approved management record or an owned exception. A similarly named test account stays separate.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-014

**Approved administrator cannot request a Safe account**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
Priya Raman, the database administrator, can sign into the portal but cannot request their approved maintenance account.

**Investigate**<br>
Compare the request scope, Safe membership, permitted operations and access window.

**Acceptance check**<br>
Priya Raman can request the designated account during the window without receiving unrelated account or password disclosure rights.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-015

**Scheduled password rotation fails**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A simulated Central Policy Manager job reports a failed scheduled password change before a maintenance window.

**Investigate**<br>
Compare the failed stage, target policy, platform assignment and last successful verification using sanitized records.

**Acceptance check**<br>
The rehearsal records change and subsequent verification as separate outcomes. A failed change creates a named escalation.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-016

**Vault and target verification disagree**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
The management record shows a recent change but the next target verification fails.

**Investigate**<br>
Correlate the authorized change, verification and possible out-of-band update. Identify who may authorize reconciliation.

**Acceptance check**<br>
A decision record distinguishes a transient target outage from confirmed divergence and requires successful re-verification before closure.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-017

**Service stops after a managed credential changes**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A reconciliation service fails after a successful password change while a second consumer still works.

**Investigate**<br>
Map dependent jobs, cached versions and reload behavior for each consumer.

**Acceptance check**<br>
Both consumers complete a sample reconciliation with the current version. No plaintext appears in the evidence.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-018

**Approved brokered session fails before target login**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
Priya Raman receives approval, but the session broker cannot establish the database connection.

**Investigate**<br>
Separate approval, connection component selection, target reachability and target authentication in the session timeline.

**Acceptance check**<br>
A simulated request reaches the correct target. A denied request never starts a session and each failure stage is identifiable.

[04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-019

**Privileged session lacks a recording reference**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A completed session has an approval ID but no matching recording entry in the review export.

**Investigate**<br>
Match session ID, start time, recording metadata and archive receipt without opening session contents.

**Acceptance check**<br>
The review identifies either an attributable recording or an unresolved evidence gap with an accountable owner.

[04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-020

**Expired approval still permits new sessions**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A second connection appears after Priya Raman’s approved maintenance window ends.

**Investigate**<br>
Compare approval expiry, connection start and the rule for sessions already in progress.

**Acceptance check**<br>
A new request after expiry is denied. Separately document whether an existing session ends or requires supervised termination.

[04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md)<br>
[Back to ticket index](#ticket-index)

### IAM-021

**Emergency access lacks post-use review**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
An emergency database intervention ends without evidence of independent review.

**Investigate**<br>
Reconstruct authorization, monitored use, termination, credential reset and review ownership.

**Acceptance check**<br>
The audit checklist stays open until the reset and independent review are recorded. Missing approval triggers escalation.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-022

**Privileged access request goes to the wrong approver**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A database maintenance request routes to a former manager after a team restructure.

**Investigate**<br>
Compare the resource owner, delegation dates and requester identity against the approval route.

**Acceptance check**<br>
Only an authorized independent approver can release the request. Self-approval and expired delegation fail.

[04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-023

**Reconciliation workload holds an expired database lease**<br>
Local lab · Proposed

**Scenario**<br>
The local reconciliation worker keeps a pooled connection but fails when opening a new one after lease expiry.

**Investigate**<br>
Trace synthetic OpenBao lease times, refresh behavior, the pool lifecycle and the separate application database.

**Acceptance check**<br>
A fresh connection uses the current lease. The expired fixture cannot open a new connection. Record how existing sessions are handled.

[09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-024

**Machine identity can access an unrelated secret path**<br>
Local lab · Proposed

**Scenario**<br>
A policy review suggests the reconciliation workload can also request a reporting credential.

**Investigate**<br>
Map workload identity to approved paths and operations in a local OpenBao policy fixture.

**Acceptance check**<br>
The intended database request is allowed and the reporting request is denied. Capture decision metadata only.

[09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-025

**Privileged session cannot be traced to an individual**<br>
Enterprise tabletop · Proposed

**Scenario**<br>
A shared target account appears in the database audit trail with no human name attached.

**Investigate**<br>
Correlate request, approval, brokered session, target event and termination using stable IDs and normalized times.

**Acceptance check**<br>
Attribute the sample event to one requester and one approval. Flag an event with no matching session as unresolved.

[04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-026

**Choose an authoritative identity source**<br>
Architecture review · Proposed

**Scenario**<br>
HR, the on-premises directory and the cloud directory disagree on Jordan Lee’s department.

**Investigate**<br>
Compare ownership of employee identifiers, department, authentication settings and emergency overrides.

**Acceptance check**<br>
Publish a field ownership matrix and show how one conflicting update is resolved without a synchronization loop.

[01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-027

**Design federated AWS and Azure access**<br>
Architecture review · Proposed

**Scenario**<br>
A cloud engineer needs read access in one AWS account and one Azure resource group.

**Investigate**<br>
Map an approved workforce group to an AWS IAM Identity Center permission set and a separately scoped Azure role.

**Acceptance check**<br>
Show allowed reads in both scopes and denied actions outside each. Name the owner of access removal in each cloud.

[01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-028

**Replace standing administrator roles with time-limited access**<br>
Architecture review · Proposed

**Scenario**<br>
Database maintenance requires a temporary Azure role and a separate privileged session to the target.

**Investigate**<br>
Compare Entra PIM role activation with CyberArk session approval, duration and audit events.

**Acceptance check**<br>
Draw both decisions and verify their independent expiry paths. Neither approval automatically grants the other.

[07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-029

**Protect emergency access during an identity outage**<br>
Architecture review · Proposed

**Scenario**<br>
The primary sign-in path is unavailable during a service incident.

**Investigate**<br>
Compare recovery designs for dependency isolation, independent authorization, monitoring and post-use review.

**Acceptance check**<br>
A tabletop timeline identifies who can authorize recovery, how use is detected and how normal controls are restored.

[01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [07 · Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md)<br>
[Back to ticket index](#ticket-index)

### IAM-030

**Plan device and risk-based access decisions**<br>
Architecture review · Proposed

**Scenario**<br>
The same analyst opens the payments app from a managed workstation and an unfamiliar device.

**Investigate**<br>
Build an enterprise policy matrix using device state, application sensitivity and sign-in risk. Include a staged rollout.

**Acceptance check**<br>
Show an allowed case, a challenge and a block. Document the review path for false positives and the limit of local MFA testing.

[06 · MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md) · [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)<br>
[Back to ticket index](#ticket-index)

### IAM-031

**Set ownership for privileged account recovery**<br>
Architecture review · Proposed

**Scenario**<br>
A failed rotation during month-end processing leaves operations and security unsure who can approve recovery.

**Investigate**<br>
Compare recovery ownership for human administrators, shared platform accounts and nonhuman consumers.

**Acceptance check**<br>
Publish a responsibility matrix covering approval, recovery, verification and escalation for each account class.

[03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) · [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md)<br>
[Back to ticket index](#ticket-index)

### IAM-032

**Migrate long-lived application credentials**<br>
Architecture review · Proposed

**Scenario**<br>
The reconciliation service relies on a manually maintained secret across several environments.

**Investigate**<br>
Compare workload identity and leased credentials with the current approach. Model outages of the credential issuer.

**Acceptance check**<br>
Document staged migration, renewal, revocation and a recovery plan. Keep the application database separate from Keycloak storage.

[09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md)<br>
[Back to ticket index](#ticket-index)

### IAM-033

**Design a quarterly access certification**<br>
Architecture review · Proposed

**Scenario**<br>
Reviewers certify hundreds of grants but cannot show whether rejected access was actually removed.

**Investigate**<br>
Define review scope, manager and resource-owner decisions, overdue escalation and downstream evidence.

**Acceptance check**<br>
Trace a rejected grant through verified removal and assign an owner to a missed deadline. Count unresolved grants separately.

[10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) · [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md)<br>
[Back to ticket index](#ticket-index)

### IAM-034

**Limit an AI agent’s payment permissions**<br>
Architecture review · Proposed

**Scenario**<br>
A proposed assistant needs to summarize reconciliation exceptions without gaining payment approval rights.

**Investigate**<br>
Define a separate workload identity, permitted data sources, restricted actions and a human review boundary.

**Acceptance check**<br>
A read-only example succeeds. A payment approval request is denied and a sensitive exception routes to a named human reviewer.

[09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

### IAM-035

**Unify identity evidence for an audit**<br>
Architecture review · Proposed

**Scenario**<br>
An auditor needs to reconstruct who approved access, what happened and when access ended across multiple systems.

**Investigate**<br>
Compare correlation IDs, timestamps, data minimization and retention ownership across the identity, PAM and application logs.

**Acceptance check**<br>
Deliver a redacted sample timeline from request through revocation. A missing event produces an explicit exception instead of a presumed success.

[01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) · [04 · Privileged Session Management](engineering/04-privileged-session-management.md) · [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)<br>
[Back to ticket index](#ticket-index)

## Gallery guide

Each entry opens the diagram page in this gallery. Use the ticket links to compare exercises that share the same design.

### Diagram 01

**[Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md)**<br>
[IAM-005](#iam-005) · [IAM-026](#iam-026) · [IAM-027](#iam-027) · [IAM-029](#iam-029) · [IAM-032](#iam-032) · [IAM-035](#iam-035)

### Diagram 02

**[Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md)**<br>
[IAM-001](#iam-001) · [IAM-002](#iam-002) · [IAM-003](#iam-003) · [IAM-004](#iam-004) · [IAM-006](#iam-006) · [IAM-009](#iam-009) · [IAM-010](#iam-010) · [IAM-011](#iam-011) · [IAM-033](#iam-033)

### Diagram 03

**[CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md)**<br>
[IAM-013](#iam-013) · [IAM-014](#iam-014) · [IAM-015](#iam-015) · [IAM-016](#iam-016) · [IAM-017](#iam-017) · [IAM-018](#iam-018) · [IAM-021](#iam-021) · [IAM-031](#iam-031)

### Diagram 04

**[Privileged Session Management](engineering/04-privileged-session-management.md)**<br>
[IAM-014](#iam-014) · [IAM-018](#iam-018) · [IAM-019](#iam-019) · [IAM-020](#iam-020) · [IAM-022](#iam-022) · [IAM-025](#iam-025) · [IAM-028](#iam-028) · [IAM-035](#iam-035)

### Diagram 05

**[Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md)**<br>
[IAM-001](#iam-001) · [IAM-003](#iam-003) · [IAM-006](#iam-006) · [IAM-007](#iam-007) · [IAM-008](#iam-008) · [IAM-030](#iam-030)

### Diagram 06

**[MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md)**<br>
[IAM-008](#iam-008) · [IAM-030](#iam-030)

### Diagram 07

**[Just-in-Time Privileged Access with Entra PIM](engineering/07-just-in-time-privileged-access.md)**<br>
[IAM-020](#iam-020) · [IAM-028](#iam-028) · [IAM-029](#iam-029)

### Diagram 08

**[Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md)**<br>
[IAM-011](#iam-011) · [IAM-012](#iam-012) · [IAM-026](#iam-026) · [IAM-027](#iam-027)

### Diagram 09

**[Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md)**<br>
[IAM-015](#iam-015) · [IAM-017](#iam-017) · [IAM-023](#iam-023) · [IAM-024](#iam-024) · [IAM-031](#iam-031) · [IAM-032](#iam-032) · [IAM-034](#iam-034)

### Diagram 10

**[Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md)**<br>
[IAM-002](#iam-002) · [IAM-004](#iam-004) · [IAM-005](#iam-005) · [IAM-010](#iam-010) · [IAM-012](#iam-012) · [IAM-019](#iam-019) · [IAM-021](#iam-021) · [IAM-022](#iam-022) · [IAM-024](#iam-024) · [IAM-025](#iam-025) · [IAM-033](#iam-033) · [IAM-034](#iam-034) · [IAM-035](#iam-035)

[Back to ticket index](#ticket-index)
