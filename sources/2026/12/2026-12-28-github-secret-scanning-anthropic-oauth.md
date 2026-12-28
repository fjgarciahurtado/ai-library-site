---
title: "Secret scanning adds Anthropic and Baseten detectors"
url: https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/
archived:
type: release
author: GitHub
date_published: 2026-12-26
date_added: 2026-12-28
tags: [security, anthropic]
topics: [practices/security]
---

## Summary

GitHub secret scanning now detects Anthropic OAuth credentials, Baseten API keys, and
two other token types (2026-12-26). With push protection on, the three Anthropic OAuth
token types are blocked by default, so a commit containing them is rejected before it
reaches the repository.

## Key points

- **New Anthropic detectors:** `anthropic_oauth_access_token`,
  `anthropic_oauth_refresh_token`, and `anthropic_oauth_client_secret`. These are the
  tokens used by OAuth sign-in flows (for example Claude Code subscription logins or
  OAuth apps), not only the classic API keys.
- **Push protection:** blocks the Anthropic OAuth types by default when enabled. The
  post does not say the other new detectors are in default push protection.
- **Others:** `baseten_api_key` (public leaks reported to Baseten for revocation via
  the partner program), `logicmonitor_scim_token`, and a Stone Pagamentos production key.
- **Enable it:** free for public repositories; organisation-owned private and internal
  repositories need GitHub Secret Protection. Turn on push protection under the repo or
  org settings → Advanced Security.

## Why it matters

Coding agents often write config and CI files that can pick up OAuth tokens from the
environment. Default push protection for Anthropic OAuth tokens closes a leak path
that API-key detection alone missed.
