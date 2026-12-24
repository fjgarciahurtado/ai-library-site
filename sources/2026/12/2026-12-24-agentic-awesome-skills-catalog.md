---
title: "Agentic Awesome Skills: catalog of 3,900+ skills with a gh skill installer"
url: https://github.com/sickn33/agentic-awesome-skills
archived:
type: repo
author: sickn33
date_published: 2026-12-21
date_added: 2026-12-24
tags: [skills, coding-agents, open-source, mcp]
topics: [tooling/skills]
---

## Summary

A large curated collection of `SKILL.md` packs (3,925+ at v23.2.0) for Claude Code,
Codex, Cursor, Gemini CLI, and other agents, grouped into job-based "packs" (web app,
security, DevOps, QA, and more). It also ships AAS Core, a read-only MCP server for
searching the catalog. It gained about 3,100 stars in the week to 2026-12-24 (about
54,700 total) and reports reaching GitHub Trending #1 on 2026-12-21; the date above is
that milestone, not the repo's creation.

## Key points

- **Try it:** preview a skill before installing, then install one pinned to a release,
  using GitHub CLI's `gh skill` command:
  `gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.2.0`
  then
  `gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent claude-code --scope user --pin v23.2.0`.
- `--agent` accepts `claude-code`, `codex`, `cursor`, `gemini-cli`, `github-copilot`,
  `opencode`, `kiro-cli`, Antigravity, and others; `--dir` installs anywhere.
- Best used as a search index to pick a few skills, not a bulk install: quality varies
  widely across thousands of skills.
- Licences: MIT for original code, CC BY 4.0 for original writing; imported skills keep
  their own licences (including some AGPL-3.0), so check before reusing them at work.
- The repo has a validation step, a security policy, and an attribution ledger. It also
  carries sponsor and hosted-service links. The `npm` package for AAS Core is
  permanently disabled.

## Why it matters

Pinning with `gh skill install --pin` makes third-party skills reproducible and easier
to audit, which suits the library's advice to review skills before installing them
(see SkillBlock). The size of the catalog is mostly a discovery aid; there is no
independent quality rating.
