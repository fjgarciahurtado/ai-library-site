---
title: "The Official Swift SDK for MCP Reaches Tier 1"
url: https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/
archived:
type: article
author: Model Context Protocol
date_published: 2026-12-17
date_added: 2026-12-18
tags: [mcp, sdk]
topics: [tooling/mcp]
---

## Summary

The MCP Swift SDK released 1.0.0 and reached Tier 1 status. It fully supports the
2026-07-28 specification and passes every counted server and client conformance test for
both 2025-11-25 and 2026-07-28.

## Key points

- **Install:** in `Package.swift` add
  `.package(url: "https://github.com/modelcontextprotocol/swift-sdk.git", from: "1.0.0")`
  and the product `.product(name: "MCP", package: "swift-sdk")`.
- **Requirements:** Swift 6.2.3 or later (Xcode 26.2), macOS 15 or iOS 18 minimum.
  Windows is not supported yet.
- **Caveat:** the SDK does not validate tool arguments against the input schema; validate
  them in your handlers.
- **Upgrading from 0.x** needs code changes; the repo has a migration guide.
- **Next:** the Events extension and a View-Host bridge for MCP Apps.
- **Good for:** building MCP servers or clients inside native macOS and iOS apps.

## Why it matters

Tier 1 means the SDK tracks the current spec and conformance suite, so Apple-platform
apps can rely on it like the TypeScript and Python SDKs.
