# 03 · Docker Container Architecture

**Status:** Proposed design · **Category:** Engineering · **Set:** Enterprise DevOps Platform · [Back to the set](../README.md)

[![Docker Container Architecture](03-docker-container-architecture.png)](03-docker-container-architecture.png)

Files: [editable source](03-docker-container-architecture.drawio) · [SVG](03-docker-container-architecture.svg) · [PNG](03-docker-container-architecture.png) · [LinkedIn 4:5 version](../linkedin/03-docker-container-architecture-linkedin.png)

| At a glance | |
|---|---|
| **Engineering check** | CI fails the build if the image runs as root, has a critical CVE, or is larger than the agreed size budget. |
| **Business consequence** | Large images built as root with mutable tags are slow to deploy, hard to trace and easy to exploit. |
| **Architectural decision** | Multi-stage builds on small base images, push only new layers, deploy by digest, and sign and scan every image in the registry. |

## Business problem

The payments/api image is large, runs as root, and the same tag has pointed to different builds, so nobody is sure what is running.

## Walkthrough

1. A multi-stage Dockerfile compiles with the full JDK in stage 1 and copies only the jar into a small runtime image.
2. BuildKit builds stages in parallel and reuses the layer cache.
3. The image is a stack of read-only layers addressed by a SHA-256 digest: Alpine base (7 MB), Java runtime (180 MB), user and entrypoint, app.jar (12 MB).
4. docker push sends only new layers, usually just the app layer.
5. The registry stores payments/api:1.8.3 and its digest, scans on push, holds the signature and SBOM, keeps tags immutable and prunes untagged images after 30 days.
6. On a host, docker run pulls by digest; dockerd passes the request to containerd, which uses runc to create namespaces and cgroups and start the process.
7. Each container gets its own PID, network and filesystem view, but all share one Linux kernel.

## Design trade-off

Distroless or Alpine images reduce size and attack surface, but have no shell for debugging. The design uses ephemeral debug containers instead of adding tools to the production image.

## Realistic failure

A base image is updated upstream with a breaking change to a C library. Because the Dockerfile uses a floating tag, the next build behaves differently with no code change. Pinning the base image by digest and updating it through a PR avoids surprise changes.

## Troubleshooting steps

1. Use docker history or dive to see which layer is large.
2. Compare the running container's image digest with the expected release.
3. Check the registry scan report for the digest.
4. Inspect the container's user, capabilities and mounts with docker inspect.

## Proposed validation check

Proposed: a CI step that checks image size, user and scan result. Not built; sizes and versions are illustrative.

## Three perspectives

| Role | What they look at |
|---|---|
| **Engineer** | Dockerfile layering, cache use, runtime stack and security settings. |
| **Consultant** | Faster deploys and fewer vulnerabilities from smaller, signed images. |
| **Architect** | Registry policy, image provenance and how containers fit with Kubernetes later. |

<details>
<summary>Five interview questions</summary>

1. What is the difference between an image and a container?
2. Why deploy by digest instead of by tag?
3. What does a multi-stage build save?
4. What do namespaces and cgroups each do?
5. How is a container different from a virtual machine?

</details>

<sub>Christian Gallon · Proposed design · example service payments/api · versions, thresholds and timings are illustrative. Nothing shown here has been deployed or measured.</sub>
