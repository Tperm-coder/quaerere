---
title: Event Understanding / Implicit Feedback Modeling
category: events/learning
maturity: proven
tags: [technique, layer/learn, feedback, ltr]
aliases: [implicit feedback, click modeling, behavioral signals]
---

# Event Understanding / Implicit Feedback Modeling

## Core Idea
Turn raw user events (impression, click, dwell, add-to-cart, purchase, abandon, reformulation) into *signals about intent and relevance*, then feed them back into understanding, ranking, and personalization. The loop that makes search improve itself.

## Problem It Solves
Explicit relevance labels are scarce and expensive. Behavior is abundant but noisy and biased (position bias, presentation bias). Modeling it correctly yields cheap, continuous training signal.

## How It Works
- Log events with context; attribute to query/session/user.
- De-bias (e.g. position-bias correction, counterfactual/IPS) — a click at rank 1 ≠ a click at rank 10.
- Aggregate into features (CTR priors, affinities) and labels for [[multi-objective-ranking]] and query-understanding priors.

## When To Use / Avoid
- Use when: you have traffic — essentially always, once live.
- Avoid pitfalls: naive click=relevance without de-biasing corrupts the model.

## Tradeoffs
Bias/feedback loops (rich-get-richer); privacy; delayed signals (purchase); cold-start for new items/users.

## Relevance to quaerere
The LEARN layer — explicitly one of the four things quaerere *owns*. Operates on two clocks: session-time (personalize now) and corpus-time (trends, slang, seasonal intent shifts) feeding the "locale lens" and [[intent-as-distribution]] priors.

## Used By
- [[pinterest]] (engagement-trained retrieval) · [[taobao]] (click/purchase objectives) · [[doordash]] (cross-vertical affinities)

## Related
- [[multi-objective-ranking]] · [[llm-query-understanding]]

## References
- [System Design for Recommendations and Search — Eugene Yan](https://eugeneyan.com/writing/system-design-for-discovery/)
- [DoorDash LLM-assisted personalization framework](https://careersatdoordash.com/blog/doordash-kdd-llm-assisted-personalization-framework/)
