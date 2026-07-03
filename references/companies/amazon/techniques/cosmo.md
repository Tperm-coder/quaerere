---
title: Amazon — COSMO Semantic KG (usage)
company: amazon
tags: [company/amazon, techniques, knowledge-graph]
---

# Amazon's Use of a Semantic Knowledge Graph (COSMO)

Generalized concept: [[knowledge-graph-query-expansion]].

- COSMO reads **structured backend attributes** (not marketing copy) to decide which products can answer a query.
- Products ranked by "semantic probability" of answering; Rufus surfaces a few.
- Consequence: products with incomplete attributes are invisible → data quality gates recall.

**quaerere takeaway:** ground on structured attributes, and treat document-attribute completeness as a first-class recall lever.

## References
- [Amazon's Rufus AI Patent, Explained](https://www.retailmediabreakfastclub.com/amazons-rufus-ai-patent-explained-2/)
