---
title: "MOPPR — Multi-Objective Personalized Product Retrieval"
company: taobao
year: 2022
tags: [company/taobao, research-papers, layer/rerank, multi-objective]
---

# MOPPR — Multi-Objective Personalized Product Retrieval (2022)

## One-liner
A retrieval/ranking model optimizing **four hierarchical objectives** — relevance, exposure, click, purchase — instead of a single score.

## Key Ideas
- Objectives are ordered: relevance is the floor; purchase is the goal.
- Personalized retrieval from billions of candidates under a business-multi-objective.
- Deployed in Taobao production.

## Generalized Technique
→ [[multi-objective-ranking]] · [[cascade-ranking]]

## Relevance to quaerere
Direct template for the RERANK layer's objective set, with LEARN-layer events mapped to each objective.

## References
- [arXiv 2210.04170](https://arxiv.org/abs/2210.04170)
