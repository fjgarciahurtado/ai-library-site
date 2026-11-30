---
title: "last30days: agent skill that researches a topic across the last 30 days"
url: https://github.com/mvanhorn/last30days-skill
archived:
type: repo
author: Matt Van Horn (mvanhorn)
date_published: 2026-11-28
date_added: 2026-11-30
tags: [skills, plugins, agents, open-source]
topics: [tooling/skills]
---

## Summary

last30days is an MIT-licensed agent skill that searches a topic over the past 30 days on
Reddit, X, YouTube, Hacker News, Polymarket, GitHub, and the open web, then writes a
cited synthesis. It is very active (v4.8.1 on 2026-11-28, releases every few days, about
78k stars) and well documented. It is useful for a quick "what are people saying about X
right now" brief before choosing a library, tool, or approach.

## Key points

- **Install in Claude Code:** `/plugin marketplace add mvanhorn/last30days-skill`, then
  `/plugin install last30days`. Update with
  `claude plugin update last30days@last30days-skill`.
- **Other agents:** `npx skills add mvanhorn/last30days-skill -g` (add
  `-a claude-code` to target one agent).
- **Needs** Python 3.12+ and Node.js; `yt-dlp` is optional for YouTube.
- **No keys needed** for Reddit, Hacker News, Polymarket, and GitHub. X, Brave Search,
  Perplexity/OpenRouter, ScrapeCreators, and Amazon (via Bright Data) are optional and
  need keys or credits; X can also use browser login cookies.
- **Be careful with credentials:** it can read logged-in browser cookies, and in `auto`
  mode it may use any reasoning-provider API key it finds in your shell environment.
  Release v4.7.0 (2026-11-26) contained about 25 security-hardening changes. Run its
  `--preflight` check first and enable only the sources you need; `--publish` makes
  hosted pages public by default.
- Facts are from the README and release pages as of 2026-11-30.

## Why it matters

Agents' built-in web search sees mostly indexed pages. A skill that pulls recent
discussion from community sites gives a fresher picture, at the cost of broad access to
your accounts and keys.
