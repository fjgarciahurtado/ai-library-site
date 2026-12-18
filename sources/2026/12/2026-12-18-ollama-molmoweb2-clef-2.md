---
title: "Ollama 0.40.23 and 0.40.24: MolmoWeb2 browser agents, Clef 2, Nemotron 3.5 Decision"
url: https://github.com/ollama/ollama/releases/tag/v0.40.24-rc2
archived:
type: release
author: Ollama
date_published: 2026-12-18
date_added: 2026-12-18
tags: [open-source, deployment, computer-use, tool-use]
topics: [models/open-weight, agents/tool-use]
---

## Summary

Two Ollama releases on 2026-12-17 and 2026-12-18 add several local models: Ai2's
MolmoWeb2 browser-action models, Cloudflare's Clef 2, NVIDIA's Nemotron 3.5 Decision 8B,
and the small d3.1-nano. 0.40.24 is tagged `v0.40.24-rc2` and marked pre-release on
GitHub. Release notes for 0.40.23 are at
<https://github.com/ollama/ollama/releases/tag/v0.40.23>.

## Key points

- **MolmoWeb2 (0.40.24):** browser agents in 2B, 4B, 9B, and 27B sizes, for example
  `ollama pull molmoweb2:9b`. They drive Chrome through Ai2's Chrome extension: a local,
  open alternative to hosted browser agents.
- **Nemotron 3.5 Decision 8B (0.40.23):** `nemotron-3.5-decision` (7.2 GB), a classifier
  model with an `--ask` option, e.g.
  `ollama run nemotron-3.5-decision "Our checkout is down." --ask "Is this urgent?"`.
- **d3.1-nano (0.40.23):** 2.2B parameters (2.6 GB) with `--choice` and `--format json`
  for constrained answers.
- **Clef 2 (Cloudflare):** default tag 35 GB; Apple silicon in 0.40.23, Windows and Linux
  in 0.40.24.
- **Other:** `ollama launch pi` sets up the Pi agent through the Ollama plugin, more
  reliable tool calling through the OpenAI-compatible API, faster Qwen4 and Qwen 3.5/3.6
  on Apple silicon.

## Why it matters

Local browser-use models in small sizes make computer-use experiments possible without a
cloud API, and small decision models give cheap local classification for agent routing.
