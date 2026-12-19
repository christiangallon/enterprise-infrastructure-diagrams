# 18 · AI Agent Identity and Tool Access

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![AI Agent Identity and Tool Access](18-ai-agent-identity-and-tool-access.png)](18-ai-agent-identity-and-tool-access.png)

Files: [editable source](18-ai-agent-identity-and-tool-access.drawio) · [SVG](18-ai-agent-identity-and-tool-access.svg) · [PNG](18-ai-agent-identity-and-tool-access.png) · [LinkedIn 4:5 version](../linkedin/18-ai-agent-identity-and-tool-access-linkedin.png) ([source](../linkedin/18-ai-agent-identity-and-tool-access-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-012](../tickets.md#ai-012) |
| Ticket track | AI security and governance |

## Business problem

The agent has a service identity, but it acts for employees with different rights. It must never use its own broader access on someone's behalf.

## Components

- Identity provider (Project 04)
- Chat API
- Agent (agent-czar-svc)
- Policy decision
- Tool gateway with token exchange
- Tools with separate owners
- Audit log

## Numbered flow

1. The employee signs in.
2. The API validates the token.
3. The agent proposes a tool call.
4. Policy checks agent allowlist, employee rights and data class.
5. The gateway exchanges for a 5-minute on-behalf-of token.
6. The tool runs; write actions become drafts (19).

## Identity checks

- Workload identity federation; no stored keys.
- On-behalf-of tokens carry the employee's rights.
- Elevated actions use Project 04's just-in-time access.

## Trade-off

Token exchange adds a hop per call but makes every action traceable to a person.

## Failure scenario

Excessive AI agent permissions (AI-012).

## Troubleshooting steps

1. Look up the token ID in the audit log.
2. Check whether the on-behalf-of exchange ran.
3. Block the tool until a test proves it does.

## Proposed validation

A contractor-triggered tool call must run with contractor rights and be denied for restricted data. Proposed, not run.

## Related tickets

- [AI-012](../tickets.md#ai-012): Excessive AI agent permissions

## Three perspectives

- **AI engineer:** Test that the gateway refuses calls without an exchanged token.
- **AI consultant:** Agents cannot become a backdoor. Ask which tools the first release needs.
- **AI architect:** Identity comes from Project 04 (identity/enterprise-iam-pam); the agent owns no standing rights.

<details>
<summary>Five interview questions</summary>

1. What is an on-behalf-of token?
2. Why no long-lived keys?
3. How would you detect an agent using its own rights?
4. Which actions need just-in-time access?
5. What is in the audit record?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
