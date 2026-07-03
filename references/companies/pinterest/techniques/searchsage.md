---
title: Pinterest — Two-Tower Learned Retrieval (usage)
company: pinterest
tags: [company/pinterest, techniques, two-tower]
---

# Pinterest's Use of Two-Tower Retrieval

Generalized concept: [[two-tower-retrieval]]. Article: [[pinterest/published-articles/searchsage|SearchSage]].

- Query tower learned from engagement; pin tower offline → Manas ANN index.
- Unified embeddings reused across search surfaces (Lens, Shop the Look).

**quaerere takeaway:** train the query tower on behavior; reuse one embedding across entry points instead of per-surface models.

## References
- [SearchSage](https://medium.com/pinterest-engineering/searchsage-learning-search-query-representations-at-pinterest-654f2bb887fc)
