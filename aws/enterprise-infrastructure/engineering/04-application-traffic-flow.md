# 04 · Application Traffic Flow

**Status:** Proposed design · **Category:** Engineering · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Application Traffic Flow](04-application-traffic-flow.png)](04-application-traffic-flow.png)

Files: [editable source](04-application-traffic-flow.drawio) · [SVG](04-application-traffic-flow.svg) · [PNG](04-application-traffic-flow.png) · [LinkedIn 4:5 version](../linkedin/04-application-traffic-flow-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A synthetic canary calls GET /api/orders every minute and records time per stage, so the latency budget can be compared with real numbers once measured. |
| **Business consequence** | When a page is slow, nobody knows whether to look at DNS, the edge, the app or the database, so incidents take longer. |
| **Architectural decision** | Static content is served from the edge, API calls go to the origin, hot reads come from Redis, and anything slow (receipts) moves to a queue. |

## Business problem

Support hears that the orders page is sometimes slow. The team needs a shared picture of what one request touches, in what order, and how much time each hop is allowed.

## Walkthrough

1. Route 53 resolves shop.example.com to the nearest CloudFront edge.
2. The browser opens TLS to the edge.
3. AWS WAF applies rate limits and OWASP rules; bad bots get 403.
4. A cache hit for /static/* is served from the edge and the origin never sees it; a miss goes to S3.
5. /api/* goes to the Application Load Balancer in the public subnets.
6. The ALB forwards GET /api/orders to an ECS Fargate API task in a private subnet.
7. The task checks ElastiCache Redis; on a cache miss it queries Aurora.
8. The task publishes an order event to SQS; a Lambda worker polls it and sends a receipt through SNS.
9. The JSON response returns through the ALB and CloudFront.

## Design trade-off

Caching API responses in Redis cuts Aurora load and latency, but the app must handle stale data and invalidation. The design caches hot reads only and keeps Aurora as the source of truth.

## Realistic failure

A WAF rate rule is set too low. A corporate customer behind one NAT address gets 403s at month end. CloudFront and the ALB look healthy; only WAF logs show the blocked requests.

## Troubleshooting steps

1. Check the response headers (x-cache, x-amz-cf-pop) to see whether the request was served at the edge.
2. Search WAF sampled requests and logs for the client IP and the rule that matched.
3. Compare ALB TargetResponseTime with total time to split edge from origin latency.
4. Use X-Ray traces on the task to see time spent in Redis and Aurora.

## Proposed validation check

Proposed: run the CloudWatch Synthetics canary for a week in staging and compare p50 per stage with the ~100 ms budget. The budget figures in the diagram are illustrative targets.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Where each hop's latency comes from and which logs prove it. |
| **Consultant** | Which part of the request is worth optimizing for the business: edge caching, the API or the database. |
| **Architect** | What is synchronous on the user's path and what is moved off it into SQS and Lambda. |

<details>
<summary>Five interview questions</summary>

1. What happens differently for /static/* and /api/* requests?
2. Why publish the order event to SQS instead of sending the receipt in the request?
3. How do you tell an edge problem from an origin problem?
4. What are the risks of caching API data in Redis?
5. Where would you set timeouts along this path?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
