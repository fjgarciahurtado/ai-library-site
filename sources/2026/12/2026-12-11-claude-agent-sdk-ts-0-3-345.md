---
title: "Claude Agent SDK (TypeScript) v0.3.345"
url: https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.345
archived:
type: release
author: Anthropic
date_published: 2026-12-10
date_added: 2026-12-11
tags: [anthropic, sdk, agents, security]
topics: [frameworks/landscape]
---

## Summary

This TypeScript Agent SDK release adds a new way to pass settings to Claude Code and a
conformance test kit for custom session stores. It also deprecates some old behaviour
and changes one sandbox rule. The Python SDK's 0.2.191 the same day has no release notes.

## Key points

- `settingsDelivery: 'initialize'` sends inline `settings` and `sandbox` to Claude Code
  after it starts instead of on its command line (needs Claude Code 2.1.327+). Leaving it
  unset is deprecated; a future release will default to `'initialize'`, so set it now.
- New alpha export `@anthropic-ai/claude-agent-sdk/testing` with
  `runSessionStoreConformance`, for testing your own `SessionStore` adapter.
- Hook inputs (`BaseHookInput`) now include `model` and `context_window`. New `Settings`
  fields: `permissions.webFetchAllowRulesSkipAsk` and
  `sandbox.allowManagedExcludedCommandsOnly`.
- Deprecated: passing `assistant` or `compact_boundary` messages into `query()` prompt
  streams or `streamInput()`; use `resume` instead.
- Behaviour change: in inline settings, an `allowRead` nested inside `denyRead` no longer
  applies; list the path in the option's own `allowRead`.
- Install: `npm install @anthropic-ai/claude-agent-sdk@0.3.345`.

## Why it matters

Apps that embed Claude Code should set `settingsDelivery` before the default flips.
Hooks can now adapt to the model and context window in use.
