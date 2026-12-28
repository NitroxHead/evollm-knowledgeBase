# Open Challenges and Research Directions

## Current Challenges

### 1. Diversity Collapse

**Problem:** LLMs tend to converge on similar solutions, reducing the diversity that makes evolutionary search effective.

**Mitigations explored:**
- MAP-Elites with explicit diversity features (AlphaEvolve, ELM)
- Island models with independent populations (FunSearch, AlphaEvolve)
- Novelty-based rejection (ShinkaEvolve)
- Meta-evolving mutation strategies (Promptbreeder)

**Open question:** How to optimally balance diversity and quality when the LLM has strong biases toward certain solution patterns?

### 2. Evaluation Bottleneck

**Problem:** Evaluating candidate solutions is often the slowest and most expensive step. Training neural networks, running simulations, or solving math problems takes time.

**Mitigations explored:**
- LLM-based surrogate evaluation (QDAIF)
- Sample-efficient search (ShinkaEvolve achieves results in ~150 evals)
- Asynchronous evaluation pipelines (AlphaEvolve)
- Proxy metrics and fast approximations
- Modeling measurement noise and choosing between measuring a program again and generating a new one ([Marlin](../applications/systems-infrastructure.md#noise-aware-search-for-systems-code-marlin))

**Open question:** Can we develop reliable, general-purpose LLM-based fitness surrogates that are accurate enough for evolution?

### 3. Sample Efficiency

**Problem:** Many systems require thousands to millions of LLM calls, which is expensive.

| System | Evaluations to Useful Results |
|---|---|
| ShinkaEvolve | ~150 |
| EoH / LLaMEA | Hundreds |
| ReEvo | Hundreds-Thousands |
| FunSearch | Thousands-Millions |
| AlphaEvolve | Thousands+ |

**Open question:** What is the fundamental tradeoff between sample efficiency and solution quality? Can we close the gap?

### 4. Scalability of Representation

**Problem:** Most systems evolve short programs or prompts. Evolving large, complex codebases (thousands of lines) remains challenging.

**Progress:**
- AlphaEvolve can evolve full programs (hundreds of lines)
- Darwin Godel Machine modifies its own multi-file agent

**Open question:** How to effectively evolve large software systems while maintaining coherence across files?

### 5. Closed-Source Model Dependency

**Problem:** Many systems rely on proprietary LLMs (GPT-4, Gemini), limiting reproducibility and accessibility.

**Mitigations:**
- OpenEvolve supports any OpenAI-compatible API including local models
- ShinkaEvolve's bandit selector can include open-weight models
- Studies comparing open vs closed models on evolutionary tasks
- [SwarmEvolve](../projects/swarmevolve.md) with Qwen3 8B improves on three of the 16 AlphaEvolve constructions it was tested on, and stays well behind on the hexagon, Heilbronn, and kissing number problems

**Open question:** Can open-weight models match proprietary ones for evolutionary code generation?

### 6. Benchmark Standardization

**Problem:** Different systems are evaluated on different benchmarks, making comparison difficult.

**Partial standards:**
- BBOB for continuous optimization (LLaMEA)
- NAS-bench for architecture search (LLMatic)
- BIG-Bench for prompt optimization (EvoPrompt, OPRO)
- Domain-specific benchmarks (TSP, bin packing) for heuristic design

**Progress in 2026:** Several studies compare systems at matched token or API budgets and find that rankings depend on the budget unit, the model, and the number of seeds. Common tasks such as circle packing are saturated. See [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md).

**Open question:** Can we establish a standardized benchmark suite for LLM+evolution systems?

### 7. Evaluator Exploitation

**Problem:** A search that queries an evaluator thousands of times will find its flaws. Audits have found evolved cache policies that ran with a missing input, a GPU placement program that overfills memory while the memory check is never called ([2612.15939](https://arxiv.org/abs/2612.15939)), and a denoising metric whose optimum is not the true signal ([2612.35195](https://arxiv.org/abs/2612.35195)).

**Mitigations explored:**
- Isolating the evaluator from the agent (AgentDiscover)
- Withholding hidden instances and raw evaluator output (AgenticEvolve, which has no operating-system sandbox)
- Accepting changes only through deterministic checks and paired tests (Assay, EpicCO, LabEvolve)
- Testing on instances outside the search distribution

**Open question:** How can a score be shown to be a safe search target before the search starts?

### 8. Theoretical Understanding

**Problem:** We lack formal theoretical understanding of why LLMs work well as evolutionary operators.

**Key questions:**
- What makes LLM-generated mutations superior to random mutations?
- How does pretraining data affect the search landscape?
- Can we prove convergence guarantees for LLM-based evolutionary search?
- What is the relationship between LLM capabilities and evolutionary search effectiveness?

## Emerging Research Directions

### Self-Improving Systems
- Agents that evolve their own evolution strategies (Promptbreeder, DGM)
- Bootstrapping better LLMs from evolved code (ELM fine-tuning)
- Open-ended evolution without fixed fitness functions

### Multi-Agent Evolution
- Multiple LLMs competing and cooperating in evolutionary processes
- Adversarial co-evolution (one LLM generates, another critiques)
- Ensemble strategies for balancing exploration and exploitation

### Cross-Domain Transfer
- Solutions evolved in one domain applied to another
- Universal evolution frameworks that work across problem types
- Meta-learning across evolutionary runs

### Safety and Alignment
- Ensuring evolved code is safe and doesn't have unintended behaviors
- Sandboxing and verification of evolved solutions
- Aligning evolutionary objectives with human values

### Integration with Formal Verification
- AlphaEvolve + AlphaProof for mathematically verified discoveries
- Evolved solutions with correctness guarantees
- Combining evolutionary creativity with formal rigor

**Related result without an evolutionary search:** Lehre, "Agentic Algorithm Design: LLMs that Propose, Formalise, and Prove Runtime Bounds for Evolutionary Algorithms in Lean," arXiv:[2610.35595](https://arxiv.org/abs/2610.35595), 2026. An LLM designs a black-box optimization algorithm and proves a bound on its expected runtime, which Lean checks. Algorithms are never compared empirically, and most runs make a single pass.
- 12 of 15 runs with frontier models finish with a checked bound. In 9 of them the bound is polynomial without relying on offline computation, which the black-box model does not charge.
- On CycleUncover, a problem designed for the study, the bound is O(n^2), while the classical (1+1) EA needs exponential time.
- The author notes that the bounds are not yet state of the art and that the search space is restricted to bitstrings. The open-weight models tested did not complete the pipeline.
