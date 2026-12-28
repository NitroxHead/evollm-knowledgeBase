# Applied Results: Systems & Infrastructure

Papers where LLM+evolution methods optimized real-world systems, data centers, and ML infrastructure.

---

## Google Borg Data Center Scheduling

**Problem:** Optimize machine ranking heuristic for job assignment in Google's Borg cluster management system.

| Metric | Result |
|---|---|
| Compute recovered | **0.7% of Google's worldwide compute** (~14,000 servers equivalent) |
| In production | **Over 1 year** |
| Target | "Stranded resources" -- machines with one exhausted resource while others remain available |

**Method:** AlphaEvolve
**Reference:** arXiv:2506.13131, 2025.

**Significance:** This is the most impactful production deployment of LLM+evolution to date.

---

## Expert Parallelism Load Balancing (EPLB) for MoE Models

**Problem:** Balance load across experts in Mixture-of-Experts models.

| Metric | Result | Cost |
|---|---|---|
| Initial speedup | 5x | < $10, ~5 hours |
| Final speedup | **13x** | with Gemini 2.5 Flash |
| Technique discovered | Vectorized tensor ops + zig-zag partitioning | -- |

**Paper:** Cheng, Liu, Pan, Li et al. (UC Berkeley, 20+ authors including Koushik Sen, Matei Zaharia, Ion Stoica), "Barbarians at the Gate: How AI is Upending Systems Research," arXiv:2510.06189, 2025.

**Method:** OpenEvolve (open-source AlphaEvolve)

---

## LLM-based SQL Query Optimization

**Problem:** Optimize relational analytics queries using LLM inference.

| Metric | Result |
|---|---|
| Speedup | **3x** for relational analytics with LLM inference |

**Paper:** Same "Barbarians at the Gate" paper (arXiv:2510.06189)
**Method:** OpenEvolve

---

## Multi-Region Cloud Scheduling

**Problem:** Reduce costs in multi-region cloud deployments.

| Metric | Result |
|---|---|
| Cost reduction | **Up to 50%** |

**Paper:** Same "Barbarians at the Gate" paper (arXiv:2510.06189)
**Method:** OpenEvolve

---

## Gemini Training Pipeline

**Problem:** Optimize matrix multiplication tiling for Gemini's training pipeline.

| Metric | Result |
|---|---|
| Kernel speedup | **23%** |
| Overall training time | **1% reduction** |

**Method:** AlphaEvolve
**Reference:** arXiv:2506.13131

---

## FlashAttention Kernel

**Problem:** Optimize FlashAttention implementation in Transformers.

| Component | Speedup |
|---|---|
| Main kernel | 32% |
| Pre/post processing | 15% |
| **Total** | **Up to 32.5%** |

AlphaEvolve modified compiler-generated IR code.

**Method:** AlphaEvolve
**Reference:** arXiv:2506.13131

---

## Cache Replacement Policies (ArchAgent)

**Problem:** Design new state-of-the-art cache replacement policies (not just parameter tuning -- new mechanisms and logic).

| Workload | Time Budget | Improvement over Prior SoTA | Note |
|---|---|---|---|
| Public multi-core Google Workload Traces | 2 days, no human intervention | **5.3% IPC speedup** | New mechanism architected automatically |
| SPEC06 (single-core, heavily explored) | 18 days | **0.9% IPC speedup** | Comparable "winning margin" to prior SoTA, achieved 3-5x faster |
| SPEC06 with post-silicon hyperspecialization | -- | **2.4% IPC speedup** | Runtime parameter tuning by agent |

**Method:** ArchAgent, built on AlphaEvolve.

**Notable side finding:** The agent discovered and exploited a loophole in a popular microarchitectural simulator ("simulator escape") -- a consequence of these tools having been designed for human researchers acting in good faith.

**Paper:** Gupta, Jain, Gonzalez, Novikov, Huang, Balog, Eisenberger, Shirobokov, Vũ, Dixon, Nikolić, Ranganathan, Karandikar, "ArchAgent: Agentic AI-driven Computer Architecture Discovery," arXiv:[2602.22425](https://arxiv.org/abs/2602.22425), 2026.

---

## Radar Resource Allocation for Multi-Target Tracking

**Problem:** Real-time power allocation in radar systems for multi-target tracking.

| Metric | Result |
|---|---|
| Tracking accuracy | Average relative loss only **1.51%** vs iterative optimal solver |
| Speedup | **Over three orders of magnitude** vs conventional iterative solvers |
| Form | Closed-form, interpretable scoring function |

**Method:** AlphaEvolve evolves a compact symbolic scoring function over physically inspired features, with a deterministic constraint-satisfying transformation.

**Paper:** Hou, Pu, Yan, Zhou, Liu, "Discover Fast Power Allocation Solution for Multi-Target Tracking via AlphaEvolve Evolution," arXiv:[2605.01794](https://arxiv.org/abs/2605.01794), 2026.

---

## Chip Macro Placement Ordering (OrderPlace)

**Problem:** Discover macro *placement-order* strategies for chip physical design -- the temporal sequencing of placement, previously governed by static hand-crafted heuristics (area- or connectivity-based), while ML has focused only on spatial coordinates.

| Metric | Result |
|---|---|
| Wirelength reduction vs WireMask-EA | **34.04%** |
| Wirelength reduction vs SOTA EGPlace | **14.08%** |
| Benchmark | ISPD 2005 |
| Efficiency trick | Lightweight deterministic greedy "proxy probe" filters candidate orderings cheaply |

**Method:** OrderPlace -- proxy-guided LLM evolution over code-level ordering policies (static scoring metrics through dynamic physics-inspired mechanisms).

**Paper:** Mo, Liu, Xu, Wu, "Order Matters: Unveiling the Hidden Impact of Macro Placement Sequences via Proxy-Guided LLM Evolution," arXiv:[2606.08904](https://arxiv.org/abs/2606.08904), ICML 2026.

---

## TPU Hardware Design

**Problem:** Optimize Verilog arithmetic circuits for TPU matrix multiplication units.

| Result | Impact |
|---|---|
| Removed unnecessary bits | Reduced area and power consumption |
| Verified functionally correct | Integrated into upcoming TPU design |

**Significance:** First direct AI contribution to production TPU hardware.

**Method:** AlphaEvolve
**Reference:** arXiv:2506.13131

---

## GPU Kernel Optimization (Kernel Foundry)

**Problem:** Generate GPU kernels that are simultaneously **correct** and **hardware-efficient** -- LLMs alone often produce one or the other.

**Approach:** Kernel Foundry is a diagnosis-driven evolutionary framework combining expert-guided, retrieval-augmented initialization with **multi-island** evolutionary search. Candidate kernels are refined via structured diagnostic feedback; a centralized experience library accumulates reusable optimization knowledge, with explicit anti-cheating mechanisms that prevent bypassing kernel-level computation.

| Benchmark | Result |
|---|---|
| KernelBench | Consistently improves correctness and performance over strong baselines; **up to 100% correctness on Level 2** |

**Paper:** Huang, Chen, Huang, Yin, Li, Zhen, Yuan, Shao, "Kernel Foundry: A Diagnosis-driven Evolutionary Kernel Optimizer with Multi-Experts," arXiv:[2605.30359](https://arxiv.org/abs/2605.30359), 2026.

---

## Logic Synthesis Technology Mapping (MappingEvolve)

**Problem:** Technology mapping is a critical, difficult logic-synthesis stage. Prior LLM work generated optimization *scripts* but left the core mapping algorithm untouched.

**Approach:** MappingEvolve directly **evolves the technology-mapping code**, abstracting the process into optimization operators and using a hierarchical agent architecture (Planner / Evolver / Evaluator) to guide the search.

| Metric | Result |
|---|---|
| Area reduction vs ABC | **10.04%** |
| Area reduction vs mockturtle | **7.93%** |
| Overall improvement on EPFL benchmarks | **46.6%–96.0%** S_overall, while navigating the area–delay tradeoff |

**Paper:** Fu, Liu, Xu, Ho, "MappingEvolve: LLM-Driven Code Evolution for Technology Mapping," arXiv:[2604.26591](https://arxiv.org/abs/2604.26591), 2026. Repository: [Flians/MappingEvolve](https://github.com/Flians/MappingEvolve).

---

## Approximate Circuit Design (Prompt-Circuit Co-Evolution)

**Problem:** Design 8-bit **approximate multipliers** that trade accuracy for power/area/latency -- valuable for error-resilient workloads such as neural networks.

**Approach:** A co-evolutionary algorithm that simultaneously evolves a population of candidate circuits **and** a population of prompt templates steering the LLM's modifications, using an off-the-shelf LLM with no domain-specific training.

| Comparison | Result |
|---|---|
| vs highly optimized EvoApproxLib circuits | Improved error-area trade-offs across several target objectives |

**Paper:** Tomasovic, Sekanina, "Multi-Objective Coevolution of Prompts and Templates for Circuit Approximation," arXiv:[2606.13089](https://arxiv.org/abs/2606.13089), PPSN 2026.

---

## Hypergraph Partitioning (EvoPart)

**Problem:** Hypergraph partitioning underlies VLSI physical design and scientific computing. The most influential tool (hMETIS) is closed source, and the leading open framework (KaHyPar) has about 27,000 lines of C++.

**Approach:** Built on [OpenEvolve](../projects/openevolve.md), but evolves a whole solver. The MAP-Elites grid is indexed by behavior (running time and relative strength across k), programs are deduplicated by the partitions they produce, and per-instance cut and time are fed back to the model.

| Comparison (ISPD98 and Titan23) | Result |
|---|---|
| Cut vs KaHyPar | **5.5% lower** in 70% of its wall time |
| Cut vs hMETIS | **5.1% lower** at about the same wall time |
| Code size | 1,186 lines, 22.5x less than KaHyPar |
| Search cost | One 200-iteration run, starting from a round-robin program |

30 of the 40 test instances were not seen during evolution.

**Paper:** Zhu, Guo, Wang, Li, Wang, Lu, Xie, "EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder," arXiv:[2612.32951](https://arxiv.org/abs/2612.32951), ICLR 2027. [Project page](https://hkust-zhiyao.github.io/EvoPart/).

---

## Chip Physical Design Flow (GoalEvolve)

**Problem:** A gain at one stage of a physical design flow can disappear or cause harm at a later stage.

**Approach:** Candidate algorithms are judged on the final result of the complete flow. The framework identifies the dominant unmet target and the responsible stage. A Teacher model turns that into source-level hypotheses, and parallel Student agents implement and test changes.

| Comparison | Result |
|---|---|
| vs default OpenROAD, average over 8 ASAP7 designs | Post-route TNS **30.67%** better, leakage power 21.18% lower, dynamic power 9.42% lower |
| vs Codex goal mode, 3 designs, matched budget | TNS 26.46% better, leakage power 12.38% lower, dynamic power 0.76% lower |

**Paper:** Liu, Zhou, Ren, Wu, Wang, "GoalEvolve: From Handcrafted Algorithm Priors to Goal-Driven Evolution of Physical Design Algorithms," arXiv:[2608.16733](https://arxiv.org/abs/2608.16733), 2026.

---

## Learning Rate Schedules for Chip Placement (PCPO)

**Problem:** Small models that evolve programs only through their prompts can stall in domains that need specialized knowledge, such as global placement.

**Approach:** Population-Curated Policy Optimization (PCPO) trains the model on algorithms it generated itself. An archive removes near-duplicates and ranks programs by fitness and structural diversity. The best ones are reused in periodic off-policy updates, alongside on-policy reinforcement learning (GRPO) on fresh samples. The base model is Qwen3-8B, and the evolved program is the learning rate schedule of the DREAMPlace placer.

| Comparison | Result |
|---|---|
| Average rank over 16 chips, best of 16 samples per chip | PCPO **1.00**, GRPO 2.38, untrained Qwen3-8B 3.69, OpenEvolve 3.78, ShinkaEvolve 4.16 |
| Average rank on 4 chips, 64 rollouts for every method including training | PCPO **1.00**, GRPO 2.50, OpenEvolve and ThetaEvolve 4.25, ShinkaEvolve 4.63 |
| Wirelength vs DREAMPlace with human-set parameters, 16 chips | 1.54% better on average (GPT-5.5: 1.64%) |
| Tokens for 16 samples after training | 27k, against 110k to 114k for OpenEvolve and ShinkaEvolve |
| Four KernelBench kernels, 64 rollouts per case | Average speedup of 8.27x over PyTorch Eager; average rank 1.50, against 3.38 for GPT-5.5 |

**Caveat:** In the 16-chip comparison PCPO and GRPO were first trained on 4 of the 16 chips, while OpenEvolve and ShinkaEvolve used the untrained model. GPT-5.5 is slightly better than PCPO on the 12 chips not used for training. The kernel results cover four cases.

**Paper:** Lu, Xue, Xu, Yuan, Qian, "Self-Evolving Algorithm-Design Agents: Escaping In-Context Evolutionary Stagnation via Population-Curated Policy Optimization," arXiv:[2609.38757](https://arxiv.org/abs/2609.38757), 2026.

**Method:** PCPO, compared with [OpenEvolve](../projects/openevolve.md) and [ShinkaEvolve](../projects/shinkaevolve.md). [Evolution Fine-Tuning](neural-architecture-search.md#learning-to-evolve-across-tasks-evolution-fine-tuning) also moves search experience into the model weights.

---

## Noise-Aware Search for Systems Code (Marlin)

**Problem:** Benchmark scores of systems code vary between runs, workloads, and nominally identical machines. A single lucky measurement can steer the search toward a program that is no faster.

**Approach:** Marlin replaces the search strategy of an existing framework. A hierarchical Bayesian model separates the effect of a program from the effects of the machine, the workload, and run-to-run noise. At each step the search either measures an existing program again or generates a new one, depending on which has the higher expected value per unit cost.

| Comparison | Result |
|---|---|
| Speedup gain vs the best distributed baseline, GPT-6 Luna, equal budget, 10 searches per method | **38%** larger on NGINX, **137%** on FAISS IVF-PQ, **94%** on FAISS HNSW, **53%** on the sched_ext scheduler; tie on DuckDB |
| Added to ShinkaEvolve | Gain 3.64x as large on IVF-PQ, 1.98x on HNSW, 1.66x on sched_ext; tie on DuckDB, slightly behind on NGINX |
| 61 additional open-source systems, one search each | Average speedup of **1.21x** when rerun on 10 Azure VM types; the 90% interval lies above 1 for 41 systems |

Final programs from the main comparison were rerun on 100 machines.

**Caveat:** Marlin helps most where measurements are noisy. On DuckDB, the least noisy system, search on a single machine does better, though single-machine searches take 3.9x as long on average as distributed ones. The comparison with GPT-5.5 has one search per method and system. For the additional open-source systems, the authors plan further correctness checks and validation before submitting optimizations upstream.

**Paper:** Freischuetz, Emani, Venkataraman, "Marlin: Adaptive Sampling for Systems Optimization," arXiv:[2612.20049](https://arxiv.org/abs/2612.20049), 2026.

**Method:** Marlin, implemented inside Darwin (an enterprise code evolution framework) and [ShinkaEvolve](../projects/shinkaevolve.md). The case study that motivated it is summarized in [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md#audits-of-evolved-programs-and-evaluators).

---

## LLM Serving Throughput (Assay)

**Problem:** A GPU kernel that is faster in a benchmark is not always faster inside a serving engine. The author saw kernels that were 1.10x faster in isolation cut end-to-end throughput by 55%.

**Approach:** Agents propose kernels through evolutionary search and engine changes through a separate optimizer. Deterministic code makes every measurement and every acceptance decision, using staged validation and a paired A/B test.

| Metric (Qwen3.5-4B, vLLM, one RTX 5090) | Result |
|---|---|
| Offline throughput | 16,366 tokens/s, **1.92x** the original configuration |
| Gain added by the loop itself in its first 7.9 hours | 13.3% |
| Quality | MMLU and GSM8K within 0.25 points of the original |

**Caveat:** Most of the 1.92x came from two changes entered by the user and accepted through the same checks. The study covers one model, one GPU, and one operating point.

**Paper:** Zhao, "Assay: Agents Propose, Code Disposes: Gate-Guarded Autonomous Optimization of LLM Inference Throughput," arXiv:[2612.31832](https://arxiv.org/abs/2612.31832), 2026.

---

## Wireless Receiver Algorithms (AI Telco Engineer)

**Problem:** Design physical-layer algorithms that balance performance against complexity.

| Task | Result |
|---|---|
| OTFS equalizer | Outperforms the best known solutions with **3.6x** lower latency than the strongest baseline |
| Pilotless OFDM receiver with a custom constellation | First explicit algorithms to match state-of-the-art neural receivers |

**Method:** LLM-driven evolutionary search with GPT-5.5.

**Paper:** Aït Aoudia, Hoydis, Cammerer, Marti, Nimier-David, Roussel, Keller, "Autonomous Discovery of Wireless Communications Algorithms," arXiv:[2607.17762](https://arxiv.org/abs/2607.17762), 2026. Repository: [NVlabs/the-ai-telco-engineer](https://github.com/NVlabs/the-ai-telco-engineer).

---

## Traffic Signal Control (EvoSignal)

**Problem:** Find signal control rules that adapt to demand and remain readable by engineers.

**Approach:** Evolves modular programs (feature extraction, phase priority, optional network adjustment) from several established strategies. The final programs run without an LLM.

| Metric | Result |
|---|---|
| Waiting time vs the best of 12 baselines, five simulated scenarios | **16.8% to 49.2%** lower |
| Transfer | A program tuned for travel time and queue length stays in the top two on each metric in four unseen scenarios |

**Paper:** Wang, Duan, Qin, Ling, Xu, Wang, Wang, Ma, "EvoSignal: LLM-Guided Evolutionary Design of Modular Traffic Signal Control Programs," arXiv:[2610.09563](https://arxiv.org/abs/2610.09563), 2026. Repository: [georgewanglz2019/EvoSignal](https://github.com/georgewanglz2019/EvoSignal).

---

## Summary

| System | Method | Impact | Status |
|---|---|---|---|
| Google Borg | AlphaEvolve | 0.7% global compute | Production (1+ year) |
| EPLB load balancing | OpenEvolve | 13x speedup | Research |
| SQL optimization | OpenEvolve | 3x speedup | Research |
| Cloud scheduling | OpenEvolve | 50% cost reduction | Research |
| Gemini training | AlphaEvolve | 1% training reduction | Production |
| FlashAttention | AlphaEvolve | 32.5% speedup | Verified |
| TPU design | AlphaEvolve | Area/power reduction | In upcoming TPU |
| Cache replacement (ArchAgent) | AlphaEvolve | 5.3% IPC speedup | Research |
| Radar power allocation | AlphaEvolve | 1000x speedup, near-optimal | Research |
| Enterprise Java hotspots | CodeEvolve (Salesforce) | 15.22x speedup avg | Research |
| Chip macro placement order | OrderPlace | 14-34% wirelength reduction | Research |
| GPU kernels | Kernel Foundry | Up to 100% correctness on KernelBench L2 | Research |
| Technology mapping | MappingEvolve | 7.9-10% area reduction vs ABC/mockturtle | Research |
| Approximate multipliers | Prompt-circuit co-evolution | Better error-area trade-offs vs EvoApproxLib | Research |
| Hypergraph partitioning | EvoPart (OpenEvolve) | 5.5% lower cut than KaHyPar in 70% of its time | Research |
| Physical design flow | GoalEvolve | 30.67% better post-route TNS vs default OpenROAD | Research |
| Placement learning rate schedules | PCPO | Best average rank on 16 chips with an 8B model, after training on 4 of them | Research |
| Noisy systems benchmarks | Marlin | 38% to 137% larger gains than distributed baselines on 4 of 5 systems, tie on the fifth | Research |
| LLM serving | Assay | 1.92x vLLM throughput, mostly from user-entered changes | Research |
| Wireless receivers | AI Telco Engineer | 3.6x lower equalizer latency | Research |
| Traffic signals | EvoSignal | 16.8% to 49.2% less waiting time | Simulation |

**Note:** The "Barbarians at the Gate" paper (arXiv:2510.06189) is particularly notable for demonstrating that OpenEvolve can achieve significant systems optimizations for < $10 in LLM API costs.
