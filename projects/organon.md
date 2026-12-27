# Organon

**Organization:** Huawei Technologies
**Year:** 2026
**Status:** Open-sourced ([cheikh025/Organon](https://github.com/cheikh025/Organon))
**Venue:** arXiv

## Overview

Organon is an evolutionary program search agent that rewrites its own search procedure while it runs. A single persistent agent analyzes its accumulated history and revises parent selection, variation, population management, diagnostics, memory, and worker coordination. It extends the idea of [EvoX](evox.md), which evolves strategies for a predefined set of search components, to the whole operating stack, including the procedures used to decide on revisions.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  One persistent agent                     │
│                                                          │
│  Search loop (k attempts)      Self-revision             │
│  ┌────────────────────┐        ┌──────────────────────┐  │
│  │ select > vary >    │ results│ inspect history       │  │
│  │ evaluate > survive │───────>│ diagnose bottleneck   │  │
│  └────────────────────┘        │ add / replace /       │  │
│            ▲                   │ withdraw a component  │  │
│            └───────────────────┴──────────────────────┘  │
│                                                          │
│  Persistent: population, scores, lineages, revision log  │
│  Fixed: task evaluator, candidate budget                 │
└──────────────────────────────────────────────────────────┘
```

**Components the agent can edit:**
- **Search loop:** parent selection, variation operators, survival
- **Tools and skills:** including its own diagnostics
- **Memory and context management**
- **Worker coordination**
- **Its own execution loop and instructions**

## Key Innovation

**State-preserving self-revision.** Components can be added, replaced, or withdrawn during a run without losing the population or its history. Revisions happen between bounded search calls, and the official evaluator and candidate budget stay fixed. The agent can also undo its own changes. In one AtCoder run it tried more workers, measured a slowdown, and reverted.

## Results

ALE-Bench Lite, with DeepSeek-V4.1-Flash and 100 candidate attempts per method (mean private score over 10 tasks):

| Method | Mean score |
|---|---|
| ALE-Agent (initialization reference) | 1875.4 |
| OpenEvolve | 1922.6 |
| ShinkaEvolve | 2007.7 |
| EvoX | 2056.3 |
| **Organon** | **2478.6** |

- Best score on all 10 ALE-Bench Lite tasks, 20.5% above EvoX on average
- **KernelBench:** best on 3 of 4 workloads, with speedups up to 1.67x over the strongest competing method. EvoX wins the fourth
- **Mathematical constructions:** best of the four search methods on third-order autocorrelation, behind ShinkaEvolve and EvoX on circle packing, and last on Heilbronn triangles
- **Systems tasks:** small margins on EPLB, LLM-SQL, and Cloudcast; all methods tie on PRISM

**Caveat:** On three tasks (AHC016, AHC046, and third-order autocorrelation) the agent sent 38 of 300 candidates to DeepSeek-V4-Pro. The authors note that it ranks below DeepSeek-V4.1-Flash on independent evaluations.

The agent revised itself on all 21 tasks, first after a median of four candidate attempts.

## Paper

**"Organon: From Evolutionary Search to Recursive Self-Improving Agents for Scientific Discovery"**
Cheikh Ahmed, Zhiyu Zhang, Kun Mao, Yong Zhang, Zirui Zhou
arXiv: [2610.33046](https://arxiv.org/abs/2610.33046) (October 2026)

## Repository

[cheikh025/Organon](https://github.com/cheikh025/Organon)

## Key People

- **Cheikh Ahmed** -- lead author, Huawei Technologies Canada

## See Also

- [EvoX](evox.md) -- evolves the search strategy within a predefined space
- [Darwin Godel Machine](darwin-godel-machine.md) -- self-modifying agents evaluated on coding benchmarks
- [AgentDiscover](agentdiscover.md) -- gives the agent control of the search through a queryable database
- [Competitive Programming](../applications/competitive-programming.md) -- ALE-Bench results
- [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md)
