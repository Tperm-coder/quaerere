---
title: Cross-Encoder Reranking
category: ranking
maturity: proven
tags: [technique, layer/rerank, cross-encoder, reranking]
aliases: [cross encoder, LLM reranking, precision reranking]
---

# Cross-Encoder Reranking

## Core Idea
Score a (query, document) pair by feeding **both together** into one model that attends across them, producing a fine-grained relevance score. The opposite of a [[two-tower-retrieval|dual-encoder]]: maximum precision, but can't precompute — so it only runs on the top candidates from retrieval.

## Problem It Solves
Retrieval embeddings are coarse (no query-doc interaction). A cross-encoder captures subtle relevance ("does *this* doc actually answer *this* query"), lifting precision@k on the final set. LLM rerankers report large P@3 gains over vectors alone.

## How It Works
- Take top-k (hundreds) from retrieval.
- Score each pair with a cross-encoder (BERT-style) or an LLM listwise/pointwise reranker.
- Reorder; optionally blend with business/personalization signals.

## When To Use / Avoid
- Use when: precision at the top matters and k is small enough to afford it.
- Avoid when: latency budget is tight and query is head/cacheable — distill or cache.

## Tradeoffs
Expensive per pair → only viable post-retrieval; LLM rerank adds latency/cost; needs the [[cascade-ranking]] funnel to be affordable.

## Relevance to quaerere
The heavy end of the RERANK layer; a prime [[backend-as-adapter|outsourced]] component. quaerere owns blending its score with LEARN-layer signals.

## Used By
- Broadly across [[taobao]], [[doordash]] final ranking stages.

## Related
- [[cascade-ranking]] · [[two-tower-retrieval]] · [[multi-objective-ranking]]

## References
- [ResRank: Unifying Retrieval and Listwise Reranking (2026)](https://arxiv.org/pdf/2604.22180)
- [LLM-Based Semantic Search Framework](https://www.emergentmind.com/topics/llm-based-semantic-search-framework)
