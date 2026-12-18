---
title: "Beyond the chat window: Calling Gemini Enterprise agents with A2A"
url: https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/
archived:
type: article
author: Google
date_published: 2026-12-17
date_added: 2026-12-18
tags: [google, multi-agent, agents]
topics: [frameworks/landscape]
---

## Summary

Gemini Enterprise now exposes a managed A2A proxy (A2A 0.3.0, HTTP+JSON) for agents
registered in it, including ADK, A2A, Dialogflow, and Workflow Builder agents. Other
systems can call those agents over A2A without anyone hosting an A2A server.

## Key points

- **Endpoints:** `POST .../v1/message:send`, `POST .../v1/message:stream`, and
  `GET .../v1/card` for the agent card (the card needs admin or owner rights).
- **Auth:** callers need the Discovery Engine User role and an `X-Goog-User-Project`
  header. Restricted agents that are not shared with the caller return HTTP 403.
- **Limit:** when an agent pauses mid-turn it returns a task object, which the simple
  stateless send/stream pattern in the post does not handle.
- **Good for:** calling agents built in Gemini Enterprise from your own code, other agent
  frameworks, or other A2A clients.

## Why it matters

A managed A2A endpoint removes the main chore of A2A (running and securing a server),
which makes cross-framework agent calls practical inside Google Cloud.
