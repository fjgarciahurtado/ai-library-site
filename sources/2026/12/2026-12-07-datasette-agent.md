---
title: "Datasette Agent: an AI assistant for analysing data in SQLite"
url: https://github.com/datasette/datasette-agent
archived:
type: repo
author: Simon Willison (Datasette)
date_published: 2026-12-05
date_added: 2026-12-07
tags: [agents, tool-use, open-source]
topics: [agents/tool-use]
---

## Summary

Datasette Agent is a Datasette plugin that adds a chat assistant for exploring and
analysing SQLite databases, using any tool-calling model reachable through the `llm`
library. Simon Willison introduced it in a video post on 2026-12-05
([post](https://simonwillison.net/2026/Dec/5/datasette-agent/)); the latest release is
0.7a1 (alpha, 2026-11-24). Apache-2.0.

## Key points

- **Install:** `datasette install datasette-agent` (Python 3.11+, `datasette>=1.0a44`;
  pulls in `datasette-llm`). Set a default model in `datasette.yml` under
  `plugins: datasette-llm: default_model: …`, store a key with
  `datasette llm keys set openai` (datasette-llm 0.2a0, 2026-12-05), then open
  `/-/agent`. A CLI also works:
  `datasette agent chat mydata.db -m <model> -p "List all tables"`.
- **Tools:** list and describe databases and tables, read-only `sql_query` with named
  parameters, `execute_write_sql` and `save_query` (both need approval in the chat),
  `show_in_panel`, and background agents (`/-/agent/background`).
- **Extensible:** other plugins add tools through the `register_agent_tools` hook;
  charts come from a separate example plugin, `datasette-agent-charts` (Observable Plot).
- **Permissions:** `datasette-agent` and `datasette-agent-background`.
- **Try first:** a hosted preview at <https://agent.datasette.io/> (GitHub sign-in).

## Why it matters

A small, readable example of a data-analysis agent with sensible tool design: read-only
SQL by default, explicit approval for writes, and a plugin hook for adding tools. Useful
for asking questions of local SQLite data without writing SQL by hand.
