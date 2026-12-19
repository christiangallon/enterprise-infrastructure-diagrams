# 01 · Enterprise Generative AI Architecture

**Status:** Proposed design · **Category:** Architecture · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![Enterprise Generative AI Architecture](01-enterprise-generative-ai-architecture.png)](01-enterprise-generative-ai-architecture.png)

Files: [editable source](01-enterprise-generative-ai-architecture.drawio) · [SVG](01-enterprise-generative-ai-architecture.svg) · [PNG](01-enterprise-generative-ai-architecture.png) · [LinkedIn 4:5 version](../linkedin/01-enterprise-generative-ai-architecture-linkedin.png) ([source](../linkedin/01-enterprise-generative-ai-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | None mapped to this diagram |
| Ticket track | n/a |

## Business problem

Engineers at Czar Financial Technologies (fictional) lose time during incidents hunting through runbooks, release notes and tickets. A generative assistant could help, but only if it answers from approved sources, respects who may see what, and never acts on its own.

## Components

- Chat interface: where the employee asks the question
- Identity provider: Keycloak in the lab, Entra ID in the enterprise option
- Application API: validates the token and applies policy
- Authorization service: decides whether this person may ask about this data class
- Authorized retrieval: returns only passages the user may open
- Model gateway: routes to an approved model (Ollama, Bedrock or Azure OpenAI)
- Output validation: checks citations and the possible-versus-confirmed wording
- Monitoring: metadata-only audit events

## Numbered flow

1. The engineer signs in and asks: "Why did the load balancer mark our payment service unhealthy after the release?"
2. The API validates the token and reads the user's groups.
3. The authorization service allows the request for this role and data class.
4. Retrieval searches only chunks labelled for the user's groups and returns cited passages.
5. The model gateway sends the question and passages to an approved model, which drafts an answer.
6. Validation removes unsupported claims and labels the readiness-path change as a possible cause.
7. The cited answer returns; an audit event records who asked, which sources were used and each decision.

## Identity checks

- Token signature, issuer, audience and expiry are checked at the API.
- The authorization service, not the model, decides access per request.
- Retrieval filters by group labels inside the search.
- The model gateway only routes to models approved for the data class (20).

## Trade-off

Splitting authorization, retrieval and validation into separate services adds latency and moving parts. In exchange, a clever prompt cannot widen access, because the model never holds permissions.

## Failure scenario

A new document source is connected without group labels, and retrieval treats its chunks as open. A contractor's answer cites an internal runbook.

## Troubleshooting steps

1. Find the source ID in the audit event for the answer.
2. Check the ingestion log for that document's ACL hash (11).
3. Confirm quarantine rules ran for unlabelled documents.
4. Purge cached answers that cited it (10) and add the case to the evaluation set (25).

## Proposed validation

Run the four employee scenarios in the lab (09) as engineer and contractor and compare the cited sources with the permission labels. Proposed, not run.

## Related tickets

None mapped to this diagram.

## Three perspectives

- **AI engineer:** Build each box as its own service with a clear contract, and debug by following one request ID through the audit events.
- **AI consultant:** The outcome is faster, cited incident answers without new access risk. Ask stakeholders which data classes the first release may touch.
- **AI architect:** Boundaries sit between identity, policy, retrieval and the model, so the hosting option (21 or 22) can change without changing who decides.

<details>
<summary>Five interview questions</summary>

1. Why should the model never hold permissions itself?
2. Where is the trust boundary between retrieval and the model?
3. How would you prove a contractor cannot see restricted runbooks?
4. What does the audit event need to contain, and what must it never contain?
5. Which part would you build first, and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
