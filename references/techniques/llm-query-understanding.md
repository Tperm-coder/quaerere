---
title: LLM Query Understanding (Intent → Structure)
category: understanding
maturity: emerging
tags: [technique, layer/understand, llm, intent]
aliases: [LLM intent extraction, structured query understanding, agentic query understanding]
---

# LLM Query Understanding

## Core Idea
Use an LLM to turn a free-form utterance into structured meaning — intent(s), entities, hard filters, soft preferences — that downstream retrieval can act on. The engine that makes "query-as-prompt" viable.

## Problem It Solves
Classical intent classifiers need fixed taxonomies and break on novel, conversational, or multi-constraint queries. LLMs generalize to unseen phrasings and extract structured constraints ("red running shoes under $80, in stock") in one shot.

## How It Works
- Prompt/instruction-tuned model emits structured JSON (facets, filters, intent distribution).
- Often augmented: RAG over a catalog/KG, tool calls, multi-source grounding ("agentic").
- Distillation to a small model (e.g. Qwen2.5-1.5B) for latency; cache head queries.

## When To Use / Avoid
- Use when: tail/conversational/multi-constraint queries; need structured filters from language.
- Avoid when: p99 latency budget can't absorb it and query is a cacheable head term — use fast path.

## Tradeoffs
Latency + cost; hallucinated constraints; needs guardrails/validation. Mitigate with distillation, caching, fast/slow-path split.

## Relevance to quaerere
This IS the UNDERSTAND layer's engine. Output = the structured [[query-plan]]. Pair with a "locale lens" for dialect/culture. Central to the [[intent-as-distribution]] idea.

## Used By
- [[doordash]] (LLM + KG, agentic grounding) · [[amazon]] (Rufus conversational) · industry-wide shift 2024–2026.

## Related
- [[query-rewriting]] · [[knowledge-graph-query-expansion]] · [[generative-retrieval]]

## References
- [Agentic Multi-Source Grounding for Query Intent — DoorDash](https://arxiv.org/pdf/2603.01486)
- [QUILL: Query Intent with LLMs](https://arxiv.org/pdf/2210.15718)
- [A Unified Structured Query Understanding Framework for Industrial Semantic Search](https://arxiv.org/pdf/2605.27441)
