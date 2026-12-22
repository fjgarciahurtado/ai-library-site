---
title: "OpenAI Agents SDK (Python) v0.29.0"
url: https://github.com/openai/openai-agents-python/releases/tag/v0.29.0
archived:
type: release
author: OpenAI
date_published: 2026-12-21
date_added: 2026-12-22
tags: [frameworks, agents, openai, sdk, multi-agent]
topics: [frameworks/landscape]
---

## Summary

Version 0.29.0 (2026-12-21) of OpenAI's Agents SDK adds an A2A server-side executor,
so an Agents SDK agent can be exposed to other frameworks over A2A, one release after
0.28.0 added the A2A client. It also adds cooperative cancellation and realtime
transport hooks.

## Key points

- **A2A executor:** `pip install "openai-agents[a2a]"`, then wrap an agent with
  `A2AExecutor(agent)` from `agents.extensions.a2a` and pass it to the official A2A
  request handler. Subscribers get task status and complete artifacts, but no token
  streaming.
- **Cancellation:** non-streaming `Runner` tasks support cooperative cancellation.
- **Realtime:** custom models can mark callbacks with `blocking_delivery()` and call
  `mark_session_update_unsent(event)` when an update never left the transport.
- **Upgrade caveat:** some saved runs now need RunState schema 1.28, so move workers to
  0.29.0 before sharing checkpoints across versions.

## Why it matters

With client (0.28) and server (0.29) support, the stable Agents SDK can both call and
be called by agents built on other frameworks over A2A.
