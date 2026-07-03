---
title: DoorDash — Agentic LLM Grounding (usage)
company: doordash
tags: [company/doordash, techniques, llm, agentic]
---

# DoorDash's Use of Agentic LLM Grounding

Generalized concept: [[llm-query-understanding]].

- LLM grounds intent against multiple sources (KG, catalog, behavior) before retrieval.
- RAG-augmented; targets complex/ambiguous queries.
- Wins: dish-carousel trigger +30%, page relevance +2%.

**quaerere takeaway:** the slow-path branch of a fast/slow UNDERSTAND layer; grounding beats blind rewriting for multi-constraint queries.

## References
- [arXiv 2603.01486](https://arxiv.org/pdf/2603.01486)
