---
title: "Customize GitHub Copilot in the cloud with dotfiles"
url: https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
archived:
type: release
author: GitHub
date_published: 2026-12-17
date_added: 2026-12-18
tags: [coding-agents, skills, other-provider]
topics: [tooling/coding-agents, tooling/skills]
---

## Summary

GitHub now syncs personal Copilot customizations from a `.copilot` folder in the user's
dotfiles repository to Copilot cloud sessions on github.com and GitHub Mobile. Personal
skills, custom agents, and custom instructions then follow the user into cloud agent
runs, not only local editors.

## Key points

- **How to enable:** put skills, custom agents, and instructions in a `.copilot`
  directory in your dotfiles repo. Then open Copilot coding agent settings
  (<https://github.com/settings/copilot/coding_agent>), choose the dotfiles repo, and turn
  on "Sync your customizations to the cloud".
- **Availability (2026-12-17):** github.com and GitHub Enterprise Cloud now; GitHub
  Enterprise Server 3.25 later. No preview label.
- **Good for:** keeping one personal set of skills and instructions that works the same
  in local and cloud Copilot sessions, without copying them into every repository.

## Why it matters

Personal skills become portable across machines and cloud sessions, the same idea as
Claude Code's user-level `~/.claude/skills`, but synced through a dotfiles repo.
