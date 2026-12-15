---
title: "Claude Plugins API leaves beta (Claude Enterprise)"
url: https://platform.claude.com/docs/en/manage-claude/plugins-api
archived:
type: docs
author: Anthropic
date_published: 2026-12-14
date_added: 2026-12-15
tags: [anthropic, plugins, skills, security, deployment]
topics: [tooling/skills]
---

## Summary

On 2026-12-14 Anthropic's platform release notes announced that the Plugins API is out
of beta. It lets Claude Enterprise admins manage their organization's Claude Code and
Cowork plugins programmatically: inventory them, publish versions from their own
pipelines, and control who gets each plugin. Requests no longer need the
`ce-plugins-2026-09-01` beta header, but the response format changes slightly without
it.

## Key points

- **Who:** Claude Enterprise organizations only (not Console orgs or orgs with HIPAA
  readiness). It needs an Enterprise Admin API key created by the primary owner, with
  scopes `read:plugins` and `write:plugins`.
- **Endpoints:** 18 under `/v1/organizations/`, including `GET`/`POST /plugins`,
  `POST /plugins/{plugin_id}/versions`, setting the served version (roll back or
  promote), downloading a version's zip, per-target installation settings, marketplaces,
  and two validation endpoints.
- **Install policies:** `required`, `auto_install`, `available`, or `not_available`, for
  the whole organization or per group. Marketplaces are still created in claude.ai.
- **Headers:** without the beta header a request must send a valid `anthropic-version`
  (the docs use `2026-10-21`). Without it, `content_scan.reason` values use underscores
  (`credential_exposure`) instead of hyphens; SDK and `ant` CLI releases that still send
  the beta header get hyphens. Check code that compares these strings. The docs'
  examples still show the beta header.
- **Limits:** request bodies over 200 MB return 413; a marketplace holds up to 1,000
  plugins. No price is listed.

## Why it matters

Teams can now ship internal plugins and skills through CI like any other artifact, pin
or roll back versions, and make some plugins mandatory, which is what larger
organizations need before standardising on agent plugins.
