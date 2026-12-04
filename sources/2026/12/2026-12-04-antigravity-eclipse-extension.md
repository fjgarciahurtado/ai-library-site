---
title: "Bringing Google Antigravity to your Eclipse IDE"
url: https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/
archived:
type: article
author: Google (Blanca Delgado)
date_published: 2026-12-03
date_added: 2026-12-04
tags: [google, coding-agents, ide]
topics: [tooling/coding-agents]
---

## Summary

Google released an Antigravity extension for Eclipse on the Eclipse Marketplace
(announced 2026-12-03). It runs Antigravity's Gemini-powered agents in a panel beside
the editor and reviews their changes with Eclipse's own Compare editor.

## Key points

- **Install:** Help > Eclipse Marketplace, search "Google Antigravity", Install, then
  restart Eclipse. Docs: <https://antigravity.google/docs/ide/extensions/eclipse/>.
- **Open:** Antigravity > Toggle Chat, or Cmd+Option+E (macOS) / Ctrl+Alt+K (Windows and
  Linux). Sign in with a personal Google Account or a business account tied to a Google
  Cloud project.
- **Features:** workspace and folder trust controls; inline accept or reject with
  single-step undo; protection for unsaved buffers; pending reviews survive restarts;
  `@terminal` in chat adds recent command output, exit codes, and build failures.
- Aimed at Java, C/C++, and cloud backend work. No plan or pricing details are given.

## Why it matters

Eclipse users had few first-party agent options. Antigravity now covers Eclipse in
addition to its own editor and other IDE extensions.
