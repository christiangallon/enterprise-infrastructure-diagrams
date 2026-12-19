# 30 · Enterprise AI Integration

**Status:** Proposed design · **Category:** Architecture · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![Enterprise AI Integration](30-enterprise-ai-integration.png)](30-enterprise-ai-integration.png)

Files: [editable source](30-enterprise-ai-integration.drawio) · [SVG](30-enterprise-ai-integration.svg) · [PNG](30-enterprise-ai-integration.png) · [LinkedIn 4:5 version](../linkedin/30-enterprise-ai-integration-linkedin.png) ([source](../linkedin/30-enterprise-ai-integration-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-034](../tickets.md#ai-034) |
| Ticket track | Enterprise AI architecture |

## Business problem

Czar Intelligence depends on identity, platform and cloud work done elsewhere. Each responsibility needs one owner.

## Components

- Enterprise IAM and PAM (identity/)
- Enterprise DevOps Platform (devops/)
- AWS Enterprise Infrastructure (aws/), option A
- Enterprise Azure Infrastructure (azure/), option B
- Czar Intelligence

## Numbered flow

1. IAM provides identities, groups and agent identity.
2. Czar Intelligence offers an access-request path back to IAM.
3. DevOps deploys bundles and receives metrics.
4. The service runs on AWS or Azure, not both.

## Identity checks

- Each integration has a named owning identity (AI-034).

## Trade-off

Depending on other projects avoids duplication but needs clear contracts.

## Failure scenario

Hosting moves to Azure but the agent identity is still an AWS role.

## Troubleshooting steps

1. List each integration's identity.
2. Check it belongs to the hosting platform.
3. Update 18.

## Proposed validation

Design review of the responsibility table. Proposed, not run.

## Related tickets

- [AI-034](../tickets.md#ai-034): Define which identity owns each cross-project integration

## Three perspectives

- **AI engineer:** Document the contract for each integration.
- **AI consultant:** Reuses earlier investment. Ask which hosting option is preferred.
- **AI architect:** AWS and Azure are alternatives; identity and policy stay above the cloud choice.

<details>
<summary>Five interview questions</summary>

1. Which project owns identity?
2. Why are AWS and Azure alternatives?
3. What does DevOps provide?
4. How do you avoid duplicate identities?
5. What breaks when hosting moves?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · synthetic data, simulated events</sub>
