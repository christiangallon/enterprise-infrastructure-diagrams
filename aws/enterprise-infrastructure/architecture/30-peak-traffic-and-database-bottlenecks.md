# 30 · Peak Traffic and Database Bottlenecks

**Status:** Proposed design · **Category:** Architecture · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** During a traffic peak, will more app instances help, or add database pressure?

[![Peak Traffic and Database Bottlenecks](30-peak-traffic-and-database-bottlenecks.png)](30-peak-traffic-and-database-bottlenecks.png)

Files: [editable source](30-peak-traffic-and-database-bottlenecks.drawio) · [SVG](30-peak-traffic-and-database-bottlenecks.svg) · [PNG](30-peak-traffic-and-database-bottlenecks.png) · [LinkedIn 1080 × 1350](../linkedin/30-peak-traffic-and-database-bottlenecks-linkedin.png)

## Business impact

A seasonal peak is when the fictional fintech's customers most need the portal. Adding instances by reflex can exhaust database connections and turn slowness into errors.

## Components

| Component | Role in this view |
|---|---|
| Request count | per target, from the ALB |
| Healthy targets | ASG max 6 in prod |
| App CPU | target tracking at 60% |
| DB connections | instances × pool size |
| Query latency | Performance Insights |
| Where is the limit? | compare the five signals |
| Scale the app | CPU high, DB has headroom |
| Fix the database first | query, index, pool limits |
| Scale-out adds pressure | connections near max, latency up |

## Numbered flow

1. The ALB reports request count per target.
2. Requests spread over healthy targets; prod can scale to 6.
3. App CPU drives target tracking at 60%.
4. Each instance opens a pool of database connections.
5. Query latency comes from Performance Insights.
6. If app CPU is high and the database has headroom, scale the app.
7. If connections are near the limit and query latency is rising while app CPU is moderate, more instances add pressure: fix the database first (slow query, missing index, pool limits).

## Failure symptom and next observation

- **Failure symptom:** Response time rises during a peak; the CPU alarm fires and scaling seems too slow.
- **Next diagnostic observation:** Plot app CPU, database connections and query latency on the same time axis. Which one rises first shows where the limit is.

## Proposed validation

Proposed: an offline load model using the repository's cpu-stress and dropped-index simulations to show both branches. No live traffic was measured.

## Rollback condition

If raising the Auto Scaling maximum increases database errors, lower it again and address the database limit first.

## Design trade-off

Request-count scaling reacts faster to traffic than CPU scaling, but both ignore database health. The design keeps the database signals beside the scaling decision rather than inside it.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-008 | Too many connections to PostgreSQL (Database) |
| TKT-013 | CPU alarm firing, scaling too slow (CloudWatch) |
| TKT-034 | Seasonal peak overwhelms capacity (Auto Scaling) |
| TKT-035 | Slow queries after index dropped (Database) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: the order in which CPU, connections and latency rise. |
| **Consultant:** impact, cost or continuity | Scaling the right tier keeps the portal usable at the moment it matters most, without paying for instances that do not help. |
| **Architect:** alternative and deciding constraint | An alternative is a read replica for report queries plus RDS Proxy for connection pooling. It adds database capacity but costs more and adds replica lag. The share of read-only traffic decides. |

<details>
<summary>Five interview questions</summary>

1. Why can adding app instances make a database bottleneck worse?
2. Which signal rises first in an app-bound peak?
3. How would you size connection pools against max_connections?
4. When would a read replica help, and when would it not?
5. How would you rehearse a peak without live traffic?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
