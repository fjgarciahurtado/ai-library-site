---
title: "HyperFrames: write video as HTML, with agent skills and a Claude Code plugin"
url: https://github.com/heygen-com/hyperframes
archived:
type: repo
author: HeyGen
date_published: 2026-11-30
date_added: 2026-11-30
tags: [skills, plugins, cli, multimodal, open-source]
topics: [tooling/skills]
---

## Summary

HyperFrames is HeyGen's Apache-2.0 framework and CLI for describing a video as HTML,
with timing in data attributes, and rendering it to MP4 through headless Chrome and
FFmpeg. It ships agent skills and a Claude Code plugin, so a coding agent can build
explainers, product clips, and edits of your own footage as code. It is used in
production at HeyGen, releases almost daily, and reached v0.10.0 on 2026-11-30.

## Key points

- **Install the skills:** `npx skills add heygen-com/hyperframes` (pick "Core Skills"),
  or `npx hyperframes skills update` to skip the picker.
- **Claude Code plugin:** `claude plugin marketplace add heygen-com/hyperframes`, then
  `claude plugin install hyperframes@hyperframes`.
- **CLI:** `npx hyperframes init my-video`, then `npx hyperframes preview` and
  `npx hyperframes render` inside the project.
- **Needs** Node.js 22.19+ (a breaking change in v0.10.0) and FFmpeg. The open-source
  CLI needs no API key and renders locally.
- **Paid extras:** the Studio app's Pro plan ($25/month for 25,000 credits, as of
  2026-11-30) adds hosted AI video, voice, and music models; cloud rendering and sharing
  need `npx hyperframes auth login`. AWS Lambda rendering is supported.
- Pre-1.0 and changing fast: pin the CLI version in projects that must stay stable.
  Community skills live in a separate repo the project marks "review before use".

## Why it matters

Video as HTML plays to what coding agents already do well. It joins the
"code-driven media" pattern (diagrams, slides, illustrations generated as code) that
gives editable, reproducible output instead of one-off generated pixels.
