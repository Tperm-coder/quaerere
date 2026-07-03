---
title: "CLE-QR — Query Rewriting in Taobao Search"
company: taobao
year: 2022
tags: [company/taobao, research-papers, layer/understand, query-rewriting]
---

# CLE-QR — Query Rewriting in Taobao Search (CIKM 2022)

## One-liner
Contrastive-Learning-Enhanced Query Rewriting: rewrites tail/vocabulary-gap queries via "query retrieval → semantic relevance ranking → online ranking". Live since Dec 2021, hundreds of millions of users.

## Key Ideas
- Mine historical reformulations; contrastive learning to embed query↔rewrite.
- Relevance-ranking gate prevents intent drift from over-expansion.
- Three-stage rewrite pipeline mirrors a mini search funnel.

## Generalized Technique
→ [[query-rewriting]]

## Relevance to quaerere
The relevance-gated rewrite pattern is how quaerere's UNDERSTAND layer can safely expand dialect/slang without drifting intent.

## References
- [CIKM 2022](https://dl.acm.org/doi/10.1145/3511808.3557068)
