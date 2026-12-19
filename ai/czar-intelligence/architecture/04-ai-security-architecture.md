# 04 · AI Security Architecture

**Status:** Proposed design · **Category:** Architecture · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![AI Security Architecture](04-ai-security-architecture.png)](04-ai-security-architecture.png)

Files: [editable source](04-ai-security-architecture.drawio) · [SVG](04-ai-security-architecture.svg) · [PNG](04-ai-security-architecture.png) · [LinkedIn 4:5 version](../linkedin/04-ai-security-architecture-linkedin.png) ([source](../linkedin/04-ai-security-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-025](../tickets.md#ai-025) |
| Ticket track | AI security and governance |

## Business problem

Security reviewers need to see where each control sits and who owns it, not a promise that the model will behave.

## Components

- User identity: Keycloak or Entra ID with MFA
- Request policy: role and data class
- Document permissions: labels from ingestion
- Model access: approved models per class
- Output checks: citations and redaction
- Audit: metadata-only events

## Numbered flow

1. The user authenticates and receives a token with groups.
2. Request policy checks role and data class.
3. Document permissions filter the search.
4. Model access allows only approved models for the class.
5. Output checks remove restricted names and unsupported claims.
6. Each decision is written to the audit log.

## Identity checks

- Each checkpoint can deny on its own.
- A document without permission metadata is quarantined, not indexed (AI-025).

## Trade-off

Layered checks repeat some work and add latency, but no single bug opens everything.

## Failure scenario

A document arrives without permission metadata and an older ingestion job indexes it as public (AI-025).

## Troubleshooting steps

1. Search the ingestion log for documents with an empty ACL.
2. Confirm quarantine is enforced in every ingestion path.
3. Remove the chunks and purge caches.
4. Notify the document owner to label it.

## Proposed validation

Feed a synthetic unlabelled document through ingestion; expect quarantine and an alert. Proposed, not run.

## Related tickets

- [AI-025](../tickets.md#ai-025): A document arrives without permission metadata

## Three perspectives

- **AI engineer:** Write a test per checkpoint that proves it denies on its own with the others disabled.
- **AI consultant:** Reviewers get a control map with named owners. Ask who accepts the risk if one checkpoint is temporarily off.
- **AI architect:** Controls are placed at trust boundaries so they survive a change of model or cloud.

<details>
<summary>Five interview questions</summary>

1. Why filter documents inside the search rather than after it?
2. Which checkpoint would you test first?
3. What should happen to an unlabelled document?
4. How do you keep audit logs useful without storing prompts?
5. Who owns each checkpoint?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
