---
title: Multi-Objective Ranking
category: ranking
maturity: proven
tags: [technique, layer/rerank, ranking, personalization]
aliases: [multi-objective, multi-task ranking, MOPPR]
---

# Multi-Objective Ranking

## Core Idea
Optimize ranking against several objectives at once — relevance, click, conversion/purchase, exposure/diversity — rather than a single relevance score. Reflects that "best result" is a business+user tradeoff, not one number.

## Problem It Solves
Ranking purely for relevance ignores conversion; ranking purely for revenue tanks trust. Multi-objective models balance competing goals explicitly, often hierarchically.

## How It Works
- Multi-task model with heads per objective, or a weighted/lexicographic combination.
- Taobao's MOPPR uses four hierarchical objectives: relevance → exposure → click → purchase.
- Weights tuned online (A/B, bandits) against north-star metrics.

## When To Use / Avoid
- Use when: multiple stakeholder goals (marketplace: buyers, sellers, platform).
- Avoid when: single clear objective — added complexity isn't worth it.

## Tradeoffs
Objective weighting is political + hard to tune; conflicting gradients; harder to debug regressions.

## Relevance to quaerere
Lives in RERANK, fed by the LEARN layer's event understanding (which events map to which objective). quaerere owns the objective definitions; the scoring model can be outsourced.

## Used By
- [[taobao]] (MOPPR) · [[doordash]] (relevance + conversion + affinity)

## Related
- [[cascade-ranking]] · [[event-understanding]]

## References
- [Multi-Objective Personalized Product Retrieval in Taobao Search (arXiv 2210.04170)](https://arxiv.org/abs/2210.04170)
