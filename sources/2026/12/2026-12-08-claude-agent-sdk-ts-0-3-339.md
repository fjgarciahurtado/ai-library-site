---
title: "Claude Agent SDK (TypeScript) v0.3.339"
url: https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.339
archived:
type: release
author: Anthropic
date_published: 2026-12-07
date_added: 2026-12-08
tags: [anthropic, sdk, agents]
topics: [frameworks/landscape]
---

## Summary

Version 0.3.339 of the TypeScript Claude Agent SDK (2026-12-07) matches Claude Code
2.1.339 and adds one option for apps that use auto mode with a person in the loop.

## Key points

- New `askWhenAutoModeCannotCheck` option: when auto mode's safety check is unavailable,
  actions are passed to your `canUseTool` callback instead of being refused. The release
  says to use it only when a person answers those calls.
- Removed the unused `ClaudeDesignInput` and `ClaudeDesignOutput` types.
- Bug fixes and parity with Claude Code 2.1.339.

## Why it matters

Pairs with the Claude Code warning that auto mode's built-in check is ending: SDK apps
with a human reviewer can fall back to asking instead of failing.
