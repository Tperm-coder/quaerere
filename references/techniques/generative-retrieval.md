---
title: Generative Retrieval (GR)
category: retrieval
maturity: emerging
tags: [technique, layer/retrieve, generative, docid]
aliases: [GR, differentiable search index, docid generation]
---

# Generative Retrieval (GR)

## Core Idea
Instead of matching query and document vectors, an autoregressive model *generates the identifier(s)* of relevant documents directly from the query. Corpus knowledge lives in the model's parameters, not an external index.

## Problem It Solves
Dense retrieval's capacity plateaus with vector dimension and it's only locally normalized. GR is globally normalized with (theoretically) unbounded representational capacity, and can encode complex relevance directly.

## How It Works
- Assign each doc a structured identifier (semantic docid / multi-attribute id).
- Train a seq2seq model: query → docid(s).
- Decode with constraints so only valid docids are produced.

## When To Use / Avoid
- Use when: research/experimental; structured-id domains (e-commerce attributes).
- Avoid when: production at scale today — struggles with identifier ambiguity and corpus updates (re-training vs re-indexing).

## Tradeoffs
Corpus updates need retraining/incremental tricks; identifier-ambiguity failures; immature ops story vs ANN.

## Relevance to quaerere
Not the retrieval core yet — but [[backend-as-adapter]] must let a *generative* backend slot in later without touching UNDERSTAND/PLAN/RERANK. Watch, don't bet.

## Used By
- [[pinterest]] (PinRec — generative retrieval for recs) · active academic frontier 2024–2026.

## Related
- [[embedding-based-retrieval]] · [[two-tower-retrieval]]

## References
- [Does Generative Retrieval Overcome the Limitations of Dense Retrieval? (2026)](https://arxiv.org/html/2509.22116v1)
- [PinRec: Unified Generative Retrieval for Pinterest](https://arxiv.org/html/2504.10507v5)
