---
title: Glossary
tags: [philosophy, glossary, reference]
---

# Glossary

Shared vocabulary. One meaning per term. Link terms with wikilinks so backlinks show usage.

- **Document** — any searchable unit: product, article, profile, image, etc. Backend-agnostic.
- **Query-as-prompt** — the user types natural intent, not keyword-optimized syntax; the engine infers what they want.
- **Retrieval backend** — an outsourced engine (Elasticsearch, Vespa, vector DB) used only for the recall step. See [[backend-as-adapter]].
- **QueryPlan** — the typed object flowing between layers (intent distribution, entities, hard filters, soft preferences, modality, confidence). See [[query-plan]].
- **Locale lens** — pluggable per-market layer injecting dialect/slang/transliteration/trending entities into understanding.
- **Fast path / slow path** — cheap cached understanding for head queries vs full LLM understanding for the tail.
- **Layers** — UNDERSTAND → PLAN/ROUTE → RETRIEVE → RERANK → PRESENT → LEARN. quaerere owns UNDERSTAND, PLAN, RERANK, LEARN and the contracts between all.

## References
- Contract index: [[philosophy/README|philosophy]] · Beliefs: [[philosophy/principles|principles]]
