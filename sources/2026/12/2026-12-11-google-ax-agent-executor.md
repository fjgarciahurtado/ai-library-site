---
title: "Declare AI agent workloads once and run them from your laptop to Kubernetes with AX"
url: https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/
archived:
type: article
author: Google (Ivan Nardini, Drake Williams)
date_published: 2026-12-10
date_added: 2026-12-11
tags: [google, agents, deployment, security, open-source]
topics: [agents/agent-patterns, practices/security]
---

## Summary

Google released AX (Agent Executor), an open-source control plane for running agent
tasks in sandboxes. You declare a task in YAML and apply it with a `kubectl`-style CLI,
first on a local cluster and then unchanged on Kubernetes such as GKE. It is built on
Agent Substrate. Version 0.4.0 is a developer preview with no SLA (repo:
<https://github.com/google/ax>).

## Key points

- Resources: **Workspace** (starting files, snapshotted), **Gateway** (allowed outbound
  hosts; injects credentials outside the sandbox so the agent never sees them),
  **Task** (image, workspace, gateway, goal), and **Secret** (labelled
  `ax.io/credential=true`).
- Local install (quickstart, v0.4.0): needs a rootful container engine on Linux kernel
  6.8+, about 4 CPUs and 8 GB free RAM, and a paid-tier Gemini API key. Install with the
  script from the GitHub releases page (`.../releases/latest/download/install.sh`), add
  `~/.ax/bin` to PATH, then `ax local start` (about 3 minutes).
- Run a task: `ax apply -f workspace.yaml`, `ax apply -f gateway.yaml`,
  `ax apply -f task-agent.yaml`, `ax resume task fix-test`; read the output with
  `ax ssh fix-test -- cat /workspace/.ax/result`; clean up with `ax local delete`.
- Move to a cluster: `ax install --context ...` (admin), create the Secret there, then
  `ax promote task fix-test --to "$CLUSTER_CONTEXT"`. Google says its GKE demo cluster
  cost under $1 an hour at us-central1 list prices (December 2026).
- APIs and commands may change before 1.0.

## Why it matters

It packages the sandbox-plus-egress-gateway pattern for agents as declarative
infrastructure, with credentials kept out of the agent's reach. It is useful for teams
that want to run coding agents unattended on their own clusters rather than in a
vendor's cloud.
