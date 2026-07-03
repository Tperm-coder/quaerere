---
title: "MGDSPR — Embedding-based Product Retrieval in Taobao Search"
company: taobao
year: 2021
tags: [company/taobao, research-papers, layer/retrieve, embeddings]
---

# MGDSPR — Embedding-based Product Retrieval (KDD 2021)

## One-liner
Multi-Grained Deep Semantic Product Retrieval: a dense retrieval model for Taobao that balances semantic recall with personalization while not drowning relevance.

## Key Ideas
- Two sub-systems: **multi-channel retrieval** + **cascade ranking**.
- Multi-grained matching (query tokens ↔ product semantics at several granularities).
- Trades off personalized recall vs relevance drift (a core EBR-in-commerce tension).

## Generalized Technique
→ [[embedding-based-retrieval]] · [[cascade-ranking]]

## Relevance to quaerere
Reference design for a dense-retrieval [[backend-as-adapter]] that stays relevance-safe under personalization.

## References
- [KDD 2021 PDF](https://www4.comp.polyu.edu.hk/~csxmwu/papers/KDD-2021-Taobao-Search.pdf)
