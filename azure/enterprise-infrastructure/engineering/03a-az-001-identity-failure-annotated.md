# 03a · AZ-001 Identity Failure, Annotated

**Status:** Simulated evidence review · **Category:** Engineering · **Project:** 03 · Enterprise Azure Cloud Infrastructure & Operations Platform · [Back to the index](../README.md)

> **Question this view answers:** Which link between the engineer and the resource group failed, and what proves it?

[![AZ-001 annotated identity view](03a-az-001-identity-failure-annotated.png)](03a-az-001-identity-failure-annotated.png)

Files: [editable source](03a-az-001-identity-failure-annotated.drawio) · [SVG](03a-az-001-identity-failure-annotated.svg) · [PNG](03a-az-001-identity-failure-annotated.png)

Related: [03 · Azure Identity Architecture](03-azure-identity-architecture.md) (the unannotated original) · [AZ-001 practice brief](../tickets.md#az-001) · [AZ-001 ticket](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/blob/main/tickets/AZ-001/README.md) · [AZ-001 incident report](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/blob/main/tickets/AZ-001/incident-report.md) · [evidence](https://github.com/christiangallon/enterprise-azure-cloud-infrastructure/tree/main/tickets/AZ-001/evidence)

> **Note:** This is a separate, annotated copy of view 03 for one ticket. View 03 is unchanged. View 03 uses older placeholder names, so the name key below maps them to the case study. All evidence is synthetic. This exercise reviewed evidence only: the seven identity tests pass against the approved access matrix, and the engineer's access was **not** restored.

## Name key

| In view 03 | In the AZ-001 evidence |
|---|---|
| User + group | eng.patel@czft.example |
| App1-Team | grp-czft-cloud-engineers |
| Subscription · Corp-App1 | dev subscription `00000000-0000-4000-8000-00000000c2d1` |
| Resource group · rg-app1-prod | rg-czft-acct-app-dev-eus2 |

View 03 shows the team's Contributor assignment at subscription scope. The implementation repository assigns Contributor on the resource group itself.

## How to read the colours

| Colour | Meaning | Where |
|---|---|---|
| Green | worked | user → Conditional Access, Entra sign-in, request reaching Azure Resource Manager |
| Amber | issued but incomplete | access token: valid, but its groups claim lacks grp-czft-cloud-engineers |
| Red | failed or denied | the dashed user → group link (point of failure); AuthorizationFailed at the resource group |
| Grey | not involved | PIM panel; panel 4 of view 03 is replaced by the evidence panel |

## Numbered flow

1. The engineer signs in to Entra ID. Sign-in and Conditional Access pass, and a token is issued at 13:58:41Z.
2. The token's groups claim holds only grp-czft-all-staff and grp-czft-vpn-users.
3. **Point of failure:** the engineer is not a member of grp-czft-cloud-engineers. Their join request, created 2026-11-02 22:10Z, is still AwaitingOwnerApproval.
4. Azure RBAC looks for an assignment covering the engineer at the resource group or above. The only one is the group's Contributor assignment, which does not apply to a non-member.
5. At 14:12:08Z, `az group show` returns AuthorizationFailed on `Microsoft.Resources/subscriptions/resourceGroups/read`.
6. A colleague in the group can deploy, which shows that the role and scope are correct.

## Evidence

| Evidence (implementation repository) | What it shows |
|---|---|
| `evidence/authorization-failure-2026-11-03.log` | The denied action, scope and time |
| `evidence/token-claims-2026-11-03.txt` | The groups claim without grp-czft-cloud-engineers |
| `evidence/group-membership-2026-11-03.json` | Members rivera and osei; the engineer's pending request |
| `evidence/role-assignments-export-2026-11-03.json` | Contributor for the group on the dev and prod resource groups |
| `docs/identity/access-matrix.json` | The approved design, which already lists the engineer as a member |

Replaying the exported membership and assignments through the lab model (`scripts/lablib/identity.py`) denies the engineer's read ("no role assignment covers this scope") and allows the colleague's. With the pending request approved, the read is allowed and role-assignment writes stay denied.

## Resolution path (not performed)

The group owner approves the pending request through the approval workflow, then the engineer signs in again to get a token that carries the group. No direct user assignment, and no Owner or User Access Administrator. The acceptance criteria in the ticket still need evidence from that change.

Side finding for an access review: eng.osei is in the tenant group but not in the approved matrix. This needs review, not a conclusion.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Cloud Engineer** | The colleague comparison clears the role and scope. The token claim and the pending request isolate the missing membership. Fix through the workflow, then re-authenticate. |
| **Cloud Architect** | Group-based RBAC worked as designed. The gap is drift between the approved matrix and the tenant, in both directions. A scheduled comparison of tenant membership with the matrix would catch it. |
| **Cloud Consultant** | One delayed dev hotfix, no customer impact. The control failed safely, refusing access instead of over-granting. The process gap is an approval left about 16 hours without escalation. |

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Simulated evidence review · Synthetic data only. A diagram is a design request, never evidence of a deployment.</sub>
