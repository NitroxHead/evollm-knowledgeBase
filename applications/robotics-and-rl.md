# Applied Results: Robotics & Reinforcement Learning

Papers where LLM+evolution methods designed reward functions, robot morphologies, or RL policies.

---

## Dexterous Manipulation -- Pen Spinning (Eureka)

**Problem:** Design reward functions for 29 RL environments across 10 robot morphologies, including dexterous manipulation with a Shadow Hand.

| Metric | Result |
|---|---|
| Tasks outperforming human experts | **83%** (24 out of 29) |
| Average normalized improvement | **52%** over human-designed rewards |
| Pen spinning | **First demonstration** of simulated Shadow Hand performing pen spinning tricks |

**Method:** Eureka (NVIDIA) -- GPT-4 generates reward functions, evaluated in NVIDIA Isaac Gym, improved via reward reflection.

**Paper:** Ma, Liang, Wang et al., "Eureka: Human-Level Reward Design via Coding Large Language Models," arXiv:2310.12931, ICLR 2024.

**Repository:** [eureka-research/Eureka](https://github.com/eureka-research/Eureka)

---

## Virtual Walking Robots -- Sodarace (ELM)

**Problem:** Design ambulating robots for various terrains in the Sodarace simulation domain.

| Metric | Result |
|---|---|
| Functional programs generated | **Hundreds of thousands** |
| Domain knowledge required | **None** -- domain was entirely unseen during LLM pretraining |
| Bootstrapping | Evolved programs used to fine-tune a conditional LLM for terrain-specific generation |

**Method:** ELM (Evolution through Large Models) + MAP-Elites

**Paper:** Lehman et al., "Evolution through Large Models," arXiv:2206.08896, 2022.

**Repository:** [CarperAI/OpenELM](https://github.com/CarperAI/OpenELM)

---

## Preference Optimization for LLM Alignment (DiscoPOP)

**Problem:** Discover new preference optimization algorithms for LLM alignment (RLHF alternative).

| Metric | Result |
|---|---|
| AlpacaEval 2.0 win rate vs GPT-4 | **13.21%** (DPO baseline: 11.23%) |
| Method discovered | DiscoPOP loss function |

**Method:** LLM-driven evolutionary search over preference optimization loss functions.

**Paper:** Lu, Holt, Fanconi, Chan, Foerster, van der Schaar, Lange (Sakana AI), "Discovering Preference Optimization Algorithms with and for LLMs," NeurIPS 2024.

---

## Deep RL Algorithm Discovery (RLDiscover)

**Problem:** Evolve model-free deep RL algorithms when every evaluation needs costly and noisy training.

**Approach:** The search moves from single-component edits to joint evolution, and candidates pass through short training runs before longer ones.

| Metric | Result |
|---|---|
| Median gain in mean return per algorithm family (SAC, PPO, DQN) | **32% to 84%** |
| Evaluation compute on measured SAC locomotion runs | About one fifteenth of fully evaluating the same candidates |
| Recurring discoveries | Adaptive robust losses, progress-dependent value targets, running statistics |

**Caveat:** PPO and DQN used settings carried over from SAC, so their absolute returns are not comparable with published results.

**Paper:** Li, Ge, Yuan, et al., "RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms," arXiv:[2610.09218](https://arxiv.org/abs/2610.09218), 2026.

---

## Long-Horizon Manipulation (GigaEvo-Robotics)

**Problem:** Develop robot controllers for long tasks without manual debugging of each one.

**Approach:** Coding agents evolve executable closed-loop controllers with MAP-Elites. Parent and offspring are tested on identical task configurations, and useful skills are stored in a library for later searches.

| Benchmark | Result |
|---|---|
| BEHAVIOR-1K (14 reported tasks, development layouts) | Mean task-level Q-score 0.689 |
| MIKASA-Robo-VLA (90 tasks) | **98.36%** success |
| RoboMME Original | **99.63%** success |

**Caveat:** The BEHAVIOR-1K figure comes from layouts also used during the search, and covers only tasks with a positive score. The authors report that controllers remain sensitive to changes in objects and environments. Transfer to real robots was also tested.

**Paper:** Cherepanov, Kachaev, Ermakov, et al., "GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots," arXiv:[2612.02290](https://arxiv.org/abs/2612.02290), 2026. [Project page](https://gigaevo-robotics.com/).

---

## Summary

| Application | Method | Key Achievement |
|---|---|---|
| Reward function design (29 tasks) | Eureka | 83% beat human experts; pen spinning |
| Robot morphology design | ELM | Hundreds of thousands of functional robots |
| LLM alignment (RLHF) | DiscoPOP | New preference optimization loss function |
| Deep RL algorithms (SAC, PPO, DQN) | RLDiscover | Median gains of 32% to 84% in mean return |
| Long-horizon manipulation | GigaEvo-Robotics | 98.36% success on 90 MIKASA-Robo-VLA tasks |
