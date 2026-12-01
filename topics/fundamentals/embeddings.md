---
title: "Embeddings"
tags: [embeddings, rag]
related: [fundamentals/rag, fundamentals/transformers]
last_reviewed: 2026-12-01
---

## Overview

An embedding is a vector (a list of numbers) that represents the meaning of a piece of
text, image, or other data. Items with similar meaning end up close together in vector
space, so "find similar things" becomes "find nearby vectors". Embeddings power semantic
search, retrieval for [RAG](rag.md), clustering, deduplication, and recommendations.

## Key concepts

- **Embedding model:** a model trained so that related inputs produce nearby vectors.
  It is separate from the chat model; Anthropic, for example, points users to third-party
  embedding providers.
- **Dimensions:** vector length, commonly a few hundred to a few thousand. More is not
  always better; some models support shortening vectors (Matryoshka embeddings).
- **Similarity:** usually cosine similarity or dot product.
- **Vector database / index:** stores vectors for fast approximate nearest-neighbour
  search (for example HNSW indexes). Options range from Postgres with pgvector to
  dedicated databases.
- **Chunking:** documents are split into passages before embedding; chunk size and
  overlap strongly affect retrieval quality.
- **Hybrid search:** combining vector search with keyword search (BM25) usually beats
  either alone.
- **Reranking:** a second model re-scores the top results for better precision.
- **Multimodal embeddings:** one model maps text, images, audio, and video into the same
  space, so a text query can find a picture or a clip. Small open models such as
  EmbeddingGemma 2 (740M parameters) now do this on a phone. Some models embed each
  input separately and cannot encode a mixed image-plus-text input as one vector
  (Mistral Multimodal Embed, for example), so check this if your queries combine both.

## How to use it

- Pick an embedding model by testing retrieval quality on your own data, not leaderboards alone.
- Use the same embedding model for indexing and querying; re-embed everything if you
  switch, unless the provider says the new model shares the old one's embedding space.
  Google said this when it moved `gemini-embedding-2-preview` to `gemini-embedding-2`
  (2026-11-06).
- Store source text and metadata alongside vectors so results can be cited and filtered.

## Current state

- **2026-12-01:** Mistral released Mistral Multimodal Embed ("Clipstral", 2026-11-30)
  under Apache 2.0: 1.24B parameters; images, video (16 frames per clip), and
  multilingual text; 1,024-dim normalised vectors; no audio. Mistral reports 80.2 mean
  R@1 on image retrieval against 77.5 for Qwen3-VL-Embedding-2B and 75.8 for
  EmbeddingGemma 2. It is weaker on image classification (79.2 against 81.6 for
  PE-Core-G). Weights are on Hugging Face; no hosted API price was published.
- **2026-11-09:** Google deprecated `gemini-embedding-2-preview` on 2026-11-06 and routes
  it to the stable `gemini-embedding-2`, which has the same schema, price, and embedding
  space (see [Gemini](../models/gemini.md)).
- **2026-10-06:** Google DeepMind released EmbeddingGemma 2 under Apache 2.0: 740M
  parameters (270M text-only path), text, code, image, audio, and video input, 768-dim
  vectors truncatable to 128, and an 8K-token window. Google reports 78.68 on MTEB Code.
- **2026-10-04:** Hybrid search plus reranking is the common production default. Agents
  increasingly mix embeddings with direct tools (grep, file search, SQL) instead of
  relying on vectors alone.

## Open questions

- When does agentic search with ordinary tools beat a vector index?

## Sources

- [RAG paper (Lewis et al., 2020)](../../sources/2026/10/2026-10-04-rag-paper-lewis-2020.md)
- [EmbeddingGemma 2](../../sources/2026/10/2026-10-08-embeddinggemma-2.md)
- [Gemini Embedding 2 Preview deprecated](../../sources/2026/11/2026-11-09-gemini-embedding-2-preview-deprecation.md)
- [Mistral Multimodal Embed](../../sources/2026/12/2026-12-01-mistral-multimodal-embed.md)
