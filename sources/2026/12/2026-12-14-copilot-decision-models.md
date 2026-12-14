---
title: "Decision models in GitHub Copilot (public preview)"
url: https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/
archived:
type: release
author: GitHub
date_published: 2026-12-12
date_added: 2026-12-14
tags: [coding-agents, cli, sdk, structured-output, openai, other-provider]
topics: [tooling/coding-agents, agents/tool-use]
---

## Summary

On 2026-12-12 GitHub added decision models to the Copilot CLI and SDK as a public
preview on all Copilot plans. Instead of generating text, these models answer
structured questions (yes/no or multiple choice) and return a probability for each
option. They are only for programmatic and headless use, so they do not appear in the
interactive model pickers.

## Key points

- **Models:** `gpt-6-luna-decisions` and `microsoft-decision-1-1`. To find them, call
  `models.list`.
- **SDK:** the `decisions.ask` RPC sends up to 32 structured questions over shared
  context in one request, and returns per-option probabilities. See the
  [Copilot SDK](https://github.com/microsoft/copilot-sdk).
- **CLI:** run `copilot -p` with `--decision` (boolean or multiple choice), and pipe the
  context on stdin. Output is short text or JSONL. The post does not show the exact
  syntax for passing the options, so check `copilot --help`.
- **Good for:** scripted gates in CI or hooks, such as triage labels, "is this PR
  risky", or routing, where you need a calibrated answer instead of text to parse.
- Billing and premium-request cost are not stated in the post.

## Why it matters

Decision models, which answer a fixed question cheaply with probabilities, are now in
everyday developer tooling. Google's Gemini Decisions API (2026-11-11) works the same
way. In Copilot, a shell pipeline can now ask a classification question without any
prompt-parsing code.
