---
title: "Microsoft Agent Framework dotnet-1.29.0"
url: https://github.com/microsoft/agent-framework/releases/tag/dotnet-1.29.0
archived:
type: release
author: Microsoft
date_published: 2026-12-07
date_added: 2026-12-21
tags: [frameworks, agents, sdk, mcp, skills]
topics: [frameworks/landscape]
---

## Summary

The .NET release 1.29.0 of Microsoft Agent Framework is dated 2026-12-07 in the
changelog and on NuGet (`Microsoft.Agents.AI`); the GitHub release was published on
2026-12-08. It is mostly a breaking-change release: new target frameworks, a reworked
A2A client and hosting, a new Copilot package, and MCP skills replacing archive-based
skill discovery.

## Key points

- **Dates settled:** 1.28.0 is 2026-11-06 on the release page, changelog, and NuGet;
  the 2026-11-09 date seen earlier came from the feed. 1.29.0 is 2026-12-07 (changelog,
  NuGet) / 2026-12-08 (GitHub). No newer .NET release as of 2026-12-21.
- **New:** `PersistPartialMessagesOnCancellation` (opt-in, per agent or per run) saves
  the user message and partial reply when streaming is cancelled; workflow agents
  expose the originating `executorId`; a Milvus vector store in the community catalog.
- **Breaking, platform:** adds `net11.0` and drops `net8.0` and `net9.0` assets.
- **Breaking, A2A:** the client is a release candidate; `AsAIAgent` returns `A2AAgent`,
  both entry points take `allowedHosts`, and agent-card destinations are validated.
  The default A2A server is message-only; task operations need a custom
  `IAgentHandler`.
- **Breaking, Copilot:** `Microsoft.Agents.AI.GitHub.Copilot` is replaced by
  `Microsoft.Agents.AI.Copilot` (`MicrosoftCopilotAgent`, Copilot CLI 1.0.113+).
- **Breaking, MCP and skills:** `DefaultMcpToolHandler` takes an allowed-hosts list
  (empty denies all); archive-based skill discovery is replaced by the MCP skills
  extension (`ArchiveSkillsDirectory` removed).
- **Breaking, execution:** Hyperlight gets a 30-second default limit; shell, Docker,
  and LocalCodeAct paths must be fully qualified; `ConfineWorkingDirectory` becomes
  `DisableWorkingDirectoryResetOnEachCall`.
- **Breaking, hosting:** Foundry Responses hosting moves to
  `Microsoft.Agents.AI.Foundry.Hosting.Responses` (one agent per container);
  `IAgentHostBuilder` and `IWorkflowHostBuilder` replace the old hosted builders;
  `WorkflowCatalog` is removed.

## Why it matters

.NET users upgrading from 1.28 face many breaking changes at once. The move to MCP-served
skills matches the direction Claude Code and VS Code have taken.
