# Applied Results: Recommendation & Advertising

Papers where LLM+evolution methods designed recommendation models or bidding policies, including results from live traffic.

---

## Auto-Bidding Policies (ADAGE)

**Problem:** Advertisers' bids must be set in sequence under a limited budget, and developing good policies takes substantial manual work.

**Approach:** ADAGE evolves a blueprint graph, which links a design description to a computation graph, in place of raw source code. A wiki collects what each search branch learned so that later candidates can reuse it.

| Metric | Result |
|---|---|
| Total gross merchandise value (GMV), offline | 3.1% above the task baseline |
| Environment model, mean absolute error | 28.3% lower |
| 11-day online A/B test | ROI **+3.25%**, GMV **+6.67%** |

**Status:** The authors, who are from Alibaba's Taobao & Tmall Group and collaborating institutions, report that the policy was deployed to 100% of production traffic after the test.

**Paper:** Zuo, Zhao, Wu, et al., "ADAGE: Automated Discovery of Auto-Bidding via Blueprint Graph Evolution with a Wiki Knowledge Base," arXiv:[2612.10949](https://arxiv.org/abs/2612.10949), KDD 2027.

---

## Generative Recommendation Pipelines (TGR-EvoDAG)

**Problem:** Generative recommenders are built from cascaded stages (tokenization, pre-training, alignment). A change to an early stage can look worse until later stages adapt, and retraining costs differ by stage.

**Approach:** Code evolution is organized as a directed acyclic graph, so branches can be kept and merged. The search plans GPU cost by stage and adapts downstream stages before rejecting an upstream change.

| Metric | Result |
|---|---|
| Amazon Office Products (public), offline | Up to 37.4% better than the strongest non-evolutionary baseline, and 6.8% to 16.0% better than the strongest evolutionary one, depending on the metric |
| Tencent media platform, offline Hit@1 | 12.16% relative improvement |
| 14-day online A/B test on 5% of live traffic | Click-through rate **+0.40%**, statistically significant |

**Paper:** He, Zhu, Li, et al., "TGR-EvoDAG: A DAG-based Multi-Agent Code Evolution Framework for Generative Recommendation on Tencent," arXiv:[2610.32326](https://arxiv.org/abs/2610.32326), 2026.

**Method:** Both papers compare against [AlphaEvolve](../projects/alphaevolve.md)-style program evolution. ADAGE uses a graph to represent each candidate, and TGR-EvoDAG uses a graph to organize the search.

---

## Summary

| Problem | Method | Key Achievement |
|---|---|---|
| Auto-bidding | ADAGE | +6.67% GMV online; deployed to all production traffic |
| Generative recommendation | TGR-EvoDAG | +0.40% click-through rate in a live test |
