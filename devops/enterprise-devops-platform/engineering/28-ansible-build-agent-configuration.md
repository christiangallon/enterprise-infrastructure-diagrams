# 28 · Ansible Build Agent Configuration

**Status:** Proposed design · **Category:** Engineering · **Project:** 02 · Enterprise DevOps Engineering Platform · [Back to the index](../README.md)

> **Question this view answers:** Does running the playbook a second time change nothing?

[![Ansible Build Agent Configuration](28-ansible-build-agent-configuration.png)](28-ansible-build-agent-configuration.png)

Files: [editable source](28-ansible-build-agent-configuration.drawio) · [SVG](28-ansible-build-agent-configuration.svg) · [PNG](28-ansible-build-agent-configuration.png) · [LinkedIn 1080 × 1350](../linkedin/28-ansible-build-agent-configuration-linkedin.png)

## Business impact

Build agents configured by hand drift apart, so a build passes on one agent and fails on another (one cause of DEV-001).

## Components

| Component | Role in this view |
|---|---|
| Inventory | disposable agents (fictional) |
| --check --diff | preview changes |
| Configuration tasks | packages, docker, agent user |
| Second run | changed=0 expected |
| Agent ready | registered with Jenkins |
| changed > 0 again | task not idempotent |
| Fix the task | use state, not shell |

## Numbered flow

1. The inventory lists disposable Linux build agents (fictional hosts).
2. Check mode with diff previews changes without applying them.
3. Tasks install packages, Docker and the agent user.
4. A second run must report changed=0.
5. The agent registers with Jenkins.
6. A task that reports changes every time is not idempotent; fix it to declare state instead of running a shell command.

## Failure symptom and next observation

- **Failure symptom:** Builds pass on one agent and fail on another with the same commit.
- **Next diagnostic observation:** Run the playbook in check mode against both agents and compare the reported differences.

## Proposed validation

Proposed: run the playbook twice against a disposable agent and confirm the second run reports no changes. Not run; no hosts exist.

## Rollback condition

If a playbook change breaks agents, replace them from the previous playbook version; agents are disposable.

## Design trade-off

Disposable agents rebuilt from a playbook take longer to start than long-lived ones but never drift.

## Related tickets

No ticket in the cross-reference maps to this view.

## Three perspectives

| Perspective | Focus |
|---|---|
| **Engineer:** observable check | Observable check: changed count on the second run and check-mode diff between agents. |
| **Consultant:** impact, cost or continuity | Consistent agents remove a class of 'works on one machine' build failures. |
| **Architect:** alternative and deciding constraint | An alternative is baking agent images (for example container agents) instead of configuring hosts. Faster start, no drift, but needs an image pipeline. Agent count and startup time decide. |

<details>
<summary>Five interview questions</summary>

1. What does --check --diff show?
2. Why should the second run report zero changes?
3. Why prefer declarative modules over shell tasks?
4. When would you bake images instead of running Ansible?
5. How do disposable agents help security?

</details>

<sub>Christian Gallon · Czar Financial Technologies (fictional) · Proposed design · Fictional fintech case study. A diagram is a design request, never evidence of a deployment.</sub>
