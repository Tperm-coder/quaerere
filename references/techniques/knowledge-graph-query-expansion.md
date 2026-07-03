---
title: Knowledge-Graph Query Expansion / Grounding
category: understanding
maturity: proven
tags: [technique, layer/understand, knowledge-graph, entity-linking]
aliases: [KG expansion, entity linking, semantic grounding]
---

# Knowledge-Graph Query Expansion / Grounding

## Core Idea
Link query terms to entities in a curated knowledge graph, then use the graph's relations to expand or constrain retrieval. "KFC" → entity → related tags {fried chicken, wings} → retrieve stores carrying those.

## Problem It Solves
Pure text matching doesn't know that "KFC" implies "fried chicken". A KG injects world/domain knowledge and disambiguates entities the corpus describes differently.

## How It Works
- Build a domain KG (entities, attributes, relations).
- Query → segmentation → entity linking → traverse relations → expansion tags / structured filters.
- Increasingly paired with LLM+RAG for segmentation and grounding.

## When To Use / Avoid
- Use when: domain has rich entity structure (products, cuisines, brands); disambiguation matters.
- Avoid when: no maintainable KG or domain too open — cost of curation outweighs gain.

## Tradeoffs
KG construction/maintenance is expensive; staleness hurts; entity-linking errors propagate.

## Relevance to quaerere
A powerful UNDERSTAND-layer signal source; the "locale lens" for culture/trends can itself be a lightweight, market-specific KG feeding the [[query-plan]].

## Used By
- [[doordash]] (Neo4j KG for query expansion) · [[amazon]] (COSMO semantic KG)

## Related
- [[query-rewriting]] · [[llm-query-understanding]]

## References
- [Introducing DoorDash's in-house search engine](https://doordash.engineering/2024/02/27/introducing-doordashs-in-house-search-engine/)
- [Agentic Multi-Source Grounding for Query Intent — DoorDash](https://arxiv.org/pdf/2603.01486)
