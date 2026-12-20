# 04 · Kubernetes Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Is a problem in routing (Services, endpoints) or in scheduling (nodes, capacity)?

[![Kubernetes Architecture](04-kubernetes-architecture.png)](04-kubernetes-architecture.png)

Files: [editable source](04-kubernetes-architecture.drawio) · [SVG](04-kubernetes-architecture.svg) · [PNG](04-kubernetes-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/04-kubernetes-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

payments/api needs to run as several replicas across zones, scale with load, get configuration and secrets safely, and be reachable on a stable name. Without a clear model of desired state, teams fix pods by hand and the cluster drifts from what Git says.

## Components

| Component | Role in this view |
|---|---|
| kubectl apply | manifests submitted as desired state |
| kube-apiserver + etcd | authn, RBAC, admission · state stored |
| Controllers + scheduler | ReplicaSet creates pods, scheduler places them |
| Nodes in three zones | kubelet + containerd run payments-api replicas |
| Service + Ingress | stable name, TLS, path /api |

## Numbered flow

1. kubectl or a GitOps agent submits manifests to kube-apiserver, which authenticates, checks RBAC and runs admission policy.
2. The API server stores the Deployment in etcd; it is the only component that talks to etcd.
3. The Deployment controller creates a ReplicaSet, which creates 3 pods (Pending).
4. kube-scheduler binds each pod to a node with room, spreading them across zones a, b and c.
5. On each node, kubelet asks containerd to pull the image and start containers, then runs probes.
6. The Service payments-api (ClusterIP) selects ready pods; kube-proxy programs routing.
7. Ingress for app.example.com sends /api to the Service with TLS, behind a cloud load balancer.
8. A HorizontalPodAutoscaler keeps 3 to 12 replicas at 70% CPU; ConfigMaps, Secrets (from a vault via CSI), PVCs and NetworkPolicies complete the object model.

## Failure symptom and next observation

- **Failure symptom:** Pods exist but the API is unreachable, or pods are not placed at all.
- **Next diagnostic observation:** Check Service endpoints for routing and pod events (FailedScheduling) for scheduling; views 17 and 19 follow each branch.

Failure scenario: The readiness probe checks the database. When the database is briefly slow, every pod becomes unready at once and the Service has no endpoints, turning a slowdown into an outage. Readiness should check the pod itself.

Diagnostic order:

1. kubectl describe the pod to read events (scheduling, image pull, probe failures).
2. Check the Service's endpoints to see whether any pods are ready.
3. Read the container logs and the previous container's logs after a restart.
4. Check node pressure and the scheduler's reasons for Pending pods.

## Proposed validation

Proposed: in a test cluster, cordon one node and confirm the Deployment keeps 3 ready replicas on the remaining zones. Not run.

## Rollback condition

If a manifest change breaks routing or scheduling, roll the Deployment and Service back to the previous revision.

## Design trade-off

Spreading replicas across zones protects against a zone failure but adds cross-zone traffic cost and latency. The design spreads pods but keeps topology-aware routing so most requests stay in-zone.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | After each deploy, a check confirms 3 ready replicas spread across three zones and that the Service has 3 endpoints. |
| **Consultant:** impact, cost or continuity | Without a clear model of desired state, teams fix pods by hand and the cluster drifts from what Git says. What managed Kubernetes costs to run and the skills a team needs. |
| **Architect:** alternative and deciding constraint | Current decision: Declare desired state in YAML, let the control plane store it and controllers reconcile it, spread replicas across zones and expose them through a Service and Ingress. Alternative: Docker Compose only, with no Kubernetes. Far simpler for one service, but no rolling updates or autoscaling to practise. The learning goals for the exercise decide; kind stays optional. |

<details>
<summary>Five interview questions</summary>

1. What happens, step by step, after kubectl apply?
2. Why does only the API server talk to etcd?
3. What is the difference between a Deployment and a ReplicaSet?
4. Why do pods need a Service in front of them?
5. What is the difference between readiness and liveness probes?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
