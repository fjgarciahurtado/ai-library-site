---
title: "Longitudinal simulations for evaluating AI health agents"
url: https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/
archived:
type: article
author: Google
date_published: 2026-12-07
date_added: 2026-12-08
tags: [google, evals, agents, memory]
topics: [practices/evals]
---

## Summary

Google engineers describe how they test Google Health Coach over simulated weeks and
months rather than single turns. The production agent runs unchanged except for a
virtual clock and an isolated test database, an LLM plays a user whose state is tracked
in code, and an agentic judge grades replies against written product guides. No code is
released and no scores are given.

## Key points

- **Virtual clock:** time jumps to the next event, so "a full week of interactions plays
  out in a few minutes". A snapshot after every step lets a bad reply be replayed from
  just before it instead of rerunning the whole run.
- **Simulated users:** an LLM persona whose physical and mental state is modelled in
  code (from sports-science and psychology research) and summarised to it daily; team
  members add life events in plain English, which become timeline entries.
- **Judge:** runs as an agent skill in Antigravity, never reads product code, grades each
  reply only against data available at that moment, and must cite the exact message and
  tool call for every finding. Grading follows per-job Markdown guides with "User
  expectations", "Common pitfalls", and "Required context". A separate pass checks the
  simulated user stayed consistent.
- **What it catches:** replies that claim an action without the tool call ("I've scaled
  your plan back…" with no plan update), forgotten early details, and a bad week
  remembered as permanent.
- **Limits stated:** simulated users "aren't real people" and personas occasionally
  contradict themselves.

## Why it matters

A concrete, reusable design for evaluating long-running, stateful agents: swap only the
clock and the data store, grade against written guidelines, and require evidence for
each finding. It addresses part of the open question on multi-week agent evaluation.
