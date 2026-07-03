---
title: Pinterest — Search Flow
domain: visual-discovery
tags: [company, company/pinterest, domain/visual, moc]
---

# Pinterest — Search Flow

> [!info] Folder note / MOC. Sub-notes: [[pinterest/research-papers/README|Research Papers]] · [[pinterest/published-articles/README|Articles]] · [[pinterest/techniques/README|Techniques They Use]] · [[pinterest/misc/README|Misc]].

## Snapshot
Visual discovery over billions of Pins. Distinctive: **learned two-tower retrieval** trained on engagement (SearchSage), **unified visual embeddings** powering image/camera/"shop the look" search, and early **generative retrieval** (PinRec). Serving via in-house ANN system **Manas**.

## Pipeline (mapped to quaerere stages)
- **Understand** — query representation learned from query↔pin engagement (SearchSage query tower).
- **Retrieve** — [[two-tower-retrieval]]: offline pin-embedding index in Manas, online query embedding → ANN. Multimodal (text + visual).
- **Rerank** — lightweight scoring towers then heavier ranking; moving "beyond two towers" for ads.
- **Events/Learning** — embeddings trained directly on engagement feedback → tight [[event-understanding]] loop.

## What's Worth Stealing
Learn the query representation *from behavior*, and unify embeddings across surfaces so one model serves many search entry points. Multimodal by design — relevant to quaerere's "document = image/anything".

## Techniques They Use
- [[two-tower-retrieval]] → [[pinterest/techniques/searchsage|SearchSage usage]]
- [[embedding-based-retrieval]] · [[generative-retrieval]] (PinRec) · [[event-understanding]]

## References
- [SearchSage: Learning Search Query Representations](https://medium.com/pinterest-engineering/searchsage-learning-search-query-representations-at-pinterest-654f2bb887fc)
- [Establishing a Large Scale Learned Retrieval System](https://medium.com/pinterest-engineering/establishing-a-large-scale-learned-retrieval-system-at-pinterest-eb0eaf7b92c5)
- [Unifying visual embeddings for visual search](https://medium.com/pinterest-engineering/unifying-visual-embeddings-for-visual-search-at-pinterest-74ea7ea103f0)
- [PinRec: Unified Generative Retrieval (arXiv 2504.10507)](https://arxiv.org/html/2504.10507v5)
