# 06 · Blue-Green Deployment

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Blue-Green Deployment](06-blue-green-deployment.png)](06-blue-green-deployment.png)

Files: [editable source](06-blue-green-deployment.drawio) · [SVG](06-blue-green-deployment.svg) · [PNG](06-blue-green-deployment.png) · [LinkedIn 4:5 version](../linkedin/06-blue-green-deployment-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | Before the switch, the pipeline confirms green passes smoke and integration tests on the private listener and that the database schema works for both versions. |
| **Business consequence** | An in-place deploy that fails leaves customers on a broken version while the team rebuilds the old one. |
| **Architectural decision** | Two identical environments behind one load balancer listener; deploy and test green while blue serves, switch in one change, keep blue warm for rollback. |

## Business problem

payments/api deploys take the service down for minutes and rollbacks mean redeploying the old version, which takes longer than the original deploy.

## Walkthrough

1. Blue (v1.8) serves 100% of traffic across zones a, b and c.
2. Deploy green (v1.9) from the same artifact, same size and same infrastructure code.
3. Test green with smoke, integration and replayed traffic on the private test listener (:8443).
4. Switch: one listener rule change sends all new requests to green within seconds.
5. Watch: keep blue warm for about an hour; if the error rate rises, switch back.
6. Retire blue once green is stable.
7. Database changes follow expand and contract: add columns or tables both versions can use, switch, then remove old ones in a later release.
8. Sessions live in Redis, not in instance memory; queue consumers in green start only after the switch.

## Design trade-off

Blue-green gives near-zero downtime and instant rollback, but doubles infrastructure during each release and needs a database both versions can share.

## Realistic failure

v1.9 includes a migration that renames a column. After the switch, error rates rise and the team switches back, but v1.8 cannot read the renamed column. Expand and contract would have kept both versions working.

## Troubleshooting steps

1. Check which target group the listener rule points to.
2. Compare error rate and latency for blue and green target groups.
3. Check the migration history to confirm the schema works for both versions.
4. Confirm green's queue consumers are not running before the switch.

## Proposed validation check

Proposed: in staging, switch to green and back and confirm no failed requests during either switch. Not run; versions and timings are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Listener rules, test listener, health checks and schema compatibility. |
| **Consultant** | Downtime avoided and the extra infrastructure cost per release. |
| **Architect** | Where state lives and how to keep both environments identical. |

<details>
<summary>Five interview questions</summary>

1. Why is rollback in blue-green faster than redeploying?
2. What is the expand and contract pattern?
3. How do you handle sessions during the switch?
4. Why should green's queue consumers wait until after the switch?
5. When would you choose canary over blue-green?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
