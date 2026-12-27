# Survey Papers and Resources

## Comprehensive Surveys

### 1. Evolutionary Computation and Large Language Models: A Survey (2025)
- **arXiv:** [2505.15741](https://arxiv.org/abs/2505.15741)
- **Journal:** Computer Science Review, Volume 63, Part A, 2027
- **Scope:** Broad survey covering both directions of LLM+EA integration
- **Year:** 2025

### 2. Evolutionary Computation in the Era of Large Language Models: Survey and Roadmap (2024)
- **arXiv:** [2401.10034](https://arxiv.org/abs/2401.10034)
- **Scope:** Covers EC enhanced by LLMs and LLMs enhanced by EC
- **Year:** 2024

### 3. A Systematic Survey on Large Language Models for Evolutionary Optimization (2025)
- **arXiv:** [2509.08269](https://arxiv.org/abs/2509.08269)
- **Journal:** IEEE CIM (accepted)
- **Scope:** Systematic review of LLMs in evolutionary optimization
- **Year:** 2025

### 4. When Large Language Models Meet Evolutionary Algorithms (2024)
- **DOI:** [10.34133/research.0646](https://spj.science.org/doi/10.34133/research.0646)
- **Journal:** Science Partner Journals - Research
- **Scope:** Overview of the intersection of LLMs and EAs
- **Year:** 2024

### 5. Large Language Models as Evolutionary Optimizers (2024)
- **arXiv:** [2310.19046](https://arxiv.org/abs/2310.19046)
- **Venue:** CEC 2024
- **Scope:** Focused on LLMs as optimization tools
- **Year:** 2024

### 6. A Survey on LLM-based Automated Heuristic Design (2024)
- **Scope:** Focused specifically on heuristic generation
- **Year:** 2024

## Adjacent Surveys: Self-Improving Agents (2026)

These survey the broader "self-evolving / self-improving agent" literature, of which LLM+evolution code-evolution frameworks are one branch.

### Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops (2026)
- **arXiv:** [2607.07663](https://arxiv.org/abs/2607.07663)
- **Scope:** Surveys 1,250 arXiv papers (2024-2026) along two axes -- *what* the system improves (deployment behavior, policy, evaluator, or the research process) and the degree of loop closure. Separates convergent "bounded self-refinement" from open-ended recursive self-improvement, and orders self-evaluation signals into a verification hierarchy (formal verifiers strongest → intrinsic self-assessment weakest). Directly relevant framing for where evolutionary loops sit.
- **Year:** 2026

### Self-Improvements in Modern Agentic Systems: A Survey (2026)
- **arXiv:** [2607.13104](https://arxiv.org/abs/2607.13104)
- **Authors:** Ren, Chen, Guo et al. (incl. Mingchen Zhuge, Jürgen Schmidhuber)
- **Scope:** Frames a modern agent as a foundation model coupled to an operational scaffold (prompts, memory, tools, control logic) and formalizes self-improvement as a self-induced update operator over parameters or scaffold. Organizes prior work by update target and driving signal. Companion list: [Awesome-Self-Improving-Agents](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents).
- **Year:** 2026

## Curated Resource Lists

### LLM4EC GitHub Repository
- **URL:** [github.com/wuxingyu-ai/LLM4EC](https://github.com/wuxingyu-ai/LLM4EC)
- **Description:** Curated list of papers on LLMs for evolutionary computation

### Awesome-LLM-Evolution
- Search GitHub for community-maintained lists tracking papers in this area

## Methodology and HCI Studies

### Intentmaking and Sensemaking: Human Interaction with AI-Guided Mathematical Discovery (2026)
- **arXiv:** [2605.05921](https://arxiv.org/abs/2605.05921)
- **Authors:** Bäuerle, Connors, Novikov, Wagner, Vũ, Viegas, Wattenberg, Dixon (Google DeepMind)
- **Scope:** Formative user study with 11 expert mathematicians using AlphaEvolve. Identifies an "intentmaking" workflow -- iteratively discovering, defining, and refining experimental goals through system interaction. Proposes design implications for AI-for-science tools that move beyond the question/answer model.
- **Year:** 2026

### ResearchEVO: End-to-End Algorithm Evolution + Documentation (2026)
- **arXiv:** [2604.05587](https://arxiv.org/abs/2604.05587)
- **Scope:** Bi-dimensional co-evolution (logic + architecture) coupled with sentence-level RAG paper writing. Demonstrated on Quantum Error Correction (real Google quantum hardware data) and Physics-Informed Neural Networks; produces compilable LaTeX with zero fabricated citations.
- **Year:** 2026

### Rethinking Code Similarity for Automated Algorithm Design with LLMs (2026)
- **arXiv:** [2603.02787](https://arxiv.org/abs/2603.02787)
- **Venue:** ICLR 2026
- **Scope:** Proposes BehaveSim, an algorithmic-similarity measure based on problem-solving trajectories (DTW alignment of intermediate solutions). Integrating into FunSearch/EoH promotes behavioral diversity and improves LLM-AAD across three AAD tasks.
- **Year:** 2026

## Foundational Papers

These papers established the core concepts:

| Paper | Year | Key Contribution |
|---|---|---|
| [ELM](https://arxiv.org/abs/2206.08896) | 2022 | First formal proposal of LLMs as mutation operators |
| [FunSearch](https://doi.org/10.1038/s41586-023-06924-6) | 2023 | First mathematical discovery via LLM+evolution |
| [OPRO](https://arxiv.org/abs/2309.03409) | 2023 | LLMs as general-purpose optimizers |
| [Language Model Crossover](https://arxiv.org/abs/2302.12170) | 2023 | Formalized LLM as crossover operator |
| [AlphaEvolve](https://arxiv.org/abs/2506.13131) | 2025 | Full-scale production impact |

## Key Venues

Papers in this field are published across:

- **Top ML venues:** NeurIPS, ICML, ICLR
- **Nature family:** Nature, Nature Machine Intelligence
- **Evolutionary computation:** GECCO, IEEE TEVC, ACM TELO
- **AI journals:** arXiv (cs.AI, cs.NE, cs.LG)
