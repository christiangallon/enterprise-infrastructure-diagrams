# 22 · Azure AI Reference Architecture

**Status:** Proposed design · option · **Category:** Architecture · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![Azure AI Reference Architecture](22-azure-ai-reference-architecture.png)](22-azure-ai-reference-architecture.png)

Files: [editable source](22-azure-ai-reference-architecture.drawio) · [SVG](22-azure-ai-reference-architecture.svg) · [PNG](22-azure-ai-reference-architecture.png) · [LinkedIn 4:5 version](../linkedin/22-azure-ai-reference-architecture-linkedin.png) ([source](../linkedin/22-azure-ai-reference-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design · option. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-031](../tickets.md#ai-031), [AI-035](../tickets.md#ai-035) |
| Ticket track | Enterprise AI architecture |

## Business problem

If Czar hosts on Azure, the same controls must map onto Azure services.

## Components

- Entra ID
- API Management (validate-jwt)
- Container Apps with managed identity
- Policy service (OPA)
- Function App ingestion
- Azure AI Search
- Azure OpenAI
- Blob Storage
- Key Vault
- Azure Monitor

## Numbered flow

1. The employee signs in with Entra ID.
2. API Management validates the token.
3. The chat service asks the policy service.
4. It queries AI Search with a security filter.
5. It sends the prompt to Azure OpenAI via a private endpoint.
6. Ingestion moves Blob documents into AI Search; logs go to Azure Monitor.

## Identity checks

- Entra token at API Management; OPA decides; RBAC on managed identities.

## Trade-off

Compared with 21, there is no managed policy store, so the team runs OPA, which keeps one policy language across clouds.

## Failure scenario

Compare AWS and Azure for a restricted data class (AI-031); self-host versus managed (AI-035).

## Troubleshooting steps

1. Check the security filter is in the query.
2. Confirm managed identities have least privilege.
3. Compare with 21.

## Proposed validation

A design review against Microsoft's document-level access guidance for AI Search. Proposed, not run.

## Related tickets

- [AI-031](../tickets.md#ai-031): Compare AWS and Azure for a restricted data class
- [AI-035](../tickets.md#ai-035): Decide whether to self-host inference or use a managed model

## Three perspectives

- **AI engineer:** Test security trimming with two personas against AI Search.
- **AI consultant:** Fits firms already on Entra and Azure (azure/). Ask which option the firm prefers.
- **AI architect:** Alternative to 21; one design choice differs: the policy service.

<details>
<summary>Five interview questions</summary>

1. How does AI Search security trimming work?
2. Why OPA here?
3. What do managed identities replace?
4. Where does Key Vault fit?
5. Which option would you pick and why?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · option · synthetic data, simulated events</sub>
