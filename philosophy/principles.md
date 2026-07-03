---
title: Principles
tags: [philosophy, principles]
---

# Principles

Durable beliefs. Add entries as they're agreed; keep each one tight. Each should link the [[references/techniques/README|techniques]] / [[references/companies/README|companies]] that motivate it.

> [!note] Status: **none formally agreed yet** — brainstorming in progress. Candidates below are proposed, not ratified.

## Proposed (not yet ratified)
- **Query-as-prompt** — the user types intent, not keyword syntax; the engine infers meaning. See [[glossary#Query-as-prompt]].
- **Backend-as-adapter** — retrieval engines (ES/Vespa/vector DB) sit behind an adapter; retrieval concerns never leak into understanding. → [[backend-as-adapter]]
- **QueryPlan is the inter-layer currency** — layers exchange a typed [[query-plan]], not a rewritten string.
- **Intent-as-distribution** — carry top-k weighted intents; defer disambiguation to retrieval+rerank+behavior. → [[intent-as-distribution]]
- **Locale lens** — culture/dialect/trend awareness is a pluggable, per-market layer, not baked into one model.
- **Fast/slow understanding** — cheap cached path for head queries, full LLM understanding for the tail (cf. [[google/techniques/model-portfolio|Google's model portfolio]]).

## References
- Contract index: [[philosophy/README|philosophy]] · Vocabulary: [[philosophy/glossary|glossary]]
