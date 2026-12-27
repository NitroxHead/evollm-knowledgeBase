# Applied Results: Scientific Discovery

Papers where LLM+evolution methods contributed to materials science, chemistry, biology, and cross-disciplinary discovery.

---

## Macromolecular Sequence Design

**Problem:** Design monomer sequences to produce targeted self-assembly morphologies.

| Method | Result | Reference |
|---|---|---|
| Claude 3.5 as evolutionary optimizer | Outperforms traditional active learning with handcrafted surrogates and EAs | npj Comput. Mater. 2024 |

**Key insight:** The LLM effectively self-reflects and infers approximate task understanding without explicit context -- it recognized the task as analogous to a "protein folding problem."

**Paper:** Reinhart, Statt (Penn State), "Large language models design sequence-defined macromolecules via evolutionary optimization," npj Computational Materials, 2024. [DOI](https://www.nature.com/articles/s41524-024-01449-6)

---

## Materials Discovery (LLEMA)

**Problem:** Discover new materials across 14 tasks spanning electronics, energy, coatings, optics, and aerospace.

| Metric | Result |
|---|---|
| Tasks tested | 14 materials design tasks |
| Performance | Higher hit-rates and stronger Pareto fronts than generative and LLM-only baselines |
| Validity | Chemically plausible, thermodynamically stable, property-aligned |

**Paper:** "Accelerating Materials Design via LLM-Guided Evolutionary Search," arXiv:2510.22503, ICLR 2026.

**Method:** LLEMA (LLM-guided Evolution for Materials design)

---

## Molecular Optimization / Drug Discovery (Chemlactica)

**Problem:** Optimize drug-like molecules for target properties.

| Metric | Result | Reference |
|---|---|---|
| PMO benchmark | **8% improvement** over previous SOTA | arXiv:2407.18897 |
| Multi-property optimization | Competitive or exceeds SOTA in docking simulations | ICLR 2025 |
| Models | Chemlactica-125M, Chemlactica-1.3B, Chemma-2B | -- |

**Paper:** Guevorguian, Bedrosian et al., "Small Molecule Optimization with Large Language Models," arXiv:2407.18897, ICLR 2025.

**Method:** Chemlactica/Chemma -- LLMs + evolutionary algorithms + rejection sampling

---

## Cross-Disciplinary Discovery (DeepEvolve)

**Problem:** Nine benchmarks spanning chemistry, mathematics, biology, materials, and patents.

| Metric | Result |
|---|---|
| Improvement range | 0.39% to **666%** across 9 benchmarks |
| Best gain (circle packing) | 666% -- from fixed-configuration to variable-sized constructions |

**Paper:** Liu, Zhu, Chen, Jiang, "Scientific Algorithm Discovery by Augmenting AlphaEvolve with Deep Research," arXiv:2510.06056, 2025.

**Method:** DeepEvolve -- AlphaEvolve augmented with a deep research agent for domain context

---

## Photonic Structure Design

**Problem:** Design multilayer photonic structures -- Bragg mirrors, ellipsometry inverse analysis, solar cell antireflection coatings.

| Metric | Result | Reference |
|---|---|---|
| Performance | Matches or surpasses quasi-oppositional DE on large-scale instances | arXiv:2503.19742 |
| Application | Realistic optical inverse design tasks | GECCO 2025 Workshop |

**Paper:** Yin et al., "Optimizing Photonic Structures with Large Language Model Driven Algorithm Discovery," arXiv:2503.19742, GECCO 2025 Workshop.

**Method:** LLaMEA framework with domain-focused prompts

---

## Bayesian Optimization for Engineering (LLaMEA-BO)

**Problem:** Generate novel Bayesian Optimization algorithms for expensive optimization in automotive crash worthiness and car shape design.

| Metric | Result | Reference |
|---|---|---|
| BBOB performance | Outperforms SOTA BO baselines on 19/24 functions (5D) | arXiv:2505.21034 |
| Generalization | Strong generalization to higher dimensions and different tasks | -- |

**Paper:** "LLaMEA-BO: Automatically Generating Bayesian Optimization Algorithms," arXiv:2505.21034, 2025.

**Method:** LLaMEA-BO (extension of LLaMEA for Bayesian optimization)

---

## Autonomous CFD Discovery (AI CFD Scientist)

**Problem:** Span the full scientific-discovery loop for computational fluid dynamics -- ideation, validated execution, physics-aware verification, source-code modification, and figure-grounded writing -- with vision-language gates that catch silent physical failures.

| Result | Metric |
|---|---|
| Spalart-Allmaras runtime correction discovered autonomously | **7.89% reduction** in lower-wall Cf RMSE vs DNS on periodic hill (Re_h=5600) |
| Silent failures caught by vision-language gate | **14 of 16** missed by solver-level checks |

**Paper:** Somasekharan, Pathak, Dhanakoti, Zhang, Yue, Zhu, Pan, "AI CFD Scientist: Toward Open-Ended Computational Fluid Dynamics Discovery with Physics-Aware AI Agents," arXiv:[2605.06607](https://arxiv.org/abs/2605.06607), 2026.

---

## Cosmology (CMBEvolve / CosmoEvolve)

**Problem:** Autonomous scientific discovery in cosmology.

| System | Target | Result |
|---|---|---|
| **CMBEvolve** | Quantitative objectives via LLM-guided code evolution + tree search | Iteratively improves benchmark on weak-lensing OOD detection |
| **CosmoEvolve** | Open-ended workflows via a virtual multi-agent research lab | Identifies non-trivial pair- and scale-dependent behaviour in ACT DR6 data |

**Paper:** Xu, Borrett, "Beyond AI as Assistants: Toward Autonomous Discovery in Cosmology," arXiv:[2605.14791](https://arxiv.org/abs/2605.14791), 2026.

**Related:** [AgenticEvolve](../projects/agenticevolve.md) was used to search for single-field inflation models that produce primordial black hole dark matter (arXiv:[2612.03968](https://arxiv.org/abs/2612.03968)).

---

## Baryon Acoustic Oscillation Reconstruction (MadEvolve)

**Problem:** Reconstruction sharpens the baryon acoustic oscillation (BAO) signal in galaxy surveys, which tightens constraints on cosmic expansion.

**Approach:** MadEvolve starts from standard reconstruction and evolves physically motivated changes on realistic mock surveys, using a MAP-Elites grid and islands. The resulting algorithm, TWIST, can be read and interpreted.

| Test | Result |
|---|---|
| Independent mocks | Uncertainty reduced by 8% to 11% (isotropic scale) and 10% to 14% (Alcock-Paczynski parameter) |
| DESI DR1 luminous red galaxies | Constraints tightened by up to **12%** and **15%** respectively |
| Combined with CMB and supernova data | Preference for dynamical dark energy falls by 0.5 sigma, to 2.0 to 3.3 sigma depending on the supernova sample |

**Significance:** To the authors' knowledge, these are the first cosmological parameter constraints from AI-based BAO reconstruction, and they come from public survey data.

**Paper:** Zang, Bayer, Münchmeyer, "MadEvolve: LLM-Optimized BAO Reconstruction and Cosmological Constraints from DESI DR1," arXiv:[2612.36655](https://arxiv.org/abs/2612.36655), 2026. MadEvolve has also been applied to [trading systems](finance.md#bitcoin-trading-system-evolution-madevolve).

---

## Scientific Image Processing (CVEvolve)

**Problem:** Autonomous algorithm discovery for unstructured scientific imaging -- noisy, high-dynamic-range, sparsely-labeled data common in x-ray and microscopy experiments.

| Task | Result |
|---|---|
| X-ray fluorescence microscopy image registration | Improved baseline |
| Bragg peak detection | Improved baseline |
| High-energy diffraction microscopy segmentation | Improved baseline |

**Method:** CVEvolve -- multi-round LLM-driven search with lineage-aware stochastic sampling, holdout testing to identify candidates that generalize better than later over-optimized alternatives. Zero-code interface for domain scientists.

**Paper:** Du, Yin, Luo, Beniwal, Tang, Sharma, Cherukara (Argonne National Lab), "CVEvolve: Autonomous Algorithm Discovery for Unstructured Scientific Data Processing," arXiv:[2605.11359](https://arxiv.org/abs/2605.11359), 2026.

---

## Symbolic Regression via RL-Optimized Evolution (GAE)

**Problem:** Discover closed-form physical equations for complex nonlinear oscillator systems via LLM-guided evolutionary program search.

| Component | Contribution |
|---|---|
| Relational GNN | Parses programs into typed computation graphs → structure-aware embeddings |
| RL meta-controller | Replaces blind parent/mutation sampling with a directed policy trained on reward history |
| Online GRPO fine-tuning | Updates the LLM mutation operator at test time using group-normalized rewards |

**Result:** GAE (Graph-Augmented Evolution) consistently matches or outperforms static LLM-driven baselines and achieves **state-of-the-art out-of-distribution** performance on nonlinear-oscillator symbolic regression.

**Paper:** Chen, Cheng, "GAE: Graph-Augmented Evolution for Scientific Discovery via Reinforcement Optimization," arXiv:[2607.10127](https://arxiv.org/abs/2607.10127), AI for Science Workshop at ICML 2026.

---

## Symbolic Regression with Programmatic Context

**Problem:** LLM-based evolutionary symbolic regression typically feeds back only a scalar metric (e.g. MSE), discarding the rich structure in the dataset itself.

**Approach:** An LLM-based evolutionary search framework that enables **code-based interactions with the dataset** -- the LLM actively performs data analysis and extracts informative signals beyond aggregated evaluation scores, then uses them to guide mutation.

| Benchmark | Result |
|---|---|
| LLM-SRBench and related advanced SR benchmarks | Superior efficiency and accuracy vs strong baselines |

**Paper:** Liu, Yang, Sehgal, Wang, Guo, Li, Yue, "Programmatic Context Augmentation for LLM-based Symbolic Regression," arXiv:[2605.03101](https://arxiv.org/abs/2605.03101), 2026.

**Note:** Complements [GAE](#symbolic-regression-via-rl-optimized-evolution-gae) (structure-aware embeddings + RL-directed evolution) as another axis for enriching LLM feedback in SR.

---

## Quantum Error-Correcting Codes (Structured Concept Evolution)

**Problem:** Discover quantum low-density parity-check (qLDPC) code families -- a challenging discrete design problem central to scalable quantum error correction.

**Approach:** Structured Concept Evolution (SCE) pairs an LLM with a **structured algebraic mutation grammar**. Rather than asking the LLM to design codes from first principles, SCE evolves "structured concepts" -- algebraic specifications paired with executable programs -- via hierarchical mutations that modify the group algebra, protograph geometry, or base space.

| Result | Detail |
|---|---|
| Discovered code families | Diverse lifted-product (CSS qLDPC) families, from abelian to **non-abelian** constructions beyond standard bivariate-bicycle designs |
| Characterization | Under code-capacity depolarizing noise with BP+OSD decoding |
| Models | Lightweight (GPT-5.4-mini, GPT-5.4-nano) |

**Paper:** Liu, Marquardt, "Large-Language-Model Discovery of Quantum LDPC Codes through Structured Concept Evolution," arXiv:[2606.24808](https://arxiv.org/abs/2606.24808), 2026.

---

## Entanglement-Assisted Quantum Codes (Researcher-in-the-Loop)

**Problem:** Turn finite codes found by program search into a general, proved construction.

**Approach:** AlphaEvolve campaigns produced finite qubit constructions. Researchers, working with a language model, generalized them into an infinite family and checked the proof. Lean verifies the formalized algebraic core.

| Result | Detail |
|---|---|
| New family | [[n,1,n-1;n-q-1]]_q for prime powers q >= 3 at n >= 2q+1, and for q = 2 at odd n >= 5 |
| Table gaps closed | **54**, with entanglement lifting |
| Evidence released | 115 verified code records and ten checked nonexistence results |

**Paper:** Baek, Won, Kim, "Researcher-in-the-Loop Evolutionary Discovery of Entanglement-Assisted Quantum Code Families," arXiv:[2610.41183](https://arxiv.org/abs/2610.41183), 2026.

---

## Quantum Circuit Design

**Problem:** The cost of fault-tolerant quantum algorithms is dominated by a few primitives, measured in Toffoli gates and qubits.

**Approach:** An LLM proposes circuit-generating programs, an independent evaluator verifies and scores them, and MAP-Elites keeps circuits with different gate and qubit trade-offs.

| Task | Baseline (Toffoli, qubits) | Discovered | Cost reduction (product) |
|---|---|---|---|
| Fixed-point Gaussian | 2.4e4, 362 | 1,583, 139 | **39x** |
| HHL rotation angle | 1.6e4, 300 | 1,348, 115 | **32x** |
| Reed-Solomon decoder (DQI) | 5.1e6, 1,938 | 4.4e5, 1,837 | 12x |
| Coulomb potential | 6,355, 252 | 1,140, 142 | 9.9x |
| Lattice-gauge simulation | 1.3e6, 1,927 | 1.7e5, 1,859 | 7.7x |
| Fe2S2 alias-Select | 5.5e4, 139 | 1.5e4, 126 | 4.1x |

The paper reports no single gain figure for two further tasks. The Hermitian decoder has only a naive reversible baseline, and prior circuits for prime-field modular inversion trade gates against qubits in different ways. For modular inversion the search found a new reversible architecture that makes the classical divstep algorithm practical. Costs are logical gate and qubit counts, not measurements on hardware.

**Paper:** Gu, Kemeny, Yelin, Lukin, "Discovering state-of-the-art quantum circuits with large language models," arXiv:[2610.22367](https://arxiv.org/abs/2610.22367), 2026.

---

## Quantum Circuit Compilation (LabEvolve)

**Problem:** Evolve a compiler program that handles unseen circuits within a time limit.

**Approach:** An LLM director plans from diagnostic measurements, LLM researchers run their own experiments, and a rule-based controller accepts a program only if it passes a paired statistical test.

| Comparison at equal cost | Result |
|---|---|
| Four quantum compilation tasks vs ShinkaEvolve, GEPA, AIRA-dojo | Lowest mean test loss on 2 (one significant), second on 2 |
| Two classical tasks (online bin packing, TSP) | Lowest mean test loss on both |
| Online bin packing | Test loss down 58.7% from the start program, vs 30.1% for ShinkaEvolve |

**Caveat:** One search run per framework and task, so variance between runs was not measured. The paper also introduces QCompileBench, with 3,168 instances.

**Paper:** Hu, Upadhyay, Farooq, Siddique, "LabEvolve: Evidence-Driven Program Evolution for Quantum Circuit Compilation," arXiv:[2612.12168](https://arxiv.org/abs/2612.12168), AI2ASE Workshop at AAAI 2027.

---

## Scattering Amplitudes (Particle Physics)

**Problem:** Programs that compute the same scattering amplitude can differ greatly in speed and numerical stability.

**Approach:** Repository-scale coding agents work inside an external generate, evaluate, and select loop with frozen evaluators.

| Target | Result |
|---|---|
| Split-helicity amplitudes | **805x** geometric-mean speed-up on the scored grid |
| Arithmetic across 20 QCD and electroweak processes | 47.7x fewer operations, 5.9x faster in Python |
| Pure-gluon test, n = 4 to 6 | Advantage over the tested Sherpa-Comix call grows from 10x to 277x, but the code remains 13.7x slower than specialized MadGraph5 Fortran at n = 6 |

**Paper:** Gu, Krippendorf, "Scattering Amplitudes as Programs: Self-Evolving Search for Theory and Event Generation," arXiv:[2607.21629](https://arxiv.org/abs/2607.21629), 2026. Repository: [YiGu310/scattering-amplitudes-program-search](https://github.com/YiGu310/scattering-amplitudes-program-search).

---

## Seismic Data Reconstruction (SeisEvo)

**Problem:** Design reconstruction operators for incomplete and noisy seismic data.

**Approach:** Starting from a classical algorithm, a multi-agent search edits only the components the user has opened. Candidates that violate physical constraints are rejected. The output is a standalone algorithm with no neural network.

| Task | Result |
|---|---|
| Interpolation, 30% to 70% of traces missing | **+3.49 dB** average SNR over classic POCS |
| Interpolation with denoising | More than 7 dB over classic MSSA and more than 3 dB over a stronger rank-reduction baseline |

**Paper:** Xu, Yu, Ma, "SeisEvo: Evolution of Seismic Data Reconstruction Algorithms by Agents," arXiv:[2608.18272](https://arxiv.org/abs/2608.18272), 2026.

---

## Drug Repurposing Hypotheses (HypoEvolve)

**Problem:** Generate biological hypotheses that hold up against external evidence.

**Approach:** A generational genetic algorithm coordinates specialized LLM agents that combine, revise, and assess a population of hypotheses.

| Measure | HypoEvolve | Strongest of six baselines |
|---|---|---|
| DepMap selectivity (26 cancer types with data) | **0.171** | 0.115 |

The full evaluation covers 34 cancer types. It also scores highest on the Open Targets measure. The evaluation uses existing databases, and no hypothesis was tested in the laboratory for this paper.

**Paper:** Liu, Hu, Chen, et al., "HypoEvolve: Genetic Algorithms Enable Multi-Agent LLMs to Discover Scientific Hypotheses," arXiv:[2609.15938](https://arxiv.org/abs/2609.15938), 2026.

---

## Critical Finding: Does LLM Evolution Actually Compound? (PTB-Search)

**Problem:** Audit whether the generate → select → feed-back loop truly compounds discovery in **scientific equation discovery**, where finite samples make structure underdetermined.

| Observation | Result |
|---|---|
| Parent-conditioned evolution vs fresh independent sampling (matched call budget) | Statistically indistinguishable (median OOD NMSE 0.045 vs 0.049) |
| Instructed multi-parent crossover | *Worse* than independent sampling |
| Predictor of final success | Initial proposal quality, not iteration |
| Proposed fix (PTB-Search) | Sample once, extract a per-problem term dictionary, then **set-level sparse selection** |
| LLM-SRBench (239-problem split) | **73.2%** Acc₀.₁ (Llama-3.1-8B), **77.0%** (DeepSeek-V4 anchor) vs 49.2% best baseline, at ~1/10 the call budget |

**Takeaway:** In this setting, the LLM is best understood as a *supplier of candidate terms*; the discovery is carried by external set-level selection, not by the evolutionary loop itself. An important calibration on where LLM+evolution does and does not add value.

**Paper:** Li, "Dictionaries, Not Darwin: Set-Level Selection Beats LLM Evolution in Scientific Equation Discovery," arXiv:[2607.04108](https://arxiv.org/abs/2607.04108), 2026.

**See also:** [Does the Evolutionary Loop Earn Its Cost?](../comparisons/does-evolution-help.md) collects later budget-matched studies on this question.

---

## Autonomous Scientific Discovery (AI Scientist)

**Problem:** Fully automated open-ended scientific research.

| Version | Result | Reference |
|---|---|---|
| v1 | Papers rated "Weak Accept" by automated reviewers | github.com/SakanaAI/AI-Scientist |
| v2 | First entirely AI-generated peer-review-accepted workshop paper | github.com/SakanaAI/AI-Scientist-v2 |

**Method:** AI Scientist (Sakana AI) -- iterative LLM-powered research cycles

---

## Summary

| Domain | Method | Key Achievement |
|---|---|---|
| Polymer/macromolecular design | Claude 3.5 evolutionary | Outperformed active learning |
| Materials discovery (14 domains) | LLEMA | Chemically valid, SOTA hit-rates |
| Drug discovery | Chemlactica | 8% PMO improvement |
| Cross-disciplinary (9 domains) | DeepEvolve | Up to 666% improvement |
| Photonics/optics | LLaMEA | Matches specialized methods |
| Automotive engineering | LLaMEA-BO | 19/24 BBOB functions |
| General science | AI Scientist v2 | First AI peer-reviewed paper |
| CFD turbulence modeling | AI CFD Scientist | 7.89% Cf RMSE reduction, vision-language gates |
| Cosmology | CMBEvolve / CosmoEvolve | Autonomous ACT DR6 data analysis |
| Scientific imaging | CVEvolve | Zero-code algorithm discovery for x-ray microscopy |
| Symbolic regression | GAE | SOTA OOD via GNN + RL-directed evolution |
| Symbolic regression (data-aware) | Programmatic Context Augmentation | Beats baselines on LLM-SRBench via code-based data analysis |
| Quantum LDPC codes | Structured Concept Evolution | Discovers non-abelian qLDPC families via algebraic mutation grammar |
| Equation discovery (audit) | PTB-Search | Shows evolution ≈ fresh sampling; set-level selection wins |
| Cosmology (BAO) | MadEvolve | Tightens DESI DR1 constraints by up to 15% |
| Quantum codes (entanglement-assisted) | AlphaEvolve + researchers | Proved infinite family, 54 table gaps closed |
| Quantum circuits | LLM + MAP-Elites | 4.1x to 39x lower cost on six primitives |
| Quantum compilation | LabEvolve | Lowest test loss on 2 of 4 quantum and 2 of 2 classical tasks at equal cost |
| Scattering amplitudes | Coding agents in a selection loop | 805x speed-up on split-helicity amplitudes |
| Seismic reconstruction | SeisEvo | +3.49 dB over classic POCS |
| Drug repurposing | HypoEvolve | DepMap selectivity 0.171 vs 0.115 |
