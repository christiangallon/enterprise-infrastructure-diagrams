# 13 · Hybrid Search and Reranking

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Hybrid Search and Reranking](13-hybrid-search-and-reranking.png)](13-hybrid-search-and-reranking.png)

Files: [editable source](13-hybrid-search-and-reranking.drawio) · [SVG](13-hybrid-search-and-reranking.svg) · [PNG](13-hybrid-search-and-reranking.png) · [LinkedIn 4:5 version](../linkedin/13-hybrid-search-and-reranking-linkedin.png) ([source](../linkedin/13-hybrid-search-and-reranking-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-004](../tickets.md#ai-004), [AI-021](../tickets.md#ai-021) |
| Ticket track | RAG and data engineering |

## Business problem

Semantic search misses exact identifiers like INC-SIM-0042; keyword search misses paraphrased symptoms.

## Components

- Keyword search: PostgreSQL full text
- Semantic search: pgvector
- Permission filter on both
- Reciprocal rank fusion
- Cross-encoder reranker
- Evaluation

## Numbered flow

1. The query and user groups arrive.
2. Keyword and semantic searches run.
3. Both result sets are limited to the user's groups.
4. Results merge by reciprocal rank fusion.
5. A local cross-encoder reranks the top 20.
6. The top five go to the context.

## Identity checks

- The filter applies to both searches, not just one.

## Trade-off

Two searches plus reranking add latency (an estimate to measure).

## Failure scenario

Incorrect document retrieval (AI-004); search misses an exact incident number (AI-021).

## Troubleshooting steps

1. Run the query through each search alone.
2. Check tokenization of the ID.
3. Inspect fusion ranks.
4. Add the query to the labelled set.

## Proposed validation

Labelled ID and symptom queries; the expected source must reach the top five. Proposed, not run.

## Related tickets

- [AI-004](../tickets.md#ai-004): Incorrect document retrieval
- [AI-021](../tickets.md#ai-021): Search misses an exact incident number

## Three perspectives

- **AI engineer:** Log ranks from each search so misses are attributable.
- **AI consultant:** Engineers find tickets by number and by symptom. Ask which identifiers matter most.
- **AI architect:** Managed search (21, 22) offers hybrid modes; the filter rule stays the same.

<details>
<summary>Five interview questions</summary>

1. Why combine keyword and semantic search?
2. How does rank fusion work?
3. What does a reranker cost?
4. How would you debug a missed ID?
5. Where must the permission filter run?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
