# 04 · Application Traffic Flow

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Where does a customer request spend its time between the browser and the database?

[![Application Traffic Flow](04-application-traffic-flow.png)](04-application-traffic-flow.png)

Files: [editable source](04-application-traffic-flow.drawio) · [SVG](04-application-traffic-flow.svg) · [PNG](04-application-traffic-flow.png) · [LinkedIn 1080 × 1350](../linkedin/04-application-traffic-flow-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic reference design built on ECS Fargate, Aurora and ElastiCache. The project's Terraform, which is the source of truth, builds EC2 Auto Scaling, an Application Load Balancer and RDS PostgreSQL in 10.0.0.0/16 (views 11–20 follow it). This view is kept as a reference and alternative; it is not the implemented design.

## Business impact

Support hears that the orders page is sometimes slow. The team needs a shared picture of what one request touches, in what order, and how much time each hop is allowed. When a page is slow, nobody knows whether to look at DNS, the edge, the app or the database, so incidents take longer.

## Components

| Component | Role in this view |
|---|---|
| Edge | Route 53 → CloudFront TLS → AWS WAF rules |
| Application Load Balancer | public subnets, forwards to private tasks |
| ECS Fargate API task | business logic in a private subnet |
| Redis, then Aurora | hot data first, source of truth on a miss |
| SQS + Lambda | receipt sent asynchronously via SNS |

## Numbered flow

1. Route 53 resolves shop.example.com to the nearest CloudFront edge.
2. The browser opens TLS to the edge.
3. AWS WAF applies rate limits and OWASP rules; bad bots get 403.
4. A cache hit for /static/* is served from the edge and the origin never sees it; a miss goes to S3.
5. /api/* goes to the Application Load Balancer in the public subnets.
6. The ALB forwards GET /api/orders to an ECS Fargate API task in a private subnet.
7. The task checks ElastiCache Redis; on a cache miss it queries Aurora.
8. The task publishes an order event to SQS; a Lambda worker polls it and sends a receipt through SNS.
9. The JSON response returns through the ALB and CloudFront.

## Failure symptom and next observation

- **Failure symptom:** Customers report slow balance pages; the overall ALB response time alarm fires.
- **Next diagnostic observation:** Split the time by stage: ALB TargetResponseTime against the application's own timing and database query latency.

Failure scenario: A WAF rate rule is set too low. A corporate customer behind one NAT address gets 403s at month end. CloudFront and the ALB look healthy; only WAF logs show the blocked requests.

Diagnostic order:

1. Check the response headers (x-cache, x-amz-cf-pop) to see whether the request was served at the edge.
2. Search WAF sampled requests and logs for the client IP and the rule that matched.
3. Compare ALB TargetResponseTime with total time to split edge from origin latency.
4. Use X-Ray traces on the task to see time spent in Redis and Aurora.

## Proposed validation

Proposed: run the CloudWatch Synthetics canary for a week in staging and compare p50 per stage with the ~100 ms budget. The budget figures in the diagram are illustrative targets.

## Rollback condition

If adding a cache or queue changes what customers see (stale balances), remove it and serve from the database again.

## Design trade-off

Caching API responses in Redis cuts Aurora load and latency, but the app must handle stale data and invalidation. The design caches hot reads only and keeps Aurora as the source of truth.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-010 | 502 Bad Gateway from proxy: port mismatch (Application / ALB) |
| TKT-011 | Database unavailable returns 503 (Database / application) |
| TKT-022 | HTTPS listener certificate error (ALB / TLS) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | A synthetic canary calls GET /api/orders every minute and records time per stage, so the latency budget can be compared with real numbers once measured. |
| **Consultant:** impact, cost or continuity | When a page is slow, nobody knows whether to look at DNS, the edge, the app or the database, so incidents take longer. Which part of the request is worth optimizing for the business: edge caching, the API or the database. |
| **Architect:** alternative and deciding constraint | Current decision: Static content is served from the edge, API calls go to the origin, hot reads come from Redis, and anything slow (receipts) moves to a queue. Alternative: Serve every request straight from EC2 and RDS, as the Terraform does, with no cache or queue. Simpler and always current, but every peak lands on the database (view 30). Read volume during peaks decides. |

<details>
<summary>Five interview questions</summary>

1. What happens differently for /static/* and /api/* requests?
2. Why publish the order event to SQS instead of sending the receipt in the request?
3. How do you tell an edge problem from an origin problem?
4. What are the risks of caching API data in Redis?
5. Where would you set timeouts along this path?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
