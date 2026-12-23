---
title: "Projects can now message each other (beta)"
url: https://claude.com/changelog/projects-can-message-each-other
archived:
type: release
author: Anthropic
date_published: 2026-12-22
date_added: 2026-12-23
tags: [anthropic, multi-agent, coding-agents]
topics: [tooling/coding-agents, agents/agent-patterns]
---

## Summary

Since 2026-12-22, Claude in one project can send a message to another of your projects,
for example to hand over a decision or ask a question, and the reply comes back into the
conversation that sent it. It is a beta on Pro, Max, and Ultra plans. The docs describe
the setting at claude.ai/code and in the desktop app.

## Key points

- **Enable:** the first time a project messages another, Claude asks for permission with
  "Allow once" or "Always allow". The docs list the setting as on by default (from a
  summary; not confirmed verbatim).
- **Turn off:** Project settings > General > **Let this project and other projects message
  each other**. Turning it off also clears that project's "Always allow" choices.
- **Good for:** keeping separate projects (say, a backend repo and a frontend repo, or a
  research project and a writing project) in sync without copying context by hand.
- **Limits:** no numeric limits stated; Anthropic says it may change during the beta.
  Team and Enterprise are not listed.
- Docs: <https://code.claude.com/docs/en/claude-projects#message-another-project>

## Why it matters

It is a lightweight, user-facing form of multi-agent messaging: separate long-lived
contexts that can ask each other questions, with a permission gate on each link.
