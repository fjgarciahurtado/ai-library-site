---
title: "drawio-design: agent skill for editable draw.io diagrams"
url: https://github.com/MitchStares/drawio-design
archived:
type: repo
author: Mitch Stares
date_published: 2026-11-29
date_added: 2026-12-04
tags: [skills, plugins, coding-agents]
topics: [tooling/skills]
---

## Summary

drawio-design is an agent skill that makes native, editable draw.io (`.drawio`) diagrams
instead of images or HTML. It is an MIT-licensed port of Cathryn Lavery's diagram-design
skill (already in the library), with 52 diagram types, brand profiles, a checker script,
and export to PNG, SVG, or PDF. It appeared in the GitHub trends list (about 180 stars
in five days); the repo is very new (7 commits, 2026-11-28 to 2026-11-29, one author)
but has CI and a credited upstream.

## Key points

- **Install:**
  - Any agent with the skills CLI: `npx skills add MitchStares/drawio-design`.
  - Claude Code: `/plugin install drawio-design --marketplace MitchStares/drawio-design`.
  - Codex: `codex plugin marketplace add MitchStares/drawio-design`.
  - Gemini CLI: `gemini extensions install https://github.com/MitchStares/drawio-design`.
  - claude.ai and Claude desktop: upload the skill as a zip.
- **Requirements:** Python 3.10+; for PNG/SVG/PDF export, the draw.io desktop app (its
  CLI) and three fonts.
- **Good for:** architecture, flow, and sequence diagrams you or colleagues will keep
  editing in draw.io or diagrams.net (including Confluence and VS Code draw.io plugins).
- **Quality check:** `check_drawio.py` validates the generated file before export.
- Install commands were taken from the README and not run.

## Why it matters

Most diagram skills output images or HTML that cannot be edited afterwards. A `.drawio`
file fits teams that already keep diagrams in draw.io.
