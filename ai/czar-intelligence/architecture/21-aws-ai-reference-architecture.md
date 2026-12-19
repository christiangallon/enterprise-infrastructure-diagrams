# 21 · AWS AI Reference Architecture

**Status:** Proposed design · option · **Category:** Architecture · **Group:** C · Cloud, reliability and operations · [Back to the overview](../README.md)

[![AWS AI Reference Architecture](21-aws-ai-reference-architecture.png)](21-aws-ai-reference-architecture.png)

Files: [editable source](21-aws-ai-reference-architecture.drawio) · [SVG](21-aws-ai-reference-architecture.svg) · [PNG](21-aws-ai-reference-architecture.png) · [LinkedIn 4:5 version](../linkedin/21-aws-ai-reference-architecture-linkedin.png) ([source](../linkedin/21-aws-ai-reference-architecture-linkedin.drawio))

| Quick facts | |
|---|---|
| Evidence status | Proposed design · option. Synthetic data; events are simulated. Nothing shown here has been deployed or tested. |
| Practice tickets | [AI-031](../tickets.md#ai-031), [AI-035](../tickets.md#ai-035) |
| Ticket track | Enterprise AI architecture |

## Business problem

If Czar hosts on AWS, the same controls must map onto AWS services with clear data paths.

## Components

- API Gateway with JWT authorizer
- Chat service on ECS Fargate
- Verified Permissions
- Lambda ingestion
- OpenSearch Serverless
- Amazon Bedrock
- S3 with KMS
- IAM roles per service
- CloudWatch and CloudTrail

## Numbered flow

1. The employee calls API Gateway with a token.
2. The chat service asks Verified Permissions.
3. It queries OpenSearch with the user's groups.
4. It sends the prompt to Bedrock through a private endpoint.
5. Ingestion moves documents from S3 into OpenSearch.
6. Logs and metrics go to CloudWatch.

## Identity checks

- Token at API Gateway; decisions in Verified Permissions; IAM roles limit services.

## Trade-off

Managed services reduce operations but tie the design to AWS APIs.

## Failure scenario

Compare AWS and Azure for a restricted data class (AI-031); decide self-hosted versus managed inference (AI-035).

## Troubleshooting steps

1. List where restricted text would travel.
2. Check provider terms in the inventory (20).
3. Compare with 22.

## Proposed validation

A design review against the AWS Bedrock retrieval filter guidance. Proposed, not run.

## Related tickets

- [AI-031](../tickets.md#ai-031): Compare AWS and Azure for a restricted data class
- [AI-035](../tickets.md#ai-035): Decide whether to self-host inference or use a managed model

## Three perspectives

- **AI engineer:** Give each service one IAM role and test that the chat role cannot read raw S3.
- **AI consultant:** Uses AWS skills the firm may already have (aws/). Ask which region and data classes apply.
- **AI architect:** Alternative to 22; the identity and policy boundaries stay the same.

<details>
<summary>Five interview questions</summary>

1. Which service authorizes each request?
2. Why a private endpoint to Bedrock?
3. Where is the group filter applied?
4. What does CloudTrail add?
5. How would you compare this with Azure?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · option · synthetic data, simulated events</sub>
