---
title: "picgrep: grep for local images, with an MCP server and agent skill"
url: https://github.com/sunmodza/picgrep
archived:
type: repo
author: sunmodza
date_published: 2027-01-01
date_added: 2027-01-01
tags: [mcp, skills, plugins, cli, multimodal, open-source]
topics: [tooling/mcp]
---

## Summary

picgrep (MIT, Rust) is a read-only command-line search tool for image folders on your own
machine. One query can mix object counts and positions (`cat{2} on sofa -dog`), OCR text
(`text:/INV-\d+/`), CLIP semantic search, and near-duplicate matching (`--similar`). It
also runs as an MCP server with 9 tools, so a coding agent can find screenshots, receipts,
or photos by content without loading every image into context. The date above is the
v0.3.6 release (2027-01-01); the repo is a few days old.

## Key points

- **Install the binary:** `brew tap sunmodza/picgrep https://github.com/sunmodza/picgrep`
  then `brew install sunmodza/picgrep/picgrep`, or `cargo binstall picgrep-cli`, or the
  Docker image `ghcr.io/sunmodza/picgrep:latest`. The README's quickest route is a
  `curl … | sh` script from the project's Pages site. That script was not reviewed, so
  prefer brew or cargo.
- **Claude Code plugin (skill + MCP):** `/plugin install picgrep --marketplace sunmodza/picgrep`.
  **Skill only, any agent:** `npx skills add sunmodza/picgrep`.
- **Plain MCP config** (binary on `PATH`):
  `{"mcpServers": {"picgrep": {"command": "picgrep", "args": ["mcp"]}}}`.
- **Good for:** "find the screenshot with the error dialog", finding duplicate photos,
  pulling invoice numbers out of scanned images, and feeding only the matching files to a
  vision model. JSON output and exit codes make it usable in scripts.
- **Models:** 35 downloadable model packs (ONNX, or your own from Hugging Face). Some are
  AGPL-3.0 or non-commercial; the README marks them with badges.
- **Caveats (2027-01-01):** about 325 stars in 3 days, 103 commits, outside contributors.
  The MCP server exposes `picgrep_install` and `picgrep_add_pack`, which download models,
  and `picgrep trust <pkg>` enables Python plugins. Consider denying those tools in agent
  permissions. "Zero telemetry" and the agent benchmark (45 trials) are the author's own
  claims.

## Why it matters

Agents are good at searching text and code but poor at searching image folders, because
each image costs many tokens. A local index with an MCP interface lets the agent narrow
thousands of images down to a few before anything goes to the model.
