---
title: "Introducing DoorDash's in-house search engine"
company: doordash
year: 2024
tags: [company/doordash, published-articles, layer/retrieve, lucene]
---

# Introducing DoorDash's In-House Search Engine (2024)

## One-liner
DoorDash replaced its retrieval stack with an in-house engine built on **Apache Lucene**, plus a knowledge-graph-driven query-planning layer on top.

## Key Ideas
- **Query planning pipeline**: one place that turns raw client queries into the final retrieve/rank form — encapsulates business logic (≈ quaerere's [[query-plan]]).
- **KG expansion**: Neo4j maps "KFC" → {fried chicken, wings} to retrieve related stores.
- Owning the engine → 2× lower retrieval latency, 4× fleet-cost reduction.

## Generalized Technique
→ [[knowledge-graph-query-expansion]] · [[cascade-ranking]]

## Relevance to quaerere
Validates "build the layer around a rentable retrieval core." Their query-planning pipeline is the closest public analog to what quaerere wants to own.

## References
- [doordash.engineering (2024-02-27)](https://doordash.engineering/2024/02/27/introducing-doordashs-in-house-search-engine/)
