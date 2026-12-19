# 12 · Vector Index Lifecycle

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Vector Index Lifecycle](12-vector-index-lifecycle.png)](12-vector-index-lifecycle.png)

Files: [editable source](12-vector-index-lifecycle.drawio) · [SVG](12-vector-index-lifecycle.svg) · [PNG](12-vector-index-lifecycle.png) · [LinkedIn 4:5 version](../linkedin/12-vector-index-lifecycle-linkedin.png) ([source](../linkedin/12-vector-index-lifecycle-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-006](../tickets.md#ai-006), [AI-020](../tickets.md#ai-020) |
| Ticket track | RAG and data engineering |

## Business problem

Indexes drift from their sources, and embedding upgrades can silently break retrieval.

## Components

- documents, chunks, embeddings tables
- Reconciliation job
- Alerting
- Parallel index for upgrades

## Numbered flow

1. One document version has many chunks; each has one vector per embedding version.
2. Reconciliation compares source versions, chunk counts and ACL hashes.
3. Mismatches alert the data on-call.
4. Upgrades build a new table alongside.
5. After evaluation, query embedder and table switch together.
6. The old table is kept for 14 days, then dropped.

## Identity checks

- allowed_groups copied onto chunks so filters don't depend on joins.
- ACL hash changes trigger re-labelling.

## Trade-off

Keeping two indexes doubles storage for a while, but keeps rollback safe.

## Failure scenario

Vector database synchronization failure (AI-006); new embedding version incompatible with the old index (AI-020).

## Troubleshooting steps

1. Compare chunk counts per doc_id with the source.
2. Check embedding_model on mixed rows.
3. Re-run the update for the affected doc.
4. Remove the old version when complete.

## Proposed validation

Crash a synthetic update halfway; reconciliation must find and repair it. Proposed, not run.

## Related tickets

- [AI-006](../tickets.md#ai-006): Vector database synchronization failure
- [AI-020](../tickets.md#ai-020): A new embedding version is incompatible with the old index

## Three perspectives

- **AI engineer:** Store the embedding model version on every row.
- **AI consultant:** Upgrades become routine instead of risky. Ask how long rollback must stay possible.
- **AI architect:** The index alias is part of the release bundle (24).

<details>
<summary>Five interview questions</summary>

1. Why never mix embedding versions?
2. How does reconciliation work?
3. Why copy permissions onto chunks?
4. How do you switch indexes safely?
5. When can the old index be dropped?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
