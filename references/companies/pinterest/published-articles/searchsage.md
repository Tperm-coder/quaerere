---
title: "SearchSage — Learning Search Query Representations"
company: pinterest
tags: [company/pinterest, published-articles, layer/understand, two-tower]
---

# SearchSage (Pinterest)

## One-liner
A learned query-embedding model for search, trained on search→pin engagement, that plugs into Pinterest's two-tower retrieval so text queries and pins live in one space.

## Key Ideas
- Query tower + item tower; learn the query representation from real engagement, not hand rules.
- Same embedding space enables text-query → visual-pin retrieval.
- Offline pin index in **Manas**; online query embedding → ANN.

## Generalized Technique
→ [[two-tower-retrieval]] · [[embedding-based-retrieval]] · [[event-understanding]]

## Relevance to quaerere
Model for learning the UNDERSTAND→RETRIEVE bridge from behavior; supports multimodal documents (text query, image doc).

## References
- [Pinterest Engineering — SearchSage](https://medium.com/pinterest-engineering/searchsage-learning-search-query-representations-at-pinterest-654f2bb887fc)
