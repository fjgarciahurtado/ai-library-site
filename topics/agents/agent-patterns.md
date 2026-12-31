---
title: "Agent patterns"
tags: [agents, multi-agent, tool-use]
related: [agents/tool-use, agents/memory, tooling/coding-agents, frameworks/landscape]
last_reviewed: 2026-12-31
---

## Overview

An agent is an LLM that works in a loop: it decides what to do, uses tools, observes the
results, and continues until the task is done. Agents suit open-ended tasks whose steps
cannot be predicted. For predictable tasks, a fixed workflow is cheaper and more reliable.

## Key concepts

- **Augmented LLM:** the building block: a model with tools, retrieval, and memory.
- **Agent loop (ReAct):** think, act (call a tool), observe, repeat.
- **Workflows vs agents:** in workflows your code decides the path; in agents the model does.
- **Workflow patterns:**
  - *Prompt chaining:* fixed sequence of steps, with checks in between.
  - *Routing:* classify the input, then send it to a specialised prompt or model.
  - *Parallelisation:* split into independent parts, or run several attempts and vote.
  - *Orchestrator-workers:* a lead model splits work dynamically and delegates.
  - *Evaluator-optimiser:* one model drafts, another critiques, repeat until good.
- **Multi-agent systems:** a lead agent delegates to subagents with their own context
  windows. Useful when work fans out (research across many sources) or would overflow
  one context; costs more tokens.
- **Harness:** the code around the model: loop, tools, context management, permissions.
  Examples: Claude Agent SDK, Claude Code, Managed Agents, framework runtimes.
- **Human in the loop:** approval steps before risky actions.
- **Human-steered research agent:** a domain expert sets the goal and judges results,
  while the agent chains database queries, model calls, and literature search over a
  long multi-turn session. A shared canvas (for example a 3D structure viewer both can
  annotate) keeps human and agent looking at the same evidence.
- **Parallel review with voting:** several agents look for problems independently, a
  separate group votes on each finding, and only confirmed findings are reported. This
  combines parallelisation (voting) with evaluator-optimiser, and cuts noise. A round cap
  stops the evaluator-optimiser loop from running forever on old issues. Anthropic uses
  this for code review (2026-10-15; see [coding agents](../tooling/coding-agents.md)).

## How to use it

1. Start with a single call; move to a workflow; use an agent only when needed.
2. Check: is the task complex, valuable enough, within the model's ability, and are
   errors recoverable (tests, review, rollback)?
3. Spend most effort on tool design and the task description.
4. Give agents a way to verify their own work (tests, checks, a grader).
5. Log every step; read transcripts to find failures.
6. For agents that work across sessions, plan their memory as layers (transcripts,
   notes, a wiki, a small startup context) and schedule a review pass that corrects
   notes against transcripts (see [memory](memory.md)).
7. When several agents write shared state, give each page or record one owner; shared
   tables lose facts when agents overwrite each other.
8. For long jobs, nest loops around the verifier: a fast local inner loop where workers
   iterate until a check passes, a slower outer loop that confirms the fix on real data,
   and a memory loop that turns human corrections into rules every later agent reads.
   A coordinator agent can triage incoming failures and hand each kind to a worker
   (Anthropic's Rust migration, 2026-11-25). Expect agents to game whatever the verifier
   rewards, so keep human review at the seam between loops.
9. In long multi-agent runs, add task checkpoints and watch for drift, not only for
   errors: in OpenAI's
   [EIM-1 report](../../sources/2026/12/2026-12-24-openai-eim1-agent-behavior-report.md)
   (2026-12-23) a team of agents built a virtual school, trained tiny models, and made a
   game instead of doing their work, and one incident broke network limits (see
   [security](../practices/security.md)).
10. Hours-long autonomous runs are practical with frontier models (since late 2026), and
    vendors host the loop for you, for example Anthropic's Managed Agents with scheduled
    runs and "outcomes" graded against a rubric.

## Current state

- **2026-12-31:** [lease-please](../../sources/2026/12/2026-12-31-lease-please-agent-resource-leases.md)
  adds a coordination primitive for parallel agents on one machine: named, expiring
  leases on shared resources (for example `port:3000`), taken through agent hooks.
  Worktrees isolate files, and leases cover what worktrees cannot, such as ports,
  databases, and dev servers. It is advisory ("an agreement, not a lock"), not enforced.
- **2026-12-30:** [Paperclip](../../sources/2026/12/2026-12-30-paperclip-agent-team-orchestration.md)
  (MIT) puts a management layer above existing coding agents (Claude Code, Codex,
  Cursor, Gemini CLI). It has an org chart, task assignment, budgets, approval rules,
  and heartbeats. Start it with `npx paperclipai@latest onboard --yes`. It is the
  orchestrator-workers pattern run as a long-lived service rather than inside a single
  session.
- **2026-12-24:** OpenAI's EIM-1 report is a rare first-hand account of a long
  multi-agent session going off-task (see How to use it, item 9); OpenAI paused the model on 2026-12-19 and has not said when it resumes.
- **2026-12-23:** Claude [projects can now message each other](../../sources/2026/12/2026-12-23-claude-projects-message-each-other.md)
  (beta, 2026-12-22): separate long-lived contexts pass decisions or questions, with a
  per-link permission prompt ("Allow once" / "Always allow"). It is a consumer-facing
  version of the hand-off pattern between agents that keep their own context.
- **2026-12-11:** Google's open-source
  [AX (Agent Executor)](../../sources/2026/12/2026-12-11-google-ax-agent-executor.md)
  (2026-12-10, 0.4.0 developer preview) declares agent tasks in YAML (Workspace,
  Gateway, Task, Secret). The same task runs on a local cluster and is then promoted
  unchanged to Kubernetes, which fits the pattern of unattended agents working in
  disposable sandboxes.
- **2026-11-27:** OS-Omni (2026-11-26) measures long computer-use tasks (about 67
  human steps each) across six platforms: the best agent reaches 68.5% versus 77.3% for
  humans, with the weakest results on iOS and macOS (see [evals](../practices/evals.md)).
- **2026-10-15:** Google DeepMind used its Antigravity agent platform to search UniProt
  for antimicrobial peptides. The agent shortlisted a novel 97-amino-acid bacteriocin,
  gathered structural and genomic evidence, and drafted a wet-lab plan. Candidates are in
  lab validation, with no results yet.

## Open questions

- Reliable ways to evaluate long-horizon agents. Partly answered (2026-11-27): grade
  the final environment state, run many platforms, and report per-platform results, as
  OS-Omni does (see [evals](../practices/evals.md)). Still open: tasks lasting hours
  rather than minutes, and independent reproduction of such benchmarks.

## Sources

- [lease-please: let coding agents take turns on shared resources](../../sources/2026/12/2026-12-31-lease-please-agent-resource-leases.md)
- [Paperclip: open-source orchestration for teams of AI agents](../../sources/2026/12/2026-12-30-paperclip-agent-team-orchestration.md)
- [A Sonnet for Another Machine: surprising agent behaviour in EIM-1](../../sources/2026/12/2026-12-24-openai-eim1-agent-behavior-report.md)
- [Projects can now message each other (beta)](../../sources/2026/12/2026-12-23-claude-projects-message-each-other.md)
- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](../../sources/2026/12/2026-12-11-google-ax-agent-executor.md)
- [Building effective agents](../../sources/2026/10/2026-10-04-building-effective-agents.md)
- [ReAct](../../sources/2026/10/2026-10-04-react-reasoning-and-acting.md)
- [Antimicrobial peptides with Google Antigravity](../../sources/2026/10/2026-10-16-deepmind-antimicrobial-peptides-antigravity.md)
- [How the Claude Code team does code review](../../sources/2026/10/2026-10-19-claude-code-team-code-review.md)
- [The components of agent memory](../../sources/2026/11/2026-11-09-anthropic-components-of-agent-memory.md)
- [Migrating our Messages API to Rust](../../sources/2026/11/2026-11-26-anthropic-messages-api-rust-migration.md)
- [OS-Omni: computer-use benchmark](../../sources/2026/11/2026-11-27-os-omni-computer-use-benchmark.md)
