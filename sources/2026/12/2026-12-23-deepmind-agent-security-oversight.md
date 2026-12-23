---
title: "Bringing real-time security oversight to AI agents"
url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
archived:
type: article
author: Google DeepMind
date_published: 2026-12-21
date_added: 2026-12-23
tags: [google, security, agents, coding-agents]
topics: [practices/security]
---

## Summary

Google DeepMind describes a built-in security oversight agent that checks another agent's
actions before they run, and gives an early assessment. It is rolling out first in
Antigravity's Auto mode and in code execution in the Gemini app. The post is dated
2026-12-21 (the RSS feed says 2026-12-22). These notes come from the feed summary, as
reported by a fetch on 2026-12-23; the figures are DeepMind's own.

## Key points

- A separate oversight agent reviews each proposed action in real time and can block it.
- Against an open-source attack framework, DeepMind reports 4x fewer successful attacks
  than a purely AI-based monitor.
- In Gray Swan prompt-injection evaluations, on an agent using Gemini 3.8 Flash, nearly 3x
  fewer successful injections.
- In live internal workflows, about 99% of actions pass without interruption.
- **Where you get it:** automatically in Antigravity Auto mode and Gemini app code
  execution; there is no separate switch described.

## Why it matters

It is the Google counterpart to classifier-based auto modes in other coding agents:
autonomy with a second model guarding actions. The 99% pass rate is the figure that
decides whether such a guard is tolerable day to day.
