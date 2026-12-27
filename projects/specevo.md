# SpecEvo

**Organization:** National University of Singapore, Hanoi University of Science and Technology
**Year:** 2026
**Status:** Open-sourced ([langkhachhoha/SpecEvo](https://github.com/langkhachhoha/SpecEvo))
**Venue:** arXiv

## Overview

SpecEvo (Speculative Evolution) divides evolutionary program search between small and frontier models. Small models generate almost all candidates and summarize what the search has learned. A frontier model is called at sparse checkpoints, and the kind of change it makes depends on how stagnant the search is.

## Architecture

```
        ┌──────────────────────────────┐
        │ Navigator (frontier model)   │
        │ every 20 evaluations:        │
        │ synthesis, surgical, reframe │
        └──────────────┬───────────────┘
                       │ new program + 5 small-model variants
                       ▼
┌──────────────┐   ┌──────────────────────────┐
│ 4 Speculators│◄─►│ Archive: up to 50 niches │
│ (small model)│   │ History: every attempt   │
└──────▲───────┘   └───────────┬──────────────┘
       │ guidance              │
       │ (35% of prompts)      ▼
       │           ┌──────────────────────────┐
       └───────────┤ Advisor (small model)    │
                   │ every 50 evaluations     │
                   └──────────────────────────┘
```

**Components:**
- **Speculators:** generate candidates in parallel with six variation prompts
- **Navigator:** combines niches when the search progresses, repairs the best program under moderate stagnation, and introduces a new strategy family under strong stagnation
- **Advisor:** rewrites a short note on what works, what is saturated, and which errors recur
- **Archive:** MAP-Elites style, with niches defined by code structure and an embedding of the strategy description, refitted every 50 evaluations

## Key Innovation

**Frontier calls conditioned on the search state.** [LEVI](levi.md) also mixes small and large models, but ties the large model to a fixed role. SpecEvo keeps failed and rejected attempts as evidence, and uses them to guide the small models and to set the scope of each frontier intervention.

## Results

176 tasks: 7 mathematics, 4 systems, 36 from CO-Bench, and 129 from LSR-Synth. Results are averaged over three runs. The default setup is GPT-5 with Qwen3-30B.

| Budget | Benchmark | Result |
|---|---|---|
| 3 hours | CO-Bench | **0.9133** vs 0.8802 for LEVI, the strongest baseline; first on 20 of 36 problems |
| 3 hours | Mathematics and systems | API cost 49.9% to 70.7% below the average of OpenEvolve, GEPA, AdaEvolve, and EvoX, depending on benchmark and frontier model (34% to 85% on individual tasks) |
| 500 model calls | 6 mathematics tasks | Best on five and second on one, with 2.4% of calls to the frontier model |
| 500 evaluations | LSR-Synth | Lower error than six evolutionary baselines on all 8 domain splits; they need 715 to 824 evaluations to match it |

**Limits:**
- The cost saving is relative to systems that use only a frontier model. LEVI costs about the same as SpecEvo in the same runs (for example, $3.40 and $3.37 on circle packing with GPT-5)
- On CO-Bench the 95% confidence interval of the gain over AdaEvolve includes zero
- LLM-SR, a dedicated equation discovery method, has lower error on both biology splits
- Total token use is often higher than for the baselines
- The benchmarks use relatively lightweight evaluators, and candidates can generally be run and scored on CPUs. The method was not tested on tasks with expensive evaluation

## Paper

**"SpecEvo: Speculative Evolution with Large Language Models for Cost-Efficient Scientific Discovery"**
Ha Minh Hieu, Tongyao Zhu, Do Xuan Long, Min-Yen Kan
arXiv: [2610.28706](https://arxiv.org/abs/2610.28706) (October 2026)

## Repository

[langkhachhoha/SpecEvo](https://github.com/langkhachhoha/SpecEvo)

## See Also

- [LEVI](levi.md) -- closest baseline, with fixed roles for small and large models
- [EvoX](evox.md), [GEPA](gepa.md), [OpenEvolve](openevolve.md) -- single-model baselines
- [SwarmEvolve](swarmevolve.md) -- lowers cost through latent reasoning in one small model
- [Combinatorial Optimization](../applications/combinatorial-optimization.md)
- [Mechanism Advantages](../comparisons/mechanism-advantages.md)
