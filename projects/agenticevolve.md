# AgenticEvolve

**Organization:** University of Chinese Academy of Sciences and collaborators
**Year:** 2026
**Status:** Open-sourced ([pengzy-cosmo/AgenticEvolve](https://github.com/pengzy-cosmo/AgenticEvolve))
**Venue:** arXiv (submitted to IEEE)

## Overview

AgenticEvolve keeps the standard structure of evolutionary program search (islands, a MAP-Elites archive, migration) but runs each island as a persistent LLM agent. Between formal evaluations the agent writes and executes its own analysis scripts on the candidate program. A matched configuration without those experiments measures how much they contribute.

## Architecture

```
 Island 1         Island 2         Island 3
┌────────────┐   ┌────────────┐   ┌────────────┐
│ persistent │   │ persistent │   │ persistent │
│ agent      │   │ agent      │   │ agent      │
│  edit      │   │            │   │            │
│  analyze ◄─┼── optional experiments, not scored
│  commit    │   │            │   │            │
└─────┬──────┘   └─────┬──────┘   └─────┬──────┘
      └───────ring migration of elites──┘
                       │
              ┌────────▼─────────┐
              │ Hidden evaluator │
              │ + MAP-Elites     │
              │   archive        │
              └──────────────────┘
```

## Key Innovation

**Experiments between evaluations.** Most systems generate each candidate in one model request from parent programs and scores. Here the agent can generate test instances, measure program behavior, and fit parameters before spending an evaluation. The evaluator and its hidden inputs are kept out of the scripts' working directory. This is a protocol-level restriction checked by audit, not an operating-system sandbox.

## Results

Mean over five runs per setting, lower is better:

| Task | Model | AgenticEvolve | Without experiments | OpenEvolve |
|---|---|---|---|---|
| Online bin packing (excess %) | DeepSeek | **3.42** | 5.54 | 5.74 |
| Online bin packing (excess %) | GLM | **4.46** | 6.30 | 5.54 |
| Online bin packing (excess %) | Qwen | **3.70** | 5.98 | 6.13 |
| Dynamic job shop | DeepSeek | **0.840** | 0.970 | 0.911 |
| Dynamic job shop | GLM | **0.847** | 0.928 | 0.931 |
| Dynamic job shop | Qwen | **0.820** | 0.981 | 0.978 |

- Not every difference is statistically significant with five runs (for example, against OpenEvolve with GLM on bin packing, p = 0.10)
- Cost per run is higher than OpenEvolve with GLM and Qwen, and lower with DeepSeek
- On twelve LLM-SRBench equation discovery problems it recovers the true structure of more equations than PySR, LLM-SR, and SR-Scientist
- **Cosmology:** a follow-up found dozens of single-field inflation potentials that produce asteroid-mass primordial black hole dark matter under both Planck and ACT DR6 constraints on the spectral index

## Papers

**"AgenticEvolve: Evolutionary Program Search with Persistent Language Model Agents that Design and Run Experiments"**
Ze-Yu Peng, Qing-Yu Lan, Zhan-He Wang, Jun Zhang, Yun-Song Piao
arXiv: [2610.31326](https://arxiv.org/abs/2610.31326) (October 2026)

**"Agentic program search for primordial black hole models in single-field inflation"**
Ze-Yu Peng, Qing-Yu Lan, Zhan-He Wang, Gen Ye, Jun Zhang, Yun-Song Piao
arXiv: [2612.03968](https://arxiv.org/abs/2612.03968) (December 2026)

## Repository

[pengzy-cosmo/AgenticEvolve](https://github.com/pengzy-cosmo/AgenticEvolve)

## Key People

- **Ze-Yu Peng** -- lead and corresponding author

## See Also

- [OpenEvolve](openevolve.md) -- baseline run with the same number of islands and the same MAP-Elites features
- [AgentDiscover](agentdiscover.md), [Organon](organon.md) -- agents with more control over the search
- [Combinatorial Optimization](../applications/combinatorial-optimization.md), [Scientific Discovery](../applications/scientific-discovery.md#cosmology-cmbevolve--cosmoevolve)
- [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md)
