# 03 · Docker Container Architecture

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Can we trace the running container back to its source, and does it run as non-root with private database access?

[![Docker Container Architecture](03-docker-container-architecture.png)](03-docker-container-architecture.png)

Files: [editable source](03-docker-container-architecture.drawio) · [SVG](03-docker-container-architecture.svg) · [PNG](03-docker-container-architecture.png) · [LinkedIn 1080 × 1350](../linkedin/03-docker-container-architecture-linkedin.png)

> **Note:** This view predates the Czar Financial Technologies case study. It shows a generic example service (payments/api, Java and Maven) on a cloud Kubernetes platform. The case study's proposed stack is the Czar Financial Transaction API: FastAPI and PostgreSQL, Jenkins for the release build, lightweight GitHub Actions PR checks, SonarQube, Trivy, an optional kind cluster and Argo CD. The proposed implementation project `enterprise-devops-platform` was not available to inspect. All CI examples are inactive; nothing here was run.

## Business impact

The payments/api image is large, runs as root, and the same tag has pointed to different builds, so nobody is sure what is running. Large images built as root with mutable tags are slow to deploy, hard to trace and easy to exploit.

## Components

| Component | Role in this view |
|---|---|
| Multi-stage Dockerfile | build with the JDK, ship only the runtime + jar |
| Image layers | read-only, addressed by a SHA-256 digest |
| Registry | scan on push, signed, SBOM, immutable tags |
| Runtime stack | dockerd → containerd → runc |
| Containers | own PID, network, filesystem · one shared kernel |

## Numbered flow

1. A multi-stage Dockerfile compiles with the full JDK in stage 1 and copies only the jar into a small runtime image.
2. BuildKit builds stages in parallel and reuses the layer cache.
3. The image is a stack of read-only layers addressed by a SHA-256 digest: Alpine base (7 MB), Java runtime (180 MB), user and entrypoint, app.jar (12 MB).
4. docker push sends only new layers, usually just the app layer.
5. The registry stores payments/api:1.8.3 and its digest, scans on push, holds the signature and SBOM, keeps tags immutable and prunes untagged images after 30 days.
6. On a host, docker run pulls by digest; dockerd passes the request to containerd, which uses runc to create namespaces and cgroups and start the process.
7. Each container gets its own PID, network and filesystem view, but all share one Linux kernel.

## Failure symptom and next observation

- **Failure symptom:** The running container behaves differently from the tested one.
- **Next diagnostic observation:** Compare the running container's image digest with the release manifest's digest (view 15).

Failure scenario: A base image is updated upstream with a breaking change to a C library. Because the Dockerfile uses a floating tag, the next build behaves differently with no code change. Pinning the base image by digest and updating it through a PR avoids surprise changes.

Diagnostic order:

1. Use docker history or dive to see which layer is large.
2. Compare the running container's image digest with the expected release.
3. Check the registry scan report for the digest.
4. Inspect the container's user, capabilities and mounts with docker inspect.

## Proposed validation

Proposed: a CI step that checks image size, user and scan result. Not built; sizes and versions are illustrative.

## Rollback condition

If the image digest is not in the release manifest, replace it with the last manifest-listed digest.

## Design trade-off

Distroless or Alpine images reduce size and attack surface, but have no shell for debugging. The design uses ephemeral debug containers instead of adding tools to the production image.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | CI fails the build if the image runs as root, has a critical CVE, or is larger than the agreed size budget. |
| **Consultant:** impact, cost or continuity | Large images built as root with mutable tags are slow to deploy, hard to trace and easy to exploit. Faster deploys and fewer vulnerabilities from smaller, signed images. |
| **Architect:** alternative and deciding constraint | Current decision: Multi-stage builds on small base images, push only new layers, deploy by digest, and sign and scan every image in the registry. Alternative: Distroless or minimal base images. Smaller attack surface, harder debugging. Whether the team needs a shell in the container during incidents decides. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between an image and a container?
2. Why deploy by digest instead of by tag?
3. What does a multi-stage build save?
4. What do namespaces and cgroups each do?
5. How is a container different from a virtual machine?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. Earlier reference view; values are illustrative. A diagram is a design request, never evidence of a deployment.</sub>
