---
title: "Retrieval-augmented generation (RAG)"
tags: [rag, embeddings, prompting]
related: [fundamentals/embeddings, agents/tool-use, agents/memory]
last_reviewed: 2026-12-28
---

## Overview

RAG answers a question by first retrieving relevant information from an external source
and then giving it to the model as context. It keeps answers current, grounded, and
citable without retraining the model, and lets you work with private data.

## Key concepts

- **Pipeline:** ingest (load, chunk, embed, index), retrieve (search for the query),
  augment (insert the results into the prompt), generate (answer with citations).
- **Retrieval methods:** vector search over [embeddings](embeddings.md), keyword (BM25),
  hybrid, plus metadata filters.
- **Reranking:** re-scores the top candidates with a stronger model.
- **Contextual retrieval:** adding a short description of each chunk's place in its
  document before embedding it, so chunks are less ambiguous.
- **Agentic RAG:** the model decides when and what to search using tools, can search
  several times, and refines queries. This is how most agents work today.
- **Long context as an alternative:** with 1M-token windows (all current Claude models
  including Opus and Sonnet 5.6, all GPT-6 models, and the Gemini 4 line including
  Carbon, Neon, and Helium, as of 2026-12-27), small corpora can just be put in the
  prompt, ideally with prompt caching. Watch the price tiers: GPT-6 input above 272K
  tokens costs 2x, Gemini 3.x Pro models charge more above 200K (Hydrogen and Helium are
  flat across the window), and Claude Haiku 5.5 costs 5x above 100K. From 2027-01-12
  Gemini 4 cache writes cost 1.25x input, so caching a large corpus that is queried only
  once or twice gets more expensive there
  ([source](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md); see
  [cost and caching](../practices/cost-and-caching.md)).
- **Citations:** some APIs (including Claude's) can return answers with exact quoted
  spans from the provided documents. On Claude API version `2026-10-21`, `citations` on
  `user` text and `document` blocks in `assistant` messages return 400, so put source
  documents in `document` blocks in the user turn. Frameworks are normalising citations
  across providers: Pydantic AI 2.61 (2026-10-23) returns structured citations on
  `TextPart` for Bedrock, OpenRouter, and xAI.
- **Retrieval for coding agents:** instead of embedding a codebase, coding agents
  usually search it with tools (grep, glob, file reads) or query a local code graph
  over MCP, such as codebase-memory-mcp (see [memory](../agents/memory.md)). Context
  Mode indexes fetched web pages for full-text search, so the agent retrieves only the
  relevant parts.

## How to use it

1. Corpus fits in context and changes rarely? Try putting it in the prompt with caching first.
2. Otherwise start with hybrid search and good chunking; add reranking if precision is low.
   Managed services (OpenAI file search, Gemini File Search, Google Agent Retrieval with
   `SearchDocuments`) do the ingest and hybrid search for you and return citations.
   Google's managed ingestion (public preview since 2026-11-24) chunks and embeds Cloud
   Storage files (PDF, Office, text, video) with Gemini Embedding 2, runs hybrid search
   with optional reranking, and returns page ranges or video timestamps (REST `v1beta`,
   us-east4 and europe-west4 at launch). The underlying Agent Retrieval vector store is a
   separate, older layer: GA since 2026-03-05 in 12 regions, with published pricing
   ([overview](../../sources/2026/12/2026-12-28-google-agent-retrieval-overview.md)).
   Domain indexes behind one API are another form of this:
   OpenAI's healthcare configurations (2026-11-24) pair web search with a medical-source
   index.
3. Evaluate retrieval separately from generation: did the right passages come back?
4. Ask the model to cite sources and to say when the context does not contain the answer.

## Current state

- **2026-12-28:** Checked Google's docs: Agent Retrieval (formerly Vector Search 2.0) is
  GA since 2026-03-05 in 12 regions, but no Google doc page states the status of
  managed ingestion or `SearchDocuments`; treat them as still in preview.
- **2026-12-27:** Reviewed. No new RAG-specific sources since 2026-11-25. The trend is
  still from fixed pipelines toward agentic retrieval and long-context-plus-caching, but
  caching prices now pull in two directions: OpenAI's 12-hour cache (since 2026-10-20)
  makes the long-context route cheaper for documents queried across a day, while Gemini
  4's cache-write surcharge from 2027-01-12 makes it dearer for one-off queries.
- **2026-11-25:** Google Agent Retrieval's managed ingestion and `SearchDocuments` are in
  public preview (see How to use it); expect API changes before GA.

## Open questions

- Reliable evaluation of retrieval quality on real, messy data.
- Is Google Agent Retrieval's `SearchDocuments` still in preview, and has it added
  regions? Partly answered 2026-12-28: the core Agent Retrieval service is GA (since
  2026-03-05) in 12 regions, including the two preview regions. But the
  [overview page](../../sources/2026/12/2026-12-28-google-agent-retrieval-overview.md)
  and the Vertex AI release notes (read back to 2026-02) do not mention managed
  ingestion or `SearchDocuments`, and the docs folder index returns 404. No GA has
  been announced, so the preview status, the two-region limit, and `v1beta` from the
  2026-11-24 blog post still stand. Still open: a dedicated doc page or GA date.

## Sources

- [RAG paper (Lewis et al., 2020)](../../sources/2026/10/2026-10-04-rag-paper-lewis-2020.md)
- [Prompt caching docs](../../sources/2026/10/2026-10-04-claude-prompt-caching-docs.md)
- [Migrating to API version 2026-10-21](../../sources/2026/10/2026-10-22-claude-api-version-2026-10-21.md)
- [Prompt caching: 12-hour lifetime (OpenAI API docs)](../../sources/2026/10/2026-10-21-openai-12-hour-prompt-caching.md)
- [Pydantic AI v2.61.0](../../sources/2026/10/2026-10-26-pydantic-ai-v2-61.md)
- [Context Mode](../../sources/2026/10/2026-10-26-context-mode-tool-output-sandbox.md)
- [codebase-memory-mcp](../../sources/2026/10/2026-10-30-codebase-memory-mcp-code-graph.md)
- [Managed ingestion and SearchDocuments in Agent Retrieval](../../sources/2026/11/2026-11-25-google-agent-retrieval-searchdocuments.md)
- [OpenAI API: healthcare model configurations](../../sources/2026/11/2026-11-25-openai-healthcare-model-configurations.md)
- [Gemini 4 cache write pricing](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md)
- [Agent Retrieval (formerly Vector Search 2.0) overview](../../sources/2026/12/2026-12-28-google-agent-retrieval-overview.md)
