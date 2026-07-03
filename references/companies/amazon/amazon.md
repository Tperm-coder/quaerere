---
title: Amazon — Search Flow
domain: e-commerce
tags: [company, company/amazon, domain/e-commerce, moc]
---

# Amazon — Search Flow

> [!info] Folder note / MOC. Sub-notes: [[amazon/research-papers/README|Research Papers]] · [[amazon/published-articles/README|Articles]] · [[amazon/techniques/README|Techniques They Use]] · [[amazon/misc/README|Misc]].

## Snapshot
Product search transitioning from keyword-era (A9) to a **semantic + conversational** stack: **A10** ranking, **COSMO** semantic knowledge graph, and **Rufus** conversational assistant. Distinctive: intent over keywords, and a KG built from *structured backend attributes*, narrowing ~50 results to ~5.

## Pipeline (mapped to quaerere stages)
- **Understand** — Rufus interprets conversational intent (not exact keywords); noun-phrase matching via embedding cosine similarity.
- **Retrieve** — **COSMO** semantic KG selects candidate products by "semantic probability" of answering the query; embedding similarity.
- **Rerank** — A10 + Rufus filter to a small named set; relevance + behavioral (ClickTraining) + Visual Label Tagging.
- **Events/Learning** — click/purchase training data feeds semantic + ranking models.

## What's Worth Stealing
Intent-first conversational front door backed by a KG over **structured attributes**, plus the aggressive narrowing to a few high-confidence answers — the "search-as-answer" end state quaerere's PRESENT layer trends toward.

## Techniques They Use
- [[llm-query-understanding]] (Rufus conversational) · [[knowledge-graph-query-expansion]] (COSMO) → [[amazon/techniques/cosmo|COSMO usage]]
- [[embedding-based-retrieval]] · [[cross-encoder-reranking]]

## References
- [Amazon's Rufus AI Patent, Explained](https://www.retailmediabreakfastclub.com/amazons-rufus-ai-patent-explained-2/)
- [Analysis of Amazon's Algorithmic Convergence (COSMO, Rufus, A10)](https://prebodigital.co.za/blog/amazon-2/analysis-of-amazons-algorithmic-convergence-cosmo-rufus-and-a10/)
