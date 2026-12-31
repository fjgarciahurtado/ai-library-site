---
title: "wondelai/skills: 67 agent skills based on methods from well-known books"
url: https://github.com/wondelai/skills
archived:
type: repo
author: wondelai
date_published: 2026-12-31
date_added: 2026-12-31
tags: [skills, plugins, open-source]
topics: [tooling/skills]
---

## Summary

An MIT-licensed catalogue of 67 agent skills. Fifty-two apply methods from business,
design, and software books (product strategy, UX design, and similar). The other 15 are
"metaskills": guided, multi-phase journeys that keep their state in the project's
`docs/` folder so they can resume across sessions. It also includes `hillclimb`, a loop
that scores output against every relevant installed skill and improves it. The date
above is the day the README was read.

## Key points

- **Install in Claude Code:** `/plugin marketplace add wondelai/skills`, then install
  only the packs you want, for example `/plugin install product-strategy@wondelai-skills`.
- **Other agents:** Codex (`codex plugin marketplace add wondelai/skills`, then
  `codex plugin add ux-design@wondelai-skills`), Gemini CLI
  (`gemini extensions install https://github.com/wondelai/skills`), Copilot CLI
  (`copilot plugin marketplace add wondelai/skills`), and any agentskills.io client via
  `npx skills add wondelai/skills`. For ChatGPT or claude.ai, upload a ZIP.
- **Good for:** structured thinking work around code, such as product decisions, UX
  reviews, and planning, where you want the agent to follow a named method rather than
  improvise. Install single packs instead of `--all --global` to keep the skill list short.
- **Activity (2026-12-31):** about 4,800 stars (+1,040 in a week per the trends log),
  441 forks, 124 commits, a `SECURITY.md`, and a few open issues and PRs.
- **Caveats:** the README's book links carry Amazon affiliate tags. No ads were reported
  inside the skills themselves, but they were not audited here; a scanner such as
  SkillBlock can check for hidden links. Avoid blanket `--trust` installs.

## Why it matters

Most popular skill packs target code style or design taste. This one packages
decision-making methods as resumable, stateful workflows, which shows skills being used
for multi-session processes rather than single prompts.
