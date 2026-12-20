# 17 · Database Connectivity and Pooling

**Status:** Proposed design · **Category:** Engineering · **Project:** 01 · Enterprise AWS Cloud Infrastructure · [Back to the index](../README.md)

> **Question this view answers:** Is the database problem network, login, connection exhaustion or slow queries?

[![Database Connectivity and Pooling](17-database-connectivity-and-pooling.png)](17-database-connectivity-and-pooling.png)

Files: [editable source](17-database-connectivity-and-pooling.drawio) · [SVG](17-database-connectivity-and-pooling.svg) · [PNG](17-database-connectivity-and-pooling.png) · [LinkedIn 1080 × 1350](../linkedin/17-database-connectivity-and-pooling-linkedin.png)

## Business impact

Every balance and document lookup in the portal reads PostgreSQL. Treating a login error as a capacity problem, or a slow query as a network problem, wastes the first hour of an incident and can make it worse.

## Components

| Component | Role in this view |
|---|---|
| Portal instances | connection pool per instance |
| sg app → sg db | TCP 5432 |
| TLS + login | rds.force_ssl · portal_app role |
| RDS PostgreSQL | Multi-AZ in staging and prod |
| Performance Insights | waits, top SQL |
| Connect timeout | network or SG |
| Authentication failed | password, secret or TLS |
| Too many connections | max_connections reached |
| Slow queries | latency rises, CPU high |
| Test TCP 5432 | from an app instance |
| Read DB log | auth failure reason |
| Count connections | per client vs pool size |
| Top SQL and waits | compare with baseline |
| Database stopped | app returns 503 |

## Numbered flow

1. Each portal instance keeps a connection pool to PostgreSQL on 5432.
2. sg app may reach sg db on 5432; nothing else can.
3. The session uses TLS (rds.force_ssl) and logs in as the portal_app role with the secret's password.
4. RDS PostgreSQL serves the query; Performance Insights records waits and top SQL.
5. Connect timeout: network or security group. Test TCP 5432 from an app instance.
6. Authentication failed: wrong password, stale secret or TLS required. Read the database log.
7. Too many connections: pools across instances exceed max_connections. Count connections per client.
8. Slow queries: compare top SQL and waits with a baseline (an index dropped is one cause).
9. If the database is stopped, the portal returns 503 rather than hanging.

## Failure symptom and next observation

- **Failure symptom:** Portal pages fail or slow down with database errors; which error appears decides the branch.
- **Next diagnostic observation:** Read the exact error the application logs: timeout, authentication failure, 'too many connections' or slow-query latency each point to a different branch.

## Proposed validation

Proposed: replay the repository's local simulations (wrong-db-password, low-max-connections, dropped-index, database-stopped) in Docker Compose and record which observation each produces. Not run in this gallery.

## Rollback condition

If raising max_connections or the instance class does not change the error, roll it back; it was the wrong branch.

## Design trade-off

Per-instance pools are simple, but total connections grow with the fleet. RDS Proxy would cap them centrally at extra cost and one more hop.

## Related tickets

Ticket numbers and diagram numbers are independent. Mappings are suggested; see the [ticket cross-reference](../README.md#ticket-cross-reference).

| Ticket | Scenario |
|---|---|
| TKT-007 | Application cannot authenticate to PostgreSQL (Database) |
| TKT-008 | Too many connections to PostgreSQL (Database) |
| TKT-011 | Database unavailable returns 503 (Database / application) |
| TKT-021 | RDS storage nearly full (Database) |
| TKT-035 | Slow queries after index dropped (Database) |

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable checks: TCP test to 5432, auth failure lines in the PostgreSQL log, pg_stat_activity counts per client, Performance Insights top SQL. |
| **Consultant:** impact, cost or continuity | Separating the four branches early keeps a database incident short and avoids paying for a larger instance that would not have helped. |
| **Architect:** alternative and deciding constraint | The alternative is RDS Proxy in front of the database. It smooths connection storms during scale-out, but adds cost and a component to fail. The ratio of maximum instances times pool size to max_connections is the constraint that decides. |

<details>
<summary>Five interview questions</summary>

1. How would you tell a security group problem from an authentication problem?
2. Why can scaling out the app cause 'too many connections'?
3. What does rds.force_ssl change for clients?
4. When would RDS Proxy be worth its cost?
5. Why should a stopped database produce 503 rather than a hung request?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
