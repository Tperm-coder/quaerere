---
title: Google — Query-Understanding Model Portfolio (usage)
company: google
tags: [company/google, techniques, layer/understand]
---

# Google's Query-Understanding Model Portfolio

Generalized concept: [[llm-query-understanding]] (and its lineage).

- Multiple models, each fired by query need: **RankBrain** (novel queries→concepts), **Neural Matching** (concept linking), **BERT** (word context). MUM more powerful but not in general ranking.
- Not one giant model — a cost-tiered ensemble activated per query complexity.

**quaerere takeaway:** the canonical **fast/slow-path** design — cheap understanding for head queries, heavy models only for hard/novel ones. Protects p99 while enabling query-as-prompt.

## References
- [How Google Search uses AI — Search Engine Land](https://searchengineland.com/how-google-search-uses-ai-446639)
