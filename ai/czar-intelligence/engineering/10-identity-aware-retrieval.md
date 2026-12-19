# 10 · Identity-Aware Retrieval

**Status:** Proposed design · **Category:** Engineering · **Group:** B · Application, retrieval and governance · [Back to the overview](../README.md)

[![Identity-Aware Retrieval](10-identity-aware-retrieval.png)](10-identity-aware-retrieval.png)

Files: [editable source](10-identity-aware-retrieval.drawio) · [SVG](10-identity-aware-retrieval.svg) · [PNG](10-identity-aware-retrieval.png) · [LinkedIn 4:5 version](../linkedin/10-identity-aware-retrieval-linkedin.png) ([source](../linkedin/10-identity-aware-retrieval-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-002](../tickets.md#ai-002), [AI-024](../tickets.md#ai-024) |
| Ticket track | AI security and governance |

## Business problem

Scenario 2: a contractor asks the same incident question as an engineer. The contractor must not see restricted passages, filenames, links or cached answers, and should be offered an access-request path.

## Components

- Token groups from the identity provider
- Permission filter before ranking
- Rank and select
- Source re-check at answer time
- Cache partitioned by permission set
- Limited answer with access-request link

## Numbered flow

1. Groups come from the signed token.
2. The permission filter limits the search to allowed chunks.
3. Ranking selects only from those.
4. Each source is re-checked live before the answer is built.
5. The cache key includes the permission set.
6. The contractor gets a limited answer and an access-request path.

## Identity checks

- Groups are never taken from the question text.
- Role changes invalidate the user's cache entries (AI-024).

## Trade-off

Per-permission caching lowers cache hits but prevents cross-role leaks.

## Failure scenario

Unauthorized document exposure (AI-002), or a cached answer still served after a role change (AI-024).

## Troubleshooting steps

1. Find the cache key used for the answer.
2. Check whether it included the current permission set.
3. Confirm role-change events invalidate entries.
4. Purge and add the case to evaluation.

## Proposed validation

Ask as engineer, then as contractor; the contractor answer must contain no restricted names, links or cached text. Proposed acceptance test for scenario 2, not run.

## Related tickets

- [AI-002](../tickets.md#ai-002): Unauthorized document exposure
- [AI-024](../tickets.md#ai-024): Cached answers remain available after a role change

## Three perspectives

- **AI engineer:** Make the permission set part of every cache key and test with two personas.
- **AI consultant:** Contractors stay productive without seeing restricted content. Ask who approves access requests.
- **AI architect:** Filtering happens before ranking; re-checks guard against stale labels.

<details>
<summary>Five interview questions</summary>

1. Why filter before ranking?
2. How can a cache leak data?
3. What should a contractor see?
4. How do role changes reach the cache?
5. Why re-check sources at answer time?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
