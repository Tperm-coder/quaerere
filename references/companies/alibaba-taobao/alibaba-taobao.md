---
title: Alibaba / Taobao — Search Flow
domain: e-commerce
tags: [company, company/taobao, domain/e-commerce, moc]
aliases: [taobao, alibaba]
---

# Alibaba / Taobao — Search Flow

> [!info] Folder note / MOC. Sub-notes: [[alibaba-taobao/research-papers/README|Research Papers]] · [[alibaba-taobao/published-articles/README|Articles]] · [[alibaba-taobao/techniques/README|Techniques They Use]] · [[alibaba-taobao/misc/README|Misc]].

## Snapshot
Billion-item e-commerce search serving hundreds of millions of users. Among the most-published industrial search stacks. Distinctive: **multi-channel retrieval + cascade ranking**, deep **personalization**, and production **contrastive-learned query rewriting**.

## Pipeline (mapped to quaerere stages)
- **Understand** — CLE-QR: contrastive-learning query rewriting ("query retrieval → semantic relevance ranking → online ranking"), live since Dec 2021.
- **Retrieve** — multi-channel: lexical + **embedding-based retrieval** (MGDSPR, multi-grained deep semantic).
- **Rerank** — cascade ranking; **MOPPR** multi-objective model with hierarchical objectives: relevance → exposure → click → purchase.
- **Events/Learning** — objectives directly encode click/purchase behavior; heavy personalization.

## What's Worth Stealing
The explicit **hierarchy of objectives** (relevance before revenue) and the disciplined multi-channel-retrieve → cascade-rank funnel. A blueprint for quaerere's RETRIEVE→RERANK backbone.

## Techniques They Use
- [[query-rewriting]] → [[alibaba-taobao/techniques/cle-qr|CLE-QR usage]]
- [[embedding-based-retrieval]] → [[alibaba-taobao/techniques/mgdspr|MGDSPR usage]]
- [[cascade-ranking]] · [[multi-objective-ranking]] · [[event-understanding]]

## References
- [Embedding-based Product Retrieval in Taobao Search (KDD 2021)](https://www4.comp.polyu.edu.hk/~csxmwu/papers/KDD-2021-Taobao-Search.pdf)
- [Query Rewriting in Taobao Search (CIKM 2022)](https://dl.acm.org/doi/10.1145/3511808.3557068)
- [Multi-Objective Personalized Product Retrieval (arXiv 2210.04170)](https://arxiv.org/abs/2210.04170)
