---
title: Embedding-Based Retrieval (EBR)
category: retrieval
maturity: proven
tags: [technique, layer/retrieval, embeddings, ann]
aliases: [EBR, dense retrieval, semantic retrieval]
---

# Embedding-Based Retrieval (EBR)

## Core Idea
Encode query and document into vectors in a shared space; retrieve by nearest-neighbor similarity instead of lexical overlap. Captures *meaning*, so "cheap flights" can match "budget airfare".

## Problem It Solves
Keyword (lexical) retrieval misses synonyms, paraphrases, and intent. EBR recalls semantically relevant docs that share no words with the query.

## How It Works
- Offline: encode all docs → vectors → index in an ANN store (HNSW/IVF).
- Online: encode query → ANN search for top-k nearest vectors.
- Usually run **hybrid** with lexical (BM25) — dense for semantics, sparse for exact terms/rare tokens.

## When To Use / Avoid
- Use when: paraphrase/synonym gap hurts recall; long-tail/natural-language queries.
- Avoid when: exact-match matters most (SKUs, codes) — lean lexical; or corpus too small to justify.

## Tradeoffs
Needs training data + embedding infra; ANN is approximate (recall/latency knob); embeddings drift as corpus/trends change → re-indexing cost.

## Relevance to quaerere
The default recall mechanism behind a [[backend-as-adapter]] in the RETRIEVE layer. Query vector is produced from the [[query-plan]], not the raw string.

## Used By
- [[taobao]] (MGDSPR) · [[pinterest]] (SearchSage) · [[amazon]] (Rufus semantic similarity) · [[doordash]]

## Related
- [[two-tower-retrieval]] · [[generative-retrieval]] · [[cascade-ranking]]

## References
- [Embedding-based Product Retrieval in Taobao Search (KDD 2021)](https://www4.comp.polyu.edu.hk/~csxmwu/papers/KDD-2021-Taobao-Search.pdf)
- [Advancements in Embedding-Based Retrieval at Pinterest](https://medium.com/pinterest-engineering/advancements-in-embedding-based-retrieval-at-pinterest-homefeed-d7d7971a409e)
