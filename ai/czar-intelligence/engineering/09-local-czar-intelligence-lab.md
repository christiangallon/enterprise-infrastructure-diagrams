# 09 · Local Czar Intelligence Lab

**Status:** Proposed design · local lab · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Local Czar Intelligence Lab](09-local-czar-intelligence-lab.png)](09-local-czar-intelligence-lab.png)

Files: [editable source](09-local-czar-intelligence-lab.drawio) · [SVG](09-local-czar-intelligence-lab.svg) · [PNG](09-local-czar-intelligence-lab.png) · [LinkedIn 4:5 version](../linkedin/09-local-czar-intelligence-lab-linkedin.png) ([source](../linkedin/09-local-czar-intelligence-lab-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design · local lab. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-035](../tickets.md#ai-035) |
| Ticket track | Enterprise AI architecture |

## Business problem

The design needs a place to be tried without paid services or live tenants. The lab runs the whole path on one machine with synthetic data.

## Components

- Chat UI
- Keycloak: realms, users, groups
- FastAPI: token validation and policy
- PostgreSQL + pgvector
- Ollama: local chat and embedding models
- LangChain or LlamaIndex (optional)
- MLflow: evaluation runs
- Docker Compose

## Numbered flow

1. Docker Compose starts the services.
2. A synthetic engineer and contractor sign in through Keycloak.
3. FastAPI validates tokens and applies policy.
4. pgvector returns permitted chunks.
5. Ollama drafts the answer.
6. Validation checks citations; MLflow records evaluation runs.

## Identity checks

- Two synthetic personas with different groups.
- Keycloak tokens checked on every request.

## Trade-off

Local models are slower and weaker than hosted ones, but the lab exists to test controls, not model quality.

## Failure scenario

Local versus managed inference is undecided (AI-035): a local model may be too slow for streaming answers.

## Troubleshooting steps

1. Measure p95 per span in the lab.
2. Compare with the latency target.
3. Record the decision criteria for self-hosting versus managed.

## Proposed validation

Bring the stack up and run the four scenario tests. Proposed lab design; nothing has been run, so no results are claimed.

## Related tickets

- [AI-035](../tickets.md#ai-035): Decide whether to self-host inference or use a managed model

## Three perspectives

- **AI engineer:** Pin every image and model digest so lab runs are repeatable.
- **AI consultant:** A free, repeatable test bed lowers risk before any spend. Ask what the lab must prove first.
- **AI architect:** Lab components map one to one to enterprise options (21, 22, 23), so findings carry over.

<details>
<summary>Five interview questions</summary>

1. What does the lab prove, and what can it not prove?
2. Why two personas?
3. Why pin model digests?
4. When would you move from Ollama to a managed model?
5. How would you reset the lab to a known state?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · local lab · synthetic data, simulated events</sub>
