# 02 · RAG Architecture

**Status:** Proposed design · **Category:** Engineering · **Group:** A · Original architecture topics · [Back to the overview](../README.md)

[![RAG Architecture](02-rag-architecture.png)](02-rag-architecture.png)

Files: [editable source](02-rag-architecture.drawio) · [SVG](02-rag-architecture.svg) · [PNG](02-rag-architecture.png) · [LinkedIn 4:5 version](../linkedin/02-rag-architecture-linkedin.png) ([source](../linkedin/02-rag-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | None mapped to this diagram |
| Ticket track | n/a |

## Business problem

A general model knows nothing about Czar's runbooks or the latest release, and it will invent plausible answers. Retrieval-augmented generation grounds answers in the firm's documents and shows where each claim came from.

## Components

- Query embedder: same model and version as the index
- Vector and keyword search over permitted chunks
- Reranker: picks the best five passages
- Prompt assembler: fixed order, source IDs kept
- Model: drafts with [source] markers
- Validator: checks every claim (16)

## Numbered flow

1. The question arrives with the user's groups.
2. It is embedded with the index's embedding model.
3. Search returns the top 20 permitted chunks.
4. The reranker keeps the best five with source IDs.
5. The prompt is assembled and the model drafts an answer.
6. Validation removes or rewords unsupported claims before the answer is returned.

## Identity checks

- The group filter runs inside the search query.
- Source IDs travel with each passage so validation can re-check access.

## Trade-off

Retrieving more passages raises the chance the right one is included but costs tokens and dilutes the prompt. Five reranked passages is a starting point to measure, not a result.

## Failure scenario

The release note is indexed under an old document version, so search returns the previous readiness path and the answer is confidently wrong.

## Troubleshooting steps

1. Check which doc_id and version the cited chunk came from.
2. Compare it with the source system's latest version.
3. Look for a failed or partial update in the ingestion log (12).
4. Re-run the evaluation item for this question (25).

## Proposed validation

Labelled questions where the expected source is known; measure whether it reaches the top five. Proposed, not run.

## Related tickets

None mapped to this diagram.

## Three perspectives

- **AI engineer:** Log the retrieved chunk IDs and scores per request so you can tell a retrieval miss from a generation error.
- **AI consultant:** Cited answers let engineers verify quickly. Ask which sources are authoritative when two documents disagree.
- **AI architect:** Retrieval quality limits answer quality; the index, embedding model and prompt version must ship together (05).

<details>
<summary>Five interview questions</summary>

1. How do you tell a retrieval failure from a generation failure?
2. Why must the query and the index use the same embedding version?
3. What does the reranker add over vector search alone?
4. How many passages would you send, and how would you decide?
5. What happens when two sources disagree?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
