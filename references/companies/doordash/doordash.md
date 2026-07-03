---
title: DoorDash — Search Flow
domain: food-delivery
tags: [company, company/doordash, domain/food-delivery, moc]
---

# DoorDash — Search Flow

> [!info] Folder note / MOC. Sub-notes: [[doordash/research-papers/README|Research Papers]] · [[doordash/published-articles/README|Articles]] · [[doordash/techniques/README|Techniques They Use]] · [[doordash/misc/README|Misc]].

## Snapshot
Local food/retail marketplace search over stores + items. Distinctive: heavy use of a **knowledge graph + LLMs** for query understanding, and a recent move to an **in-house Lucene-based engine** for retrieval control and cost.

## Pipeline (mapped to quaerere stages)
- **Understand** — query segmentation + entity linking via a Neo4j **knowledge graph**; LLM + RAG for complex/ambiguous intent; "agentic" multi-source grounding. "KFC" → {fried chicken, wings}.
- **Retrieve** — in-house engine on **Apache Lucene**; 2× lower store-retrieval latency, 4× fleet cost reduction vs prior stack.
- **Rerank** — retrieval/ranking split (recall vs precision); relevance + conversion objectives.
- **Events/Learning** — LLM-assisted personalization; cross-vertical order/search signals → affinity features in production ranking.

## What's Worth Stealing
Query understanding as its own owned layer (KG + LLM), cleanly separated from a swappable retrieval engine — exactly quaerere's thesis. Their "query planning pipeline" ≈ our [[query-plan]].

## Techniques They Use
- [[knowledge-graph-query-expansion]] → [[doordash/techniques/kg-query-expansion|their usage]]
- [[llm-query-understanding]] → [[doordash/techniques/agentic-grounding|their usage]]
- [[cascade-ranking]] · [[event-understanding]] · [[multi-objective-ranking]]

## References
- [Introducing DoorDash's in-house search engine (2024)](https://doordash.engineering/2024/02/27/introducing-doordashs-in-house-search-engine/)
- [Agentic Multi-Source Grounding for Query Intent — DoorDash (arXiv 2603.01486)](https://arxiv.org/pdf/2603.01486)
- [LLMs for Enhanced Search Retrieval & Query Understanding — ZenML case study](https://www.zenml.io/llmops-database/llms-for-enhanced-search-retrieval-and-query-understanding)
- [LLM-assisted personalization framework (KDD)](https://careersatdoordash.com/blog/doordash-kdd-llm-assisted-personalization-framework/)
