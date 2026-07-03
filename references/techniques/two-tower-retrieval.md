---
title: Two-Tower (Dual-Encoder) Retrieval
category: retrieval
maturity: proven
tags: [technique, layer/retrieval, embeddings, two-tower]
aliases: [dual encoder, two tower, DSSM]
---

# Two-Tower (Dual-Encoder) Retrieval

## Core Idea
Two separate neural encoders — one for the query/user, one for the item — trained so that relevant (query, item) pairs land close in vector space. The item tower runs offline; the query tower runs at request time. A specialization of [[embedding-based-retrieval]].

## Problem It Solves
Lets you precompute *all* item embeddings offline and only encode the query online, so ANN retrieval over billions of items stays cheap. The key architectural constraint: the towers can't attend to each other (unlike a [[cross-encoder-reranking|cross-encoder]]), which is exactly what makes precomputation possible.

## How It Works
- Train with contrastive / in-batch-negatives loss on engagement pairs (clicks, purchases).
- Item tower → offline embedding index. Query/user tower → online.
- Retrieve top-k by dot-product/cosine ANN.

## When To Use / Avoid
- Use when: huge corpus, need cheap high-recall candidate generation.
- Avoid when: you need fine query-item interaction for precision — that's the reranker's job, not the retriever's.

## Tradeoffs
No cross-attention → ceiling on precision (hence the cascade). Quality bounded by training-pair quality and negative sampling. Embeddings need periodic refresh.

## Relevance to quaerere
Prime candidate-generation strategy the PLAN layer can route to; feeds [[cascade-ranking]].

## Used By
- [[pinterest]] (SearchSage, Homefeed retrieval) · [[taobao]] · widely across recsys.

## Related
- [[embedding-based-retrieval]] · [[cross-encoder-reranking]] · [[cascade-ranking]]

## References
- [SearchSage: Learning Search Query Representations at Pinterest](https://medium.com/pinterest-engineering/searchsage-learning-search-query-representations-at-pinterest-654f2bb887fc)
- [Establishing a Large Scale Learned Retrieval System at Pinterest](https://medium.com/pinterest-engineering/establishing-a-large-scale-learned-retrieval-system-at-pinterest-eb0eaf7b92c5)
