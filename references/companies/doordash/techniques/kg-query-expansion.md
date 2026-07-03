---
title: DoorDash — KG Query Expansion (usage)
company: doordash
tags: [company/doordash, techniques, knowledge-graph]
---

# DoorDash's Use of KG Query Expansion

Generalized concept: [[knowledge-graph-query-expansion]].

- Graph store: **Neo4j**.
- Flow: raw query → segmentation + entity linking → traverse relations → expansion tags → retrieval.
- Example: "KFC" → {fried chicken, wings} → stores serving those.
- Coupled with LLM+RAG for harder segmentation.

**quaerere takeaway:** a market-specific KG can double as the culture/trend "locale lens" feeding the [[query-plan]].

## References
- [In-house search engine (2024)](https://doordash.engineering/2024/02/27/introducing-doordashs-in-house-search-engine/)
