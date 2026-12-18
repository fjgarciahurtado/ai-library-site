---
title: "Clipy: screen recordings that coding agents can read"
url: https://github.com/clipy-recorder/clipy
archived:
type: repo
author: Clipy
date_published: 2026-12-18
date_added: 2026-12-18
tags: [plugins, coding-agents, multimodal, open-source]
topics: [tooling/coding-agents]
---

## Summary

Clipy is an Apache-2.0 screen recorder that saves a recording as an "AREC" bundle
(`recording.arec`: transcript, key moments, and screenshots) that coding agents can read.
A Claude Code plugin adds a `/watch` command that does the same for YouTube, Loom, X, and
local video files. The repo is active (about 1,000 commits, 4,000 stars, up about 1,700
in the week to 2026-12-18); `date_published` is the date it was checked.

## Key points

- **Install in Claude Code:** `/plugin marketplace add clipy-recorder/clipy`, then
  `/plugin install watch@clipy`. For recording, run `npx @clipy/cli@latest setup claude`.
- **Other agents:** `npm i -g @clipy/cli`, then `clipy agents install codex` (or
  `cursor`, `claude`).
- **Local recording:** `clipy record --local --mic --max 120` records the screen and
  microphone for up to 120 seconds without the hosted service.
- **Good for:** showing an agent a bug or a UI flow by recording it and talking, instead
  of writing a long description; or having it watch a tutorial video.
- **Caveats:** the README pushes the hosted app and Chrome extension, desktop downloads
  come from clipy.online rather than GitHub Releases, and the local mode makes one
  request to clipy.online. The fork count is higher than the star count, which could not
  be explained. Prefer the CLI and local mode.

## Why it matters

Video is becoming an input to coding agents; Clipy packages a recording into text and
frames that any agent can read, without a multimodal video API.
