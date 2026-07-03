---
title: Cascade Ranking (Multi-Stage Retrieval → Ranking)
category: ranking
maturity: classic
tags: [technique, layer/retrieve, layer/rerank, cascade]
aliases: [multi-stage ranking, funnel, recall-precision cascade]
---

# Cascade Ranking

## Core Idea
Rank in stages of increasing cost and precision over a shrinking candidate set: cheap high-recall retrieval → light pre-ranker → heavy precise reranker. Each stage spends more compute per item on fewer items.

## Problem It Solves
You can't run an expensive [[cross-encoder-reranking|cross-encoder]] or LLM over millions of docs. The funnel makes precision affordable by only paying for it near the top.

## How It Works
- Stage 0 **Retrieve** (recall): lexical + [[two-tower-retrieval]], k in the thousands.
- Stage 1 **Pre-rank**: lightweight model trims to hundreds.
- Stage 2 **Rank/Rerank**: heavy model / LLM scores the final set.
- Optional post-ranking: diversity, business rules, dedup.

## When To Use / Avoid
- Use when: large corpus + need for precise top results (nearly always at scale).
- Avoid when: corpus tiny enough to rank exhaustively.

## Tradeoffs
Error propagation — a doc dropped at recall can never be recovered later; each stage's objective must align or you get funnel mismatch.

## Relevance to quaerere
The backbone shape of the RETRIEVE→RERANK layers. quaerere owns the stage boundaries and objectives; individual stages can be outsourced ([[backend-as-adapter]]).

## Used By
- [[taobao]] (multi-channel retrieval + cascade ranking) · [[doordash]] (retrieval vs ranking split) · [[amazon]] (A10 → COSMO → Rufus funnel)

## Related
- [[two-tower-retrieval]] · [[cross-encoder-reranking]] · [[multi-objective-ranking]]

## References
- [Multi-Objective Personalized Product Retrieval in Taobao Search](https://arxiv.org/pdf/2210.04170)
- [System Design for Recommendations and Search — Eugene Yan](https://eugeneyan.com/writing/system-design-for-discovery/)
