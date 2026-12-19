# 04 · Kubernetes Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Kubernetes Architecture](04-kubernetes-architecture.png)](04-kubernetes-architecture.png)

Files: [editable source](04-kubernetes-architecture.drawio) · [SVG](04-kubernetes-architecture.svg) · [PNG](04-kubernetes-architecture.png) · [LinkedIn 4:5 version](../linkedin/04-kubernetes-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | After each deploy, a check confirms 3 ready replicas spread across three zones and that the Service has 3 endpoints. |
| **Business consequence** | Without a clear model of desired state, teams fix pods by hand and the cluster drifts from what Git says. |
| **Architectural decision** | Declare desired state in YAML, let the control plane store it and controllers reconcile it, spread replicas across zones and expose them through a Service and Ingress. |

## Business problem

payments/api needs to run as several replicas across zones, scale with load, get configuration and secrets safely, and be reachable on a stable name.

## Walkthrough

1. kubectl or a GitOps agent submits manifests to kube-apiserver, which authenticates, checks RBAC and runs admission policy.
2. The API server stores the Deployment in etcd; it is the only component that talks to etcd.
3. The Deployment controller creates a ReplicaSet, which creates 3 pods (Pending).
4. kube-scheduler binds each pod to a node with room, spreading them across zones a, b and c.
5. On each node, kubelet asks containerd to pull the image and start containers, then runs probes.
6. The Service payments-api (ClusterIP) selects ready pods; kube-proxy programs routing.
7. Ingress for app.example.com sends /api to the Service with TLS, behind a cloud load balancer.
8. A HorizontalPodAutoscaler keeps 3 to 12 replicas at 70% CPU; ConfigMaps, Secrets (from a vault via CSI), PVCs and NetworkPolicies complete the object model.

## Design trade-off

Spreading replicas across zones protects against a zone failure but adds cross-zone traffic cost and latency. The design spreads pods but keeps topology-aware routing so most requests stay in-zone.

## Realistic failure

The readiness probe checks the database. When the database is briefly slow, every pod becomes unready at once and the Service has no endpoints, turning a slowdown into an outage. Readiness should check the pod itself.

## Troubleshooting steps

1. kubectl describe the pod to read events (scheduling, image pull, probe failures).
2. Check the Service's endpoints to see whether any pods are ready.
3. Read the container logs and the previous container's logs after a restart.
4. Check node pressure and the scheduler's reasons for Pending pods.

## Proposed validation check

Proposed: in a test cluster, cordon one node and confirm the Deployment keeps 3 ready replicas on the remaining zones. Not run.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Controllers, probes, Services, Ingress and the object model. |
| **Consultant** | What managed Kubernetes costs to run and the skills a team needs. |
| **Architect** | Control plane responsibilities, zone spread and how GitOps feeds desired state. |

<details>
<summary>Five interview questions</summary>

1. What happens, step by step, after kubectl apply?
2. Why does only the API server talk to etcd?
3. What is the difference between a Deployment and a ReplicaSet?
4. Why do pods need a Service in front of them?
5. What is the difference between readiness and liveness probes?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
