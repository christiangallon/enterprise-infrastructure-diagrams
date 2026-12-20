# Enterprise Identity & Privileged Access Management: diagram set

**Author:** Christian Gallon · **Organization:** Czar Financial Technologies (fictional) · **Status:** Proposed enterprise architecture, plus a separate local lab plan · Synthetic data only

[![Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.png)](architecture/01-enterprise-iam-architecture.md)

Every access decision in this set has to answer four questions: who requested it, who approved it, what the identity did, and when and how access was removed. The same fictional people appear in every diagram:

| Name | Role in the story |
|---|---|
| Jordan Lee | Payments Analyst. Joins Payments Ops, moves to Treasury, then leaves |
| Priya Raman | Database Administrator who needs temporary maintenance access |
| recon-svc | Payment reconciliation workload |
| Alex Kim | Contractor with a fixed end date |
| Morgan Diaz | Payments Approver |

## Diagrams

Each diagram links to its page: the business problem, a numbered walkthrough, one trade-off, one realistic failure, a proposed validation check and five interview questions.

| Diagram | What it demonstrates |
|---|---|
| [01 · Enterprise IAM Architecture](architecture/01-enterprise-iam-architecture.md) | How HR, SailPoint, AD, Entra ID, CyberArk and the SIEM split authentication, permissions, credentials and sessions into separate jobs. |
| [02 · Joiner-Mover-Leaver Automation](engineering/02-joiner-mover-leaver-automation.md) | How each HR event for Jordan Lee and Alex Kim grants and removes access in the same run, with verification of every removal. |
| [03 · CyberArk PAM Architecture](engineering/03-cyberark-pam-architecture.md) | How PVWA, the Vault, CPM and PSM keep the production database password hidden, rotated and recoverable, including break-glass access. |
| [04 · Privileged Session Management](engineering/04-privileged-session-management.md) | How Priya Raman gets two approved, recorded hours on payments-db through PSM without ever seeing the password. |
| [05 · Single Sign-On Authentication Flow](engineering/05-single-sign-on-authentication-flow.md) | How OIDC authorization code with PKCE works in the Keycloak lab, and why a signed-in analyst is still refused a write. |
| [06 · MFA and Conditional Access](engineering/06-mfa-and-conditional-access.md) | How Entra Conditional Access turns sign-in signals into allow, require MFA or block, compared with the narrower Keycloak lab check. |
| [07 · Just-in-Time Privileged Access](engineering/07-just-in-time-privileged-access.md) | How Entra PIM gives Priya Raman a scoped, expiring Azure role, and why that is a different control from a CyberArk session. |
| [08 · Hybrid Identity Architecture](architecture/08-hybrid-identity-architecture.md) | How one-way AD-to-Entra sync, cloud sign-in and group-based AWS and Azure permissions fit together, and how a daily check catches sync drift. |
| [09 · Machine Identity and Secrets Management](engineering/09-machine-identity-and-secrets-management.md) | How recon-svc gets a 15-minute, read-only database login from OpenBao, and how a proposed AI agent is held behind an approval gate. |
| [10 · Identity Governance and Access Reviews](consulting/10-identity-governance-and-access-reviews.md) | How requests, reviews, the initiate-versus-approve SoD rule, certification and proven revocation produce audit evidence, in SailPoint and in a lab script. |

## Two views, kept apart

| | Local lab (planned) | Proposed enterprise design |
|---|---|---|
| Tools | VS Code, Docker Compose, Keycloak, PostgreSQL, OpenBao, Terraform Keycloak provider, Python and PowerShell, REST APIs, synthetic HR events | HR system, SailPoint, Active Directory, Entra ID, Conditional Access, Entra PIM, CyberArk PAM Self-Hosted, AWS IAM Identity Center, Azure RBAC, SIEM |
| Shown in | 05 and 09 in full; lab insets on 01, 06, 08 and 10 | 01-04, 06-08, 10 |
| Status | Proposed design. Nothing here has been configured or tested yet | Proposed design. Not deployed |

The lab does not run CyberArk, SailPoint or Entra ID, and Keycloak and OpenBao appear only in the lab view. OpenBao manages secrets; it does not record sessions. Session recording is CyberArk PSM's job (04). GitHub Actions appears only as an optional deployment design and is not part of the lab.

**Which system is responsible for what**

| Job | Enterprise | Lab |
|---|---|---|
| Authentication | Entra ID with Conditional Access | Keycloak |
| Permission assignment | SailPoint into AD, then each target: app roles, AWS permission sets, Azure RBAC | Keycloak realm roles set by Terraform |
| Credential management | CyberArk Vault and CPM (human privileged accounts) | OpenBao (workload credentials) |
| Session brokering and recording | CyberArk PSM | Not covered |

## Proposed practice tracks

35 proposed exercises, grouped into four tracks. The practice index gives each one a proposed ID, IAM-001 to IAM-035, with a brief and an acceptance check: [ticket index](tickets.md). No ticket system holds them, and each diagram page still lists the exercises related to it.

| Track | Exercises | Diagrams |
|---|---|---|
| IAM administration | 5 | 02, 05, 06 |
| IAM engineering | 7 | 02, 05, 06, 08 |
| PAM/CyberArk engineering | 13 | 03, 04, 07, 09 |
| Enterprise IAM architecture | 10 | 01, 07, 08, 09, 10 |

## Files and exports

```
identity/enterprise-iam-pam/
├── architecture/   01, 08
├── engineering/    02-07, 09
├── consulting/     10
└── linkedin/       4:5 versions of all ten
```

- Every diagram has an editable `.drawio` source (open it at https://app.diagrams.net or with the VS Code "Draw.io Integration" extension), a PNG preview rendered at 2x, and a Markdown page.
- `linkedin/` holds a 1080×1350 PNG and its `.drawio` source for each diagram. These are simplified vertical reflows for mobile, not crops of the full diagram.
- SVG exports are not included: the rendering setup used here only produces PNG.
- Line styles are the same in every diagram: solid green for provisioning, blue dashes for sign-in and tokens, red dash-dot for privileged sessions, amber dashes for credential retrieval and rotation, purple dots for audit events, and solid grey for requests, approvals and decisions.
- Product names (SailPoint, CyberArk, Microsoft Entra, AWS, Keycloak, OpenBao) describe a proposed design. Their use does not mean this organization runs them.
