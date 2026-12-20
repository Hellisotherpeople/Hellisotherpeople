# Allen Roush

**Lead AI Researcher @ Thoughtworks** | **Head of AI Research @ BuzzHPC** | **CAISO (Provisional) @ Alpha Compute** | **Co-host @ [The Information Bottleneck Podcast](https://www.the-information-bottleneck.com/)**

> *"Hell is other people's code"* - Jean-Paul Sartre, if he were a software engineer
>
> **Location:** Accelerating past the Kardashev Type I boundary

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=uHozRV4AAAAJ)
[![X / Twitter](https://img.shields.io/badge/@Hellisotherpe10-000000?style=flat&logo=x&logoColor=white)](https://x.com/Hellisotherpe10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/allen-roush-27721011b/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/Hellisotherpeople)
[![Podcast](https://img.shields.io/badge/Information_Bottleneck-Podcast-6366f1?style=flat)](https://www.the-information-bottleneck.com/)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-e11d48?style=flat)](https://github.com/the-shop/mitnc)

---

### What I Work On

- **Autonomous Agents, Multi-Agent Systems & Memory** - long-horizon mobile/OS agents (100% on AndroidWorld), hierarchical debating agents (`DeepDebater`), agent memory, and inference-time model routing
- **LLM Decoding, Sampling & Inference Optimization** - Min-P (ICLR 2025 Oral), Antislop (ICLR 2026), XTC & Long-Context Sampling (NeurIPS 2026), DRY, KL*, stratified arithmetic sampling, and refusal-gated / secure co-decoding
- **Text-to-Image & Text-to-Video Generation** - LLM-guided art direction (`LaDi`), constrained creative generation, and diffusion/media pipelines
- **Large-Scale Datasets, Retrieval, Knowledge Graphs & Argument Mining** - **`OpenDebateEvidence`** (NeurIPS 2024, 3.5M+ documents), `DebateSum`, `DebateKG`, and unsupervised extractive summarization (`CX_DB8`)
- **Mechanistic Interpretability, Psychometrics & Architectures** - VLM grounding probes (`Mirage Probes`), psychometric situational judgment tests, `NdLinear`, and dynamic LoRA/base fine-tuning (`The Weights Must Flow`)
- **Sovereign / Confidential Compute & Local Inference** - TEE-sealed GPU clouds (Alpha Compute), sovereign GPU infrastructure (BuzzHPC), and local Apple Silicon MLX voice/audio systems
- **Games & Simulation** - over-engineered Python roguelikes (`FOG OF WAR`, `Geist`) and RimWorld mods

---

### Publications

| Paper | Role | Area | Venue | Links |
|---|---|---|---|---|
| **XTC: Head-Aware Sampling by Excluding Top Choices** | **Shared 1st author** | Sampling | NeurIPS 2026 | [arXiv](https://arxiv.org/abs/2608.22758) · [Code](https://github.com/Hellisotherpeople/xtc-sampling) |
| **Long-Context Generation Is a Sampling Problem (When You Turn Up the Heat)** | **1st author** | Long-Context / Agents | NeurIPS 2026 (E&D) | [Code](https://github.com/Hellisotherpeople/long-context-sampling) |
| **OpenDebateEvidence: A Massive-Scale Argument Mining and Summarization Dataset** | **1st author** | Datasets / Retrieval | NeurIPS 2024 (D&B) | [HF Dataset](https://huggingface.co/datasets/Hellisotherpeople/OpenDebateEvidence-Annotated) |
| **Antislop: Identifying and Eliminating Repetitive Patterns in Language Models** | **2nd author** | Decoding / RL | ICLR 2026 | [arXiv](https://arxiv.org/abs/2510.15061) · [Code](https://github.com/Hellisotherpeople/antislop-sampler) |
| **Turning Up the Heat: Min-P Sampling for Creative and Coherent LLM Outputs** | **4th author** | Sampling | ICLR 2025 (**Oral**) | [arXiv](https://arxiv.org/abs/2407.01082) · [Code](https://github.com/Hellisotherpeople/minp_paper) |
| **Measure What Matters: Psychometric Evaluation of AI with Situational Judgment Tests** | Co-author | Evaluation | EMNLP 2026 (Findings) | [arXiv](https://arxiv.org/abs/2510.22170) |
| **A Superpersuasive Autonomous Policy Debating System (DeepDebater)** | **1st author** | Multi-Agent Systems | AAAI 2026 (CLIP) | [arXiv](https://arxiv.org/abs/2511.17854) · [Code](https://github.com/Hellisotherpeople/DeepDebater) |
| **Trust, but Verify: Reliable Long-Horizon Mobile Agents Fully Solve AndroidWorld** | Co-author | Agents / Memory | NeurIPS 2026 (AIWILD) | [arXiv](https://arxiv.org/abs/2602.07787) |
| **Mirage Probes: How Vision Models Fake Visual Understanding** | Co-author | Mech Interp / VLMs | ICML 2026 Workshop (**Spotlight**) | [arXiv](https://arxiv.org/abs/2606.13870) |
| **Refusal-Gated Decoding: Preserving Refusal Behavior Under High-Temperature Sampling** | **3rd author** | Safety / Decoding | AdvML-Frontiers x CoTMA 2026 | [arXiv](https://arxiv.org/abs/2607.20791) |
| **Clay for the Creative Mind: Hands-On Robot Shaping Using Truss Links** | Co-author | Robotics | ACM C&C 2026 | [DOI](https://doi.org/10.1145/3803784.3816836) |
| **DebateKG: Automatic Policy Debate Case Creation with Semantic Knowledge Graphs** | **1st author** | Knowledge Graphs | EMNLP 2023 (NewSumm) | [ACL](https://aclanthology.org/2023.newsum-1.10) · [Code](https://github.com/Hellisotherpeople/DebateKG) |
| **Most Language Models Can Be Poets Too: Constrained Text Generation Studio** | **1st author** | Constrained Gen | COLING 2022 (CAI2) | [ACL](https://aclanthology.org/2022.cai-1.2) · [Code](https://github.com/Hellisotherpeople/Constrained-Text-Generation-Studio) |
| **DebateSum: A Large-Scale Argument Mining and Summarization Dataset** | **1st author** | Argument Mining | COLING 2020 (ArgMin) | [ACL](https://aclanthology.org/2020.argmining-1.1) · [Code](https://github.com/Hellisotherpeople/DebateSum) |
| **LLM as an Art Director (LaDi): Using LLMs to Improve Text-to-Media Generators** | **1st author** | Image / Video Gen | arXiv 2023 | [arXiv](https://arxiv.org/abs/2311.03716) |
| **CX_DB8: A Queryable Extractive Summarizer and Semantic Search Engine** | **Solo author** | Retrieval / NLP | arXiv 2020 | [arXiv](https://arxiv.org/abs/2012.03942) · [Code](https://github.com/Hellisotherpeople/CX_DB8) |
| **Don't Repeat Yourself: Stopping Verbatim Loops at Sampling Time** | **Shared 1st author** | Decoding | Preprint (ICLR 2027 review) | [arXiv](https://arxiv.org/abs/2608.22761) · [Code](https://github.com/Hellisotherpeople/dry-sampling) |
| **Let The Model Choose: Selecting Samplers For Diverse Answers** | **1st author** | Sampling | Preprint (ICLR 2027 review) | - |
| **Sampling at Infinite Temperature: KL* and KL-Budget Decoding** | **1st author** | Sampling | Preprint (ICLR 2027 review) | - |
| **CoGate: Confidence-Gated Co-Decoding for Secure Code Generation** | **3rd author** | Code / Co-Decoding | Preprint | [arXiv](https://arxiv.org/abs/2607.28529) |
| **The Weights Must Flow: Dynamically Shifting Between LoRA and Base Updates** | **3rd author** | Fine-Tuning | Preprint (AAAI 2027 review) | - |
| **NdLinear: Preserving Multi-Dimensional Structure for Parameter-Efficient NNs** | Co-author | Architectures | Preprint (AAAI 2027 review) | [arXiv](https://arxiv.org/abs/2503.17353) |

---

### Featured Tools, Libraries & Games

- **[`CX_DB8`](https://github.com/Hellisotherpeople/CX_DB8)** - Unsupervised, biasable extractive summarizer & semantic search engine (`uvx` ready)
- **[`fog-of-war`](https://github.com/Hellisotherpeople/fog-of-war)** - WWII python-tcod roguelike where you are one soldier and the whole war is simulated around you
- **[`multiplicity`](https://github.com/Hellisotherpeople/multiplicity)** - Local MLX voice manifold & native macOS menu bar app (Qwen3.5 + Qwen3-TTS, pure `min_p` sampling)
- **[`DeepDebater`](https://github.com/Hellisotherpeople/DeepDebater)** - Automated & choreographed competitive policy debate multi-agent system with Python TUI (`uvx` ready)
- **[`Constrained-Text-Generation-Studio`](https://github.com/Hellisotherpeople/Constrained-Text-Generation-Studio)** - Compositional lexical, semantic & phonetic constrained decoding studio (`uvx` ready)
- **[`omp-samplers`](https://github.com/Hellisotherpeople/omp-samplers)** & **[`omp-structured`](https://github.com/Hellisotherpeople/omp-structured)** - Per-prompt `llama.cpp` sampler chains & constrained decoding / tool-flow control for `oh-my-pi`
- **[`Language-games`](https://github.com/Hellisotherpeople/Language-games)** - Word-vector guessing & analogy games (`uvx` ready)
- **[`ACTUALLY-Randy-Random`](https://github.com/Hellisotherpeople/ACTUALLY-Randy-Random)** - Configurable RimWorld 1.6 storyteller with truly random threats, rewards, and timing
- **[`Geist`](https://github.com/Hellisotherpeople/Geist)** - Philosophy-inspired roguelike with Dijkstra maps (`uvx` ready)
