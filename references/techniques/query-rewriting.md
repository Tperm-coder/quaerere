---
title: Query Rewriting / Expansion
category: understanding
maturity: proven
tags: [technique, layer/understand, query-rewriting]
aliases: [query rewriting, query expansion, query reformulation]
---

# Query Rewriting / Expansion

## Core Idea
Transform the raw query into one or more forms that retrieve better: fix typos, expand synonyms, add/relax constraints, translate slang/dialect, or generate multiple reformulations. Bridges the *vocabulary gap* between how users type and how documents are written.

## Problem It Solves
Users under-specify or use vocabulary the corpus doesn't. Rewriting raises recall (expansion) or precision (constraint tightening) without changing the index.

## How It Works
- Classic: synonym dictionaries, spell-correction, pseudo-relevance feedback.
- Modern: contrastive-learned rewriters mining historical query→click reformulations; or LLM-generated paraphrases/expansions.
- Often "query retrieval → semantic relevance ranking → online ranking" (Taobao's CLE-QR pattern).

## When To Use / Avoid
- Use when: tail queries, dialect/slang, vocabulary mismatch.
- Avoid when: over-expansion drifts intent (adds noise) — guard with relevance filtering.

## Tradeoffs
Expansion can hurt precision; needs a relevance gate. LLM rewriting adds latency → cache head queries.

## Relevance to quaerere
Lives in the UNDERSTAND layer, but in quaerere we prefer emitting a structured [[query-plan]] over a rewritten string. Rewriting is one *operator* the planner can apply — especially for the dialect/culture "locale lens".

## Used By
- [[taobao]] (CLE-QR) · [[doordash]] (LLM + knowledge graph)

## Related
- [[llm-query-understanding]] · [[knowledge-graph-query-expansion]]

## References
- [Query Rewriting in Taobao Search (CIKM 2022)](https://dl.acm.org/doi/10.1145/3511808.3557068)
- [Query rewriting strategies for LLMs & search — Elastic](https://www.elastic.co/search-labs/blog/query-rewriting-llm-search-improve)
