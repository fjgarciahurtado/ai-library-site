---
title: "Microsoft Agent Framework python-1.28.0"
url: https://github.com/microsoft/agent-framework/releases/tag/python-1.28.0
archived:
type: release
author: Microsoft
date_published: 2026-12-15
date_added: 2026-12-16
tags: [frameworks, multi-agent, sdk, other-provider]
topics: [frameworks/landscape]
---

## Summary

Microsoft Agent Framework for Python 1.28.0 (2026-12-15) adds an optional package that
serves agents and workflows over A2A. It keeps native web-search and file-search history
when replaying OpenAI Responses calls. It splits Foundry hosting into shared
infrastructure and protocol-specific hosts, which breaks existing imports.

## Key points

- **A2A hosting:** the new optional `agent-framework-foundry-hosting-a2a` package serves
  agents and workflows over the A2A protocol. `FoundryToolbox` no longer needs a protocol
  host installed.
- **OpenAI Responses:** `agent-framework-openai` keeps native file-search and web-search
  history for replay. Stateless replay now raises an error when search history has no
  encrypted reasoning, instead of silently dropping the call.
- **Breaking:** Foundry hosting imports move to `agent_framework.foundry`. The release
  links a hosting migration guide.
- **Other:** less work when loading and saving session history on tool turns. Supports
  redis-py up to (not including) 8.2.1.
- Upgrade: `pip install -U agent-framework==1.28.0` (plus the A2A package if needed).

## Why it matters

Serving agents over A2A becomes an optional install for Microsoft's framework. The
breaking import change matters for anyone on the Foundry hosting release candidate.
