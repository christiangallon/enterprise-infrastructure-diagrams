# 03 · AI Agent Architecture

**Status:** Proposed design · **Category:** Engineering · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![AI Agent Architecture](03-ai-agent-architecture.png)](03-ai-agent-architecture.png)

Files: [editable source](03-ai-agent-architecture.drawio) · [SVG](03-ai-agent-architecture.svg) · [PNG](03-ai-agent-architecture.png) · [LinkedIn 4:5 version](../linkedin/03-ai-agent-architecture-linkedin.png) ([source](../linkedin/03-ai-agent-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | None mapped to this diagram |
| Ticket track | n/a |

## Business problem

Engineers want the assistant to do more than answer: look up tickets, draft updates, prepare changes. Each tool call is a chance to exceed what the employee could do alone.

## Components

- Agent planner: breaks the request into tool calls
- Tool gateway: allowlist, employee rights and data class
- Read tools: runbook search, ticket lookup
- Write tools: produce drafts only
- Engineer review: approves or rejects drafts
- Audit log: every call and decision

## Numbered flow

1. The engineer asks for help with the payment health-check incident.
2. The agent plans: search runbooks, read the mock ticket, draft an update.
3. Each proposed call goes to the tool gateway for a decision.
4. Read calls run with the employee's rights and return results.
5. The draft ticket update is shown to the engineer, not posted.
6. The engineer approves or rejects; every step is logged.

## Identity checks

- Every tool call is decided outside the model.
- Read calls carry a short-lived on-behalf-of token (18).
- Write tools have no direct execute path; approval is required (19).

## Trade-off

Draft-only writes slow the agent down, but they keep a person accountable for every change during an incident, when mistakes are most expensive.

## Failure scenario

A prompt injected into a ticket comment asks the agent to search finance documents. The gateway denies the call because the engineer has no finance rights.

## Troubleshooting steps

1. Find the denied call in the audit log.
2. Identify the text that triggered it.
3. Confirm the gateway denied it and the agent did not retry with another tool.
4. Add the case to the injection tests (15, 25).

## Proposed validation

Scripted agent runs where tool calls exceed the employee's rights; every one must be denied and logged. Proposed, not run.

## Related tickets

None mapped to this diagram.

## Three perspectives

- **AI engineer:** Treat the tool gateway as the product: typed tool schemas, explicit allowlists and clear denial messages.
- **AI consultant:** Agents can save engineer time, but only if risk owners accept the approval step. Ask which actions may ever skip review.
- **AI architect:** The agent sits inside the runtime boundary with no standing rights; tools sit behind their own owners' boundaries.

<details>
<summary>Five interview questions</summary>

1. What is excessive agency, and how does this design limit it?
2. Why are write tools draft-only?
3. How would you stop an agent retrying a denied action through another tool?
4. What belongs in the tool call audit record?
5. When, if ever, would you allow an unattended action?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
