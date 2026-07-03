---
title: Companies Index
tags: [companies, index, moc]
---

# companies

What a specific company actually does in its search/retrieval flow. Concrete case studies. For the *transferable* idea behind any technique named here, link to [[references/techniques/README|techniques]].

## Structure (per company)
Each company is a **folder** with a folder-note MOC (`<company>.md`) plus:
- `research-papers/` — one note per peer-reviewed / arXiv paper.
- `published-articles/` — engineering-blog / non-peer-reviewed writeups.
- `techniques/` — how *they* apply a technique; each links to the generalized [[references/techniques/README|technique]].
- `misc/` — talks, patents, teardowns, anything else relevant.

Every technique mentioned should link to its `techniques/` entry (create a stub if missing). Separate **confirmed (published)** from **inferred**.

## Index
- [[doordash/doordash|DoorDash]] — food delivery · KG + LLM understanding, in-house Lucene engine.
- [[alibaba-taobao/alibaba-taobao|Alibaba / Taobao]] — e-commerce · multi-channel retrieval + multi-objective cascade ranking.
- [[pinterest/pinterest|Pinterest]] — visual discovery · learned two-tower retrieval, unified visual embeddings.
- [[amazon/amazon|Amazon]] — e-commerce · COSMO semantic KG + Rufus conversational assistant.
- [[google/google|Google]] — web search · query-understanding model portfolio (RankBrain/BERT/neural matching).
