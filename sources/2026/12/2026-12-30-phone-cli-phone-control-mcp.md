---
title: "phone-cli: control real iPhones and Android phones from the CLI or MCP"
url: https://github.com/lusor-ai/phone-cli
archived:
type: repo
author: lusor-ai
date_published: 2026-12-25
date_added: 2026-12-30
tags: [mcp, computer-use, cli, open-source]
topics: [tooling/mcp, agents/tool-use]
---

## Summary

phone-cli is an MIT-licensed command-line tool and stdio MCP server, written in Rust and
published on npm, that lets a coding agent operate real phones: iPhones, Android
devices, iOS simulators, Android emulators, and optionally the vendor's cloud phones.
Local use needs no account or API key. It first appeared in the GitHub trends log on
2026-12-30, with 218 stars in its first 5 days. The publication date above is an
estimate from that.

## Key points

- **Install:** `npm install -g phone-cli`, or run it without installing with
  `npx -y phone-cli devices`. To build from source, use
  `cargo build --release -p phone-cli` in `crates/`.
- **Add to Claude Code:** `claude mcp add phone-cli -- npx -y phone-cli mcp`. For other
  clients, use `"mcpServers": {"phone": {"command": "npx", "args": ["-y", "phone-cli",
  "mcp"]}}`.
- **Requirements:** iOS 27 and later work without Xcode. Older iPhones and the iOS
  Simulator need macOS with Xcode (`phone wda`). Android uses adb over USB, Wi-Fi, or an
  emulator. Prebuilt binaries cover macOS (arm64, x64) and Linux x64. Windows and Linux
  arm64 need a source build.
- **Good for:** letting an agent tap through a mobile app it just built, reproduce a bug
  on a real device, or take screenshots for QA, all without writing Appium scripts.
- **Caveats (checked 2026-12-30):** The project is young (28 commits), has no GitHub
  releases yet, and is tied to a commercial cloud-phone service. The README also
  documents a `phone no-thanks` command that uninstalls the Claude app from a connected
  device. Read what a command does before you let an agent run it.

## Why it matters

Agents that operate GUIs have so far mostly targeted desktops and browsers. phone-cli
gives coding agents the same loop on physical phones through a standard MCP server,
which closes a gap for mobile developers.
