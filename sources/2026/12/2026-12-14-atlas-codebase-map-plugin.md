---
title: "Atlas: Claude Code plugin that maps a codebase as nested boxes"
url: https://github.com/papapitufo/atlas
archived:
type: repo
author: papapitufo
date_published: 2026-12-07
date_added: 2026-12-14
tags: [plugins, skills, coding-agents, open-source]
topics: [tooling/coding-agents, tooling/skills]
---

## Summary

Atlas is an MIT-licensed Claude Code plugin that draws a repository as nested, clickable
boxes: the app, then frontend, backend, and database, then groups, then files. It also
shows database tables, outside services, and a commit timeline, and hooks record what
Claude changed in each turn so you can see the effect of a session on the map. It
appeared in the GitHub trends log as new this week (about 770 stars in 7 days). The
publication date is approximate, because the commit history was not visible.

## Key points

- **Install (Claude Code):** `/plugin marketplace add papapitufo/atlas`, then
  `/plugin install atlas@atlas`. Start a new session so the hooks load, then run `/atlas`
  in a repository.
- **Other agents:** Pi (`pi install git:github.com/papapitufo/atlas`) and OpenCode (skill
  plus plugin, set up by hand with a symlink).
- **Commands:** `/atlas` builds the map and publishes it as a private Claude artifact.
  `/atlas local` keeps everything local. The model is stored in `.atlas/model.json`.
- **Privacy:** by default the published artifact can include up to about 60 KB of source
  for each "Ask Claude" question, plus diffs and your prompts. Use `/atlas local`,
  `--no-source`, or `"publish": false` to avoid this.
- **Hooks:** they run on every prompt in every session, but do nothing in repositories
  where `/atlas` has not been run.
- **Languages:** JS/TS, Java/Kotlin, Python, C/C++, Go, Rust, and Salesforce Apex/LWC.
- **Good for:** getting oriented in an unfamiliar codebase, and reviewing which parts of
  the architecture an agent session touched.
- **Maturity:** about 62 commits, with a changelog, a release process, and a security
  policy. Stars and forks (about 770 and 58) look plausible, but how recently it was
  updated could not be checked.

## Why it matters

Atlas gives you a visual map of the codebase and shows what each agent turn changed.
That helps with reviewing large agent edits, which text diffs make hard to see. Because
it publishes source to an artifact by default, use `/atlas local` on private code.
