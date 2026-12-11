---
title: "security-guidance plugin 2.0.24: post-quantum and weak-crypto warnings"
url: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance
archived:
type: repo
author: Anthropic
date_published: 2026-12-10
date_added: 2026-12-11
tags: [anthropic, plugins, security, coding-agents]
topics: [tooling/coding-agents, practices/security]
---

## Summary

`security-guidance` is Anthropic's official Claude Code plugin for reviewing the code
Claude writes, in three layers: pattern warnings, an LLM diff review at the end of each
turn, and an agentic review on `git commit`. Version 2.0.24 (commits of 2026-12-10)
adds post-quantum warnings, asks for stronger keys, ciphers, TLS versions, and signature
hashes, and cuts false crypto warnings. The crypto rules follow the US government's
public announcement of 2026-12-02 (the plugin says it is not endorsed by the US
government).

## Key points

- Install: `/plugin install security-guidance@claude-plugins-official`. It needs Claude
  Code 2.1.144 or newer and Python 3.8+ on PATH. LLM reviews use your normal Claude
  credentials.
- Layer 1: regex reminders on Edit/Write for about 37 dangerous patterns (`yaml.load`,
  `pickle.load`, `torch.load(weights_only=False)`, raw `innerHTML`, hardcoded secrets,
  and now weak or quantum-vulnerable crypto). No model call.
- Layer 2: when Claude finishes a turn, a fast LLM call reviews the diff (latest Opus
  by default) and sends high-severity findings back for Claude to fix.
- Layer 3: on `git commit`, a reviewer agent reads related files to trace data flow
  (IDOR, auth bypass, cross-file SSRF). There is also a local scan of added lines for
  live API keys from about 20 providers and for private keys without a passphrase.
- Configuration is by environment variables: `SECURITY_GUIDANCE_DISABLE=1` turns it all
  off; `ENABLE_PATTERN_RULES`, `ENABLE_STOP_REVIEW`, `ENABLE_COMMIT_REVIEW`, and
  `ENABLE_KEY_SCAN` (set to `0`) turn off single layers; `SECURITY_REVIEW_MODEL` and
  `SG_AGENTIC_MODEL` pick models; `MAX_COMMIT_REVIEWS_PER_HOUR` defaults to 20.
- 2.0.24 also moves the plugin's state folder and installs the Agent SDK in the
  plugin's data folder. There is no changelog file, so the details come from commit
  titles (#7342, #7344, #7348, #7322).

## Why it matters

It is a ready-made safety net for code agents. The new crypto rules make the agent flag
quantum-vulnerable or weak keys, ciphers, TLS settings, and signature hashes while
writing code, which helps with
post-quantum migration work.
