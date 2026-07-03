---
title: Taobao — MGDSPR Embedding Retrieval (usage)
company: taobao
tags: [company/taobao, techniques, embeddings]
---

# Taobao's Use of Embedding-Based Retrieval

Generalized concept: [[embedding-based-retrieval]]. Paper note: [[alibaba-taobao/research-papers/mgdspr|MGDSPR]].

- Multi-grained semantic matching, personalized, one of several retrieval channels.
- Explicit guardrails against relevance drift under personalization.

**quaerere takeaway:** run EBR as *one channel* among several, not the whole retriever; gate on relevance.

## References
- [KDD 2021](https://www4.comp.polyu.edu.hk/~csxmwu/papers/KDD-2021-Taobao-Search.pdf)
