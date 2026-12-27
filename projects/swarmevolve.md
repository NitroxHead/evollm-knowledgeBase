# SwarmEvolve

**Organization:** Brown University
**Year:** 2026
**Status:** Open-sourced ([Qile-J/SwarmEvolve](https://github.com/Qile-J/SwarmEvolve))
**Venue:** arXiv

## Overview

SwarmEvolve replaces long text reasoning in evolutionary program search with short latent reasoning. In each round, 450 agents reason in the hidden space of one open-weight model and pass their KV caches to summarizers, which write the new programs. More programs are evaluated per hour on the same GPU.

## Architecture

```
┌────────────────────────────────────────────┐
│ Program archive (scores, logs, errors)     │
└──────┬──────────────────────────────▲──────┘
       │ parent programs              │
       ▼                              │
┌─────────────────────────────┐       │
│ 10 swarms x 45 latent agents│       │
│ 4 refine, 3 hybridize,      │       │
│ 2 explore, 1 fresh start    │       │
│ 40 latent steps per agent   │       │
└──────┬──────────────────────┘       │
       ▼                              │
┌─────────────────────────────┐       │
│ Novelty filter: keep 30     │       │
│ of 45 agents per swarm      │       │
└──────┬──────────────────────┘       │
       │ KV caches                    │
       ▼                              │
┌─────────────────────────────┐  ┌────┴──────┐
│ Summarizer: one program     ├─►│ Evaluator │
│ per swarm, written as text  │  └───────────┘
└─────────────────────────────┘
```

**Components:**
- **Swarms:** each swarm has one focus, and each agent reads at most one parent program
- **Novelty filter:** greedy farthest-point selection on the cosine distance between mean hidden states, with no embedding model or extra LLM call
- **Summarizer:** reads the KV caches of the kept agents, which combines ideas from different parents
- **Parameter tuning agent:** proposes up to 8 single-number edits to the best program per round

## Key Innovation

**Crossover through KV caches.** Agents that studied different parent programs are combined by concatenating their caches, without decoding their reasoning to text. The latent agents of a round take a few seconds in total. The text-based baselines spend 20 to 35 seconds of reasoning per program.

## Results

21 problems (16 from AlphaEvolve, 5 in scientific computing), 60 minutes on one GPU with 8 CPU cores, three seeds. Scores on the AlphaEvolve problems are relative to its published construction. The baselines run in their default configurations. Mean best score:

| Model | SwarmEvolve | OpenEvolve | ShinkaEvolve | CodeEvolve |
|---|---|---|---|---|
| Qwen3 8B | **0.804** | 0.693 | 0.642 | 0.700 |
| Qwen3 14B | **0.837** | 0.771 | 0.686 | 0.739 |
| Qwen3 32B-FP8 | **0.869** | 0.774 | 0.733 | 0.731 |

CodeEvolve here is the system of arXiv:2510.14150, not the Salesforce framework.

- **Throughput with Qwen3 8B:** 734 programs per run, against 158, 99, and 81 for the baselines
- **Time to match:** a median of 4 to 8 minutes with Qwen3 8B to reach the baselines' 60-minute scores
- **Against AlphaEvolve:** with Qwen3 8B it improves on the published constructions for 26 circles in a square and for the second and third autocorrelation inequalities. It matches the best known circle packing (2.635983) and stays behind the best known values on both inequalities

**Limits:**
- The advantage of latent over text reasoning is small when the text is short: 0.804 against 0.796 for 40 tokens and 0.767 for 256 tokens
- Larger swarms help mostly in the first 150 programs. Swarms of 0, 15, 45, and 75 agents end the hour at similar scores
- Hexagon packing, the Heilbronn problems, and the kissing number remain well below AlphaEvolve
- All agents must share one model with standard attention, and KV cache memory grows with the number of agents

## Paper

**"SwarmEvolve: Latent Agent Swarms for Evolutionary Discovery and Optimization"**
Qile Jiang, George Em Karniadakis
arXiv: [2611.08483](https://arxiv.org/abs/2611.08483) (November 2026)

## Repository

[Qile-J/SwarmEvolve](https://github.com/Qile-J/SwarmEvolve)

## See Also

- [OpenEvolve](openevolve.md), [ShinkaEvolve](shinkaevolve.md) -- baselines in the main comparison
- [SpecEvo](specevo.md) -- lowers cost by splitting roles between small and frontier models
- [Mathematics](../applications/mathematics.md#autocorrelation-inequalities)
- [Mechanism Advantages](../comparisons/mechanism-advantages.md)
