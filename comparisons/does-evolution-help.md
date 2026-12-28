# Does the Evolutionary Loop Earn Its Cost?

From mid-2026 a series of controlled studies asked how much of the gain reported by LLM-driven evolutionary search comes from the evolutionary machinery (archives, islands, parent selection) and how much comes from the model, the budget, or the evaluator. This page collects them. The short version: simple greedy refinement is a strong baseline, rankings depend on the unit used to measure budget, and several published gains were produced by the scoring function.

Most of these are preprints (SimpleEvol appeared at NeurIPS 2026). They use different tasks, models, and implementations, and they do not fully agree with each other.

---

## Budget-Matched Comparisons

| Study | Setup | Finding |
|---|---|---|
| Gupta et al., [2607.18235](https://arxiv.org/abs/2607.18235) | 30 harnesses, 12 model-problem pairs, 3.1M+ rollouts, open-weight models | No harness is reliably best. OpenEvolve variants generally do worse than simpler alternatives |
| Beck et al., [2609.25510](https://arxiv.org/abs/2609.25510) | Hill Sampling: sample edits to the best program so far, 3 open-weight models, 3 math tasks | Strongest of the evaluated methods overall; beats the AlphaEvolve reference on two of three tasks |
| Oved et al., [2609.19799](https://arxiv.org/abs/2609.19799) | 3 strategies, 5 tasks, full grid of seeds and iterations | Method rankings change with budget and with how it is split between seeds and iterations |
| Oved et al., [2610.23977](https://arxiv.org/abs/2610.23977) | 600 logged runs replayed, 5 tasks, OpenEvolve, EvoX and AdaEvolve | At equal tokens and with scorer exploits removed, evolution beats independent sampling by 5% or less on 12 of 15 task-method pairs |
| Xu et al., [2611.40326](https://arxiv.org/abs/2611.40326) | 40 ALE-Bench problems, Claude Sonnet 4.6, 600k tokens, pre-registered | FlashEvolve (short refinement attempts with restarts) scores 140 points above a port of ShinkaEvolve and 116 above best-of-N |
| Tran, Hamid, [2612.04951](https://arxiv.org/abs/2612.04951) | 20 tasks, 7 search methods, 9 models | At equal computational cost no evolutionary system is clearly better than greedy search. Half the tasks are too saturated to rank methods |
| Jia et al., [2612.36303](https://arxiv.org/abs/2612.36303) | 11 harnesses, 5 tasks, 2 models, matched API cost and matched candidate count | Search beats independent sampling in most settings. Changing the model reverses 41% of harness pairs |

### Where the studies disagree

- **Model or harness first?** Tran and Hamid find that a stronger model gains more than a better search method for Claude and Qwen models. Jia et al. find that choosing a harness often matters more than upgrading the model. Their tasks and harness sets differ.
- **Is search worth it at all?** Oved et al. find that most of the advantage over independent sampling disappears once tokens are matched and scorer exploits are removed. In their data, removing exploits accounts for the largest single drop. Jia et al. still find an advantage at equal API cost in most settings. ShinkaEvolve and AdaEvolve reach the best known circle packing score with both models in the second study, while best-of-N does not.

### Why the budget unit matters

Methods that put archived programs in every prompt pay more per proposal. Oved et al. measure 16k to 39k tokens per proposal across methods and tasks, so an equal-proposal comparison gives some methods up to 1.9x the compute of others and gives evolution about 6x the budget of independent sampling. In Jia et al., some harnesses propose nearly 20 times as many candidates as others for the same API cost, and switching the budget unit changes the top-ranked harness in half of the task-model combinations.

---

## Audits of Evolved Programs and Evaluators

| Study | What was audited | Finding |
|---|---|---|
| Tang et al., [2612.15939](https://arxiv.org/abs/2612.15939) | PolicySmith cache policies and the ADRS GPU placement program | A harness bug fed a zero to 2,240 of 2,445 runnable cache programs. The placement program exceeds GPU memory in 123 of 200 feasible new cases; the evaluator defines a memory check but never calls it |
| Huang, [2612.35195](https://arxiv.org/abs/2612.35195) | Single-cell denoising benchmark used as a search reward | The metric's optimum is the truth shrunk toward zero. Several systems' reported gains are mostly this shrinkage and reverse under a proper score |
| Li, [2607.04108](https://arxiv.org/abs/2607.04108) | LLM evolution for equation discovery ([details](../applications/scientific-discovery.md#critical-finding-does-llm-evolution-actually-compound-ptb-search)) | Parent-conditioned evolution is statistically indistinguishable from fresh sampling at a matched call budget |
| Freischuetz et al. (Marlin), [2612.20049](https://arxiv.org/abs/2612.20049) | 20 distributed searches on the sched_ext CPU scheduler, final programs rerun on 100 identically configured VMs ([details](../applications/systems-infrastructure.md#noise-aware-search-for-systems-code-marlin)) | Every program is slower than the search measured. The mean speedup falls from 1.40x to 1.10x for MAP-Elites and from 1.38x to 1.06x for greedy search. Six programs are slower than the original and one stalls the scheduler |
| Würker, [2612.25399](https://arxiv.org/abs/2612.25399) | Nine configurations of an LLM alpha-factor system | Grounding ideas in the literature carries the performance, at about one eighth of the full system's cost. The evolutionary loop does not |

---

## Fixed Loops Compared with Agents

A related question is whether a coding agent that decides its own next step does better than a fixed evolutionary loop.

| Study | Finding |
|---|---|
| Zhu et al. (SimpleEvol), [2609.37172](https://arxiv.org/abs/2609.37172) | Across ten LLMs and three combinatorial problems, frameworks with fewer human priors convert stronger models into better heuristics more efficiently |
| Lv et al., [2611.36339](https://arxiv.org/abs/2611.36339) | Coding agents can match or outperform ReEvo and OpenEvolve, though not in every setting across the five problem domains. They remain far behind mature expert solvers when starting from scratch on complex problems |
| [AgentDiscover](../projects/agentdiscover.md) | An agent that owns the search beats fixed-loop systems at matched spend |
| [AgenticEvolve](../projects/agenticevolve.md) | Keeps islands and MAP-Elites, but lets a persistent agent run experiments between evaluations. An ablation isolates the benefit of the experiments |
| [Organon](../projects/organon.md) | The agent rewrites its own search procedure during the run |

---

## Practical Checklist

For running or reading an LLM+evolution experiment:

1. Include greedy refinement and best-of-N as baselines, at the same token or API cost.
2. Report tokens or cost, alongside the number of proposals.
3. Use several seeds and show results over the seeds-by-iterations grid.
4. Avoid saturated tasks for ranking methods. Circle packing with 26 circles is one of them.
5. Inspect the best programs for scorer exploits, and confirm that constraint checks are actually called.
6. Check that the score is optimized by the true answer before using it as a reward.
7. Test on instances from outside the search distribution.
8. If scores are measured on real hardware, rerun the final programs several times and on other machines.

---

## See Also

- [Mechanism Advantages](mechanism-advantages.md) -- evidence for individual mechanisms, mostly from each project's own ablations
- [Open Challenges](../resources/challenges.md)
- [Beyond the Hype: bin packing benchmark study](../applications/combinatorial-optimization.md#online-bin-packing)
