---
title: Techniques Index
tags: [techniques, index, moc]
---

# techniques

Generalized techniques, concepts, and algorithms — **the core idea, not the implementation**. When you read how a company does something, distill the transferable principle here and record the company-specific usage under that company's `techniques/` folder.

- One file per technique: `<kebab-slug>.md`, following [[references/techniques/TEMPLATE|TEMPLATE]].
- Write so a reader understands *why it works and when to reach for it*, independent of any product.
- Cross-link: list which companies use it and related techniques.

## Index

### Understand
- [[llm-query-understanding]] — utterance → structured intent/entities/constraints.
- [[query-rewriting]] — reformulate/expand to bridge the vocabulary gap.
- [[knowledge-graph-query-expansion]] — entity-link + graph-expand the query.

### Retrieve
- [[embedding-based-retrieval]] — dense semantic recall via vectors + ANN.
- [[two-tower-retrieval]] — dual-encoder, precompute items offline.
- [[generative-retrieval]] — generate doc identifiers directly (emerging).

### Rerank
- [[cascade-ranking]] — multi-stage recall→precision funnel.
- [[cross-encoder-reranking]] — precise query-doc joint scoring on the top-k.
- [[multi-objective-ranking]] — balance relevance/click/purchase/exposure.

### Events / Learning
- [[event-understanding]] — turn implicit feedback into de-biased training signal.
