---
title: "Ollama 0.40.26-rc1: native coding agent in `ollama run -x`"
url: https://github.com/ollama/ollama/releases/tag/v0.40.26-rc1
archived:
type: release
author: Ollama
date_published: 2026-12-24
date_added: 2026-12-24
tags: [coding-agents, cli, open-source, deployment, tool-use]
topics: [tooling/coding-agents, models/open-weight, frameworks/landscape]
---

## Summary

Ollama 0.40.26 (tagged `v0.40.26-rc1`, marked pre-release on GitHub on 2026-12-24) ships
an experimental agent runtime inside the Ollama CLI. With `-x`, `ollama run` becomes a
terminal coding agent that can read, edit, and write files and run shell commands with a
local or cloud model. The release notes only list PR titles, so the details below come
from [PR #20443](https://github.com/ollama/ollama/pull/20443) (merged 2026-12-22) and
PR #20819.

## Key points

- **Try it:** install the pre-release (or wait for the final 0.40.26), then from a
  project folder run `ollama run -x` to pick a model, or `ollama run -x gemma4` to start
  with one. `ollama -x` → "Chat with a model" also works. Plain `ollama run MODEL`
  keeps the normal chat.
- **Headless:** `-x` alone has tools off. Turn them on with a permission mode:
  `ollama run -x gemma4 --auto "fix the failing tests"` (a reviewer model checks
  actions that need approval) or `--yolo` (everything allowed; trusted environments
  only). Other `-x` flags: `--permission-mode`, `--review-model`, `--x-auto-verify`.
- **Permission modes:** Ask, Auto, and Full, cycled with Shift+Tab. Pick the reviewer
  with `/reviewer` or `--review-model`. Auto review uses the same local model if it has
  at least 128K context allocated; cloud models default to DeepSeek V4.1 Flash as
  reviewer.
- **Tools:** read, edit, write, shell, plus web search and fetch when signed in to
  Ollama. Switch models mid-chat with `/model`.
- **Chats:** `/save chat.json` saves the session as JSON in the current folder (no
  overwrite); the existing `/save` and `/load` keep working.
- The agent code lives in `agent/` and the PR says it can be used apart from the CLI.
- Also in this release: a rewritten Muse Glimmer tool-call parser and fixes for CUDA
  startup checks and Responses API streaming.

## Why it matters

Ollama now has a built-in, Claude-Code-style agent loop with an auto-mode reviewer, so a
fully local coding agent needs no third-party harness. It is a release candidate and
labelled experimental; expect flags to change before the final release.
