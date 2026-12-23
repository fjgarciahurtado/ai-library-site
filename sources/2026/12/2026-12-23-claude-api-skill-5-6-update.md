---
title: "anthropics/skills: claude-api skill updated for Opus and Sonnet 5.6 (#2448)"
url: https://github.com/anthropics/skills/commit/719bc4d770751e89b8937629f83a2f87bcdef070
archived:
type: repo
author: Anthropic
date_published: 2026-12-22
date_added: 2026-12-23
tags: [anthropic, skills, sdk]
topics: [tooling/skills, models/claude]
---

## Summary

Anthropic's official `claude-api` skill was rewritten on 2026-12-22 to target the 5.6
models. It now defaults to Claude Opus 5.6, treats Sonnet 5.6 as the current Sonnet, and
adds guides for several SDKs and platform features it did not cover before.

## Key points

- **Defaults:** Opus 5.6 is the default model in the skill's examples; Sonnet 5.6 is the
  current Sonnet.
- **New coverage:** Rust SDK guides, C# Managed Agents, Ruby batches and Files API, async
  tools, user profiles, beta header migration, and the Terraform provider.
- **Updated:** SDK examples, platform availability, audits, and thinking-block guidance.
- Earlier corrections (escaped prices, tool loops, approval examples, eval retry rules)
  were re-applied so the rewrite did not undo them.
- **Install or update:** in Claude Code, `/plugin marketplace add anthropics/skills`, then
  install the plugin that contains `claude-api`; if you already have it, update the
  marketplace (`/plugin marketplace update`) to pull the new version. The skill also ships
  built into Claude Code, which picks up the change with its own updates.
- **Good for:** writing or migrating code against the Claude API so the agent uses current
  model IDs, beta headers, and SDK idioms instead of stale ones from training data.

## Why it matters

After a model launch, coding agents tend to write code for the previous models. Keeping
this skill current is the cheapest way to get 5.6-aware API code (for example, handling
`schema_enforcement_failed`).
