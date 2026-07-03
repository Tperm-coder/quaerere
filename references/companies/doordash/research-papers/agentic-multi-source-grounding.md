---
title: "Agentic Multi-Source Grounding for Enhanced Query Intent Understanding"
company: doordash
year: 2026
tags: [company/doordash, research-papers, layer/understand, llm, agentic]
---

# Agentic Multi-Source Grounding for Query Intent (DoorDash)

## One-liner
An agentic pipeline where an LLM grounds query intent against **multiple sources** (catalog, KG, behavioral data) before retrieval, improving intent accuracy on complex food-delivery queries.

## Key Ideas
- Intent understanding is a *grounding* problem, not just classification — resolve the query against real catalog/KG evidence.
- Multi-source: combine structured (KG) + behavioral + generative reasoning.
- Reported wins: popular-dish carousel trigger +30%, whole-page relevance +2%, higher conversion.

## Generalized Technique
→ [[llm-query-understanding]] · [[knowledge-graph-query-expansion]]

## Relevance to quaerere
Concrete template for the UNDERSTAND layer producing a grounded [[query-plan]] rather than a rewritten string. "Agentic grounding" = fast/slow-path candidate for tail queries.

## References
- [arXiv 2603.01486 (PDF)](https://arxiv.org/pdf/2603.01486)
