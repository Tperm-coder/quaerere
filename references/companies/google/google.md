---
title: Google — Search Flow
domain: web-search
tags: [company, company/google, domain/web, moc]
---

# Google — Search Flow

> [!info] Folder note / MOC. Sub-notes: [[google/research-papers/README|Research Papers]] · [[google/published-articles/README|Articles]] · [[google/techniques/README|Techniques They Use]] · [[google/misc/README|Misc]].

## Snapshot
Open-web search. Distinctive: a **portfolio of query-understanding models** activated per query complexity — RankBrain, Neural Matching, BERT, (MUM) — layered over classic crawling/indexing/ranking, now fronted by generative **AI Mode/Overviews**.

## Pipeline (mapped to quaerere stages)
- **Understand** — RankBrain (2015, embeds novel queries → concepts), Neural Matching (2018, query↔concept), BERT (2019, word-context). Each fires when the query needs it.
- **Retrieve** — inverted index over the crawled web + semantic signals; Knowledge Graph for entities.
- **Rerank** — many signals combined; DeepRank/BERT for relevance, NavBoost (behavioral) among leaked/known signals.
- **Present/Learn** — AI Overviews synthesize answers; behavioral signals feed ranking.

## What's Worth Stealing
**Model portfolio by query difficulty** — cheap path for head queries, heavier understanding only when the query is novel/ambiguous. Directly informs quaerere's fast/slow-path UNDERSTAND design.

## Techniques They Use
- [[llm-query-understanding]] (BERT/neural matching lineage; AI Mode) → [[google/techniques/model-portfolio|model portfolio usage]]
- [[knowledge-graph-query-expansion]] (Knowledge Graph) · [[event-understanding]] (behavioral signals)

## References
- [How AI powers great search results — Google](https://blog.google/products-and-platforms/products/search/how-ai-powers-great-search-results/)
- [How Google Search uses AI — Search Engine Land](https://searchengineland.com/how-google-search-uses-ai-446639)
- [Google AI Ranking: RankBrain, BERT, DeepRank & NavBoost](https://www.seo-kreativ.de/en/blog/google-ai-ranking-system/)
