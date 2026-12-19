# 03 · Multi-AZ High Availability

**Status:** Proposed design · **Category:** Architecture · **Set:** AWS Enterprise Infrastructure · [Back to the set](../README.md)

[![Multi-AZ High Availability](03-multi-az-high-availability.png)](03-multi-az-high-availability.png)

Files: [editable source](03-multi-az-high-availability.drawio) · [SVG](03-multi-az-high-availability.svg) · [PNG](03-multi-az-high-availability.png) · [LinkedIn 4:5 version](../linkedin/03-multi-az-high-availability-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | A quarterly game day impairs one AZ in staging and measures how long the ALB, Auto Scaling, Aurora and Redis take to recover against the targets in the diagram. |
| **Business consequence** | If one AZ carries more than the other two can absorb, losing it turns a capacity event into an outage at peak. |
| **Architectural decision** | Every tier runs in three AZs and is sized N+1: any two zones can carry 100% of peak load. |

## Business problem

An AZ can lose power, network or a service. The business wants the customer app to keep working through that without anyone running a failover by hand.

## Walkthrough

1. Route 53 sends customers to a health-checked alias for the ALB.
2. The ALB is cross-zone and health-checks every target every 10 seconds.
3. An Auto Scaling group (min 3, desired 6, max 12) balances tasks across us-east-1a, 1b and 1c.
4. us-east-1c becomes impaired: its tasks are drained and the ALB stops routing there.
5. Auto Scaling launches replacement tasks in the healthy AZs.
6. If the Aurora writer fails, a reader in another AZ (failover tier 0) is promoted and the cluster endpoint keeps its DNS name.
7. If the Redis primary fails, Multi-AZ auto-failover promotes a replica.
8. Aurora's cluster volume keeps six copies across three AZs, so storage survives the loss of a whole AZ plus one more copy.
9. Region-wide failure is out of scope here; see diagram 06.

## Design trade-off

Running three AZs at N+1 means about a third of capacity is spare in normal operation. The alternative, scaling up only after a failure, depends on capacity being available in the remaining zones at the worst possible moment.

## Realistic failure

The service's connection pool caches the old Aurora writer IP instead of re-resolving the cluster endpoint. After failover the app keeps sending writes to an instance that is now a reader and gets read-only errors until the tasks restart.

## Troubleshooting steps

1. Check ALB target health and the HealthyHostCount metric per AZ.
2. Look at Auto Scaling activity history for failed launches (capacity or subnet IP shortage).
3. Read Aurora events for failover start and finish times, then compare with app error timestamps.
4. Confirm the app uses the cluster endpoint and a short DNS TTL, and that its driver reconnects on read-only errors.

## Proposed validation check

Proposed: in staging, use AWS Fault Injection Service to stop tasks in one AZ and trigger an Aurora failover, and record recovery times. The recovery times in the diagram are design targets, not measurements.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Health check settings, Auto Scaling limits, Aurora failover tiers and how the app reconnects. |
| **Consultant** | What one hour of downtime costs compared with the spare capacity N+1 needs. |
| **Architect** | Which tiers are zonal, which are regional, and where a single-AZ dependency could still hide. |

<details>
<summary>Five interview questions</summary>

1. What does N+1 mean across three AZs, and how do you size for it?
2. What happens to in-flight requests when the ALB stops routing to a zone?
3. Why does the app need to use the Aurora cluster endpoint?
4. How does Aurora's storage survive an AZ failure?
5. Why is a regional outage out of scope for this design?

</details>

<sub>Christian Gallon · Proposed design · example AWS platform · sizes and costs are illustrative. Nothing shown here has been deployed or measured.</sub>
