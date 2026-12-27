# AgentDiscover

**Organization:** Texas A&M University
**Year:** 2026
**Status:** Open-sourced ([mhdfb/AgentDiscover](https://github.com/mhdfb/AgentDiscover))
**Venue:** arXiv

## Overview

AgentDiscover replaces the fixed evolutionary loop with a coding agent that plans the search itself. Every attempt is stored in a graph database of ideas, candidates, and lineage. The selection rules of MAP-Elites and Monte Carlo tree search each become a single query, which the agent can use, combine, or ignore.

## Architecture

```
            ┌───────────────────────────┐
            │  Coding agent (sandbox)    │
            │  plans, experiments, edits │
            └──┬─────────────────────▲──┘
        submit │                     │ score + steering message
               ▼                     │
            ┌───────────────────────────┐
            │  Server                    │
            │  isolated evaluator        │
            └──┬─────────────────────▲──┘
        record │                     │ query
               ▼                     │
            ┌───────────────────────────┐
            │  Graph database            │
            │  ideas, candidates, lineage│
            └───────────────────────────┘
```

**Components:**
- **Search agent:** uses its context as working memory and runs its own experiments before submitting
- **Graph database:** long-term memory that outlives each agent session
- **Server:** scores candidates away from the agent's sandbox and returns a steering message after each submission
- **Meta agent (optional):** reads past sessions and writes skills for later ones

## Key Innovation

**Search strategy as a query.** With ideas and lineage explicit in the database, "best candidate per idea" (MAP-Elites) or "visit counts over lineage" (tree search) is one query. The agent chooses the strategy during the run. Sessions are periodically restarted with a fresh context, which limits cost and helps the agent find new ideas.

## Results

Five past AtCoder heuristic contests, Claude Opus 5, equal spend per contest. Ranks are among the original contestants:

| Contest | OpenEvolve | EvoX | CORAL | AgentDiscover |
|---|---|---|---|---|
| AHC006 | 1st | 4th | 1st | 1st |
| AHC012 | 5th | 9th | 1st | 1st |
| AHC015 | 15th | 4th | 4th | 1st |
| AHC025 | 37th | 21st | 2nd | 1st |
| AHC041 | 10th | 31st | 1st | 1st |

When submissions made after the contests are included, AgentDiscover ranks between 1st and 5th on these five.

- Would also have placed first in AHC039 and AHC058
- **First autocorrelation inequality:** upper bound improved to 1.50274 (web search was enabled for this task)
- **Eleven systems and math tasks:** matches or exceeds every baseline using the same model (Claude Opus 4.6, at most 100 candidates)
- **Evaluator flaws:** the authors found that several evaluators used in prior work can be exploited, and they publish corrections

## Paper

**"AgentDiscover: Autonomous Discovery with Minimal Search Scaffolding"**
Mahdi Farahbakhsh, Ilan Sela, Fatemeh Doudi, Vishnu Teja Kunde, Krishna Narayanan, Jean-Francois Chamberland, Dileep Kalathil
arXiv: [2610.05334](https://arxiv.org/abs/2610.05334) (October 2026)

## Repository

[mhdfb/AgentDiscover](https://github.com/mhdfb/AgentDiscover)

## Key People

- **Mahdi Farahbakhsh** -- lead author
- **Dileep Kalathil** -- senior author, Texas A&M University

## See Also

- [Organon](organon.md) -- agent that rewrites its own search procedure
- [AgenticEvolve](agenticevolve.md) -- keeps the evolutionary loop and adds agent-run experiments
- [Competitive Programming](../applications/competitive-programming.md)
- [Mathematics](../applications/mathematics.md#autocorrelation-inequalities)
- [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md)
