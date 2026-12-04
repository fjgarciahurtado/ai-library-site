---
title: "Claude Platform release notes: Terraform provider (beta)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-3-2026
archived:
type: docs
author: Anthropic
date_published: 2026-12-03
date_added: 2026-12-04
tags: [anthropic, agents, deployment]
topics: [models/claude]
---

## Summary

On 2026-12-03 Anthropic released a Terraform provider for the Claude Platform in beta.
It manages organization resources and Claude Managed Agents resources as code. This
note covers the 2026-12-03 entry on the release notes page (the URL is the shared
release notes page; `docs.claude.com` now redirects there).

## Key points

- **Install:** use provider source `anthropics/anthropic` from the Terraform Registry.
- **Organization resources:** workspaces, service accounts, Workload Identity Federation
  issuers, and federation rules.
- **Managed Agents resources:** agents, environments, vaults, and skills.
- **Coverage differs by platform:** on Amazon Bedrock, Managed Agents coverage is
  agents, memory stores, and memories.
- Beta: resource schemas may change.

## Why it matters

Teams can now version and review agent definitions, skills, and workspace setup in the
same Terraform code as the rest of their infrastructure, instead of using the Console
or API scripts.
