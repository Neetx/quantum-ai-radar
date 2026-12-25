# Quantum AI Radar

![trends](https://img.shields.io/badge/trends-18-3266ad?style=flat-square) ![accelerating](https://img.shields.io/badge/accelerating-11-e8590c?style=flat-square) ![watchlist](https://img.shields.io/badge/watchlist-33-6c757d?style=flat-square) ![updated](https://img.shields.io/badge/updated-2026--12--25-2f9e44?style=flat-square)

Autonomous radar tracking the quantum-computing research frontier and its intersection with AI — quantum machine learning, enabling hardware and error correction, and the classical-quantum boundary — for quantum-computing researchers. Generated from [TRENDS.md](TRENDS.md).

**Since last scan (2026-12-24):**
- **A major SDK release bundles fault-tolerant compilation and decoder dispatch into one framework** · [Practical QEC tooling](TRENDS.md#id-trend-001-practical-qec-tooling-near-term-error-detection-and-the-path-to-ftqc) — [PennyLane 2.0](https://pennylane.ai/blog) ships Backline decoder dispatch (GPU/FPGA) built directly into the compiler.
- **A Fermilab team sizes a recurrent neural decoder for real-time FPGA deployment, including inside the cryostat** · [Practical QEC tooling](TRENDS.md#id-trend-001-practical-qec-tooling-near-term-error-detection-and-the-path-to-ftqc) — [GRU-based surface-code decoders](https://arxiv.org/abs/2612.17631) sized against the hardware timing budget classical decoding electronics actually face.
- **AI tools help settle a quantum Gibbs sampler's mixing time across an Ising phase transition** · [LLM/agentic quantum reasoning](TRENDS.md#id-trend-009-llmagentic-ai-reasoning-about-quantum-circuits-algorithms-and-proofs) — [logarithmic, polynomial or exponential mixing](https://arxiv.org/abs/2612.38475) depending on phase, Lean-4-verified in 2D.
- **A hybrid Rydberg-processor reservoir puts a shot-budget theory question on real hardware** · [Quantum reservoir computing](TRENDS.md#id-trend-008-quantum-reservoir-computing-fixed-quantum-dynamics-as-a-trainable-readout-feature-map) — [measurement-efficient hybrid reservoir computing](https://arxiv.org/abs/2612.39327) on a neutral-atom register.

## Trends

🌱 0 · 📈 6 · 🚀 11 · 🌊 0 · 🏔 0 · 📉 0 · 💤 1

| trend | stage | latest signal |
|-------|-------|---------------|
| [Practical QEC tooling](TRENDS.md#id-trend-001-practical-qec-tooling-near-term-error-detection-and-the-path-to-ftqc) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.17631) |
| [QML trainability](TRENDS.md#id-trend-004-qml-trainability-barren-plateaus-and-noise-robustness-theory) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.38417) |
| [Quantum-advantage scrutiny](TRENDS.md#id-trend-006-quantum-advantage-skepticism-dequantization-honest-baselines-and-nisq-advantage-refutations) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.37793) |
| [Quantum reservoir computing](TRENDS.md#id-trend-008-quantum-reservoir-computing-fixed-quantum-dynamics-as-a-trainable-readout-feature-map) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.37910) |
| [LLM/agentic quantum reasoning](TRENDS.md#id-trend-009-llmagentic-ai-reasoning-about-quantum-circuits-algorithms-and-proofs) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.38475) |
| [Quantum-advantage frontier](TRENDS.md#id-trend-011-quantum-advantage-frontier-provable-learning-separations-and-honest-quantum-classical-crossovers) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.38629) |
| [AI-for-quantum (circuit synthesis)](TRENDS.md#id-trend-012-ai-for-quantum-circuit-synthesis-leg-generativetransformer-models-that-directly-synthesize-quantum-circuits) | 🚀 accelerating | [2026-12-24](https://arxiv.org/abs/2612.38080) |
| [AI-for-quantum (hardware)](TRENDS.md#id-trend-002-ai-for-quantum-hardware-leg-classical-ml-for-quantum-hardware-control-calibration-decoding-and-circuit-design) | 🚀 accelerating | [2026-12-22](https://arxiv.org/abs/2612.37364) |
| [Quantum kernels & feature maps](TRENDS.md#id-trend-015-quantum-kernels--feature-maps-expressivity-encoding-budgets-and-application-scale-benchmarking) | 🚀 accelerating | [2026-12-12](https://arxiv.org/abs/2612.20056) |
| [Hamiltonian-parameter learning](TRENDS.md#id-trend-014-learning-hamiltonian-and-dissipative-rate-parameters-of-quantum-systems-from-data) | 🚀 accelerating | [2026-12-08](https://arxiv.org/abs/2612.10242) |
| [QML generalization theory](TRENDS.md#id-trend-007-qml-generalization-theory-bounds-phenomenology-and-the-reference-structure-requirement) | 🚀 accelerating | [2026-12-04](https://arxiv.org/abs/2612.06689) |
| [Neural Quantum States](TRENDS.md#id-trend-005-neural-quantum-states-classical-neural-network-ansätze-for-quantum-many-body-wavefunctions) | 📈 emerging | [2026-12-22](https://arxiv.org/abs/2612.36616) |
| [Agentic AI lab automation](TRENDS.md#id-trend-013-agentic-ai-directly-operating-quantum-hardware-and-lab-infrastructure-end-to-end) | 📈 emerging | [2026-12-21](https://arxiv.org/abs/2612.34082) |
| [Quantum components for LLMs](TRENDS.md#id-trend-019-quantum-circuits-as-components-inside-classical-large-language-model-pipelines-adapters-memory-and-transformer-block-replacement) | 📈 emerging | [2026-12-15](https://arxiv.org/abs/2612.24643) |
| [Quantum generative models](TRENDS.md#id-trend-003-quantum-generative-models-circuits-for-generative-and-sequential-learning) | 📈 emerging | [2026-12-11](https://arxiv.org/abs/2612.18058) |
| [SQD extensions](TRENDS.md#id-trend-018-sample-based-quantum-diagonalization-sqd-extending-a-hybrid-sampling-diagonalization-technique-beyond-its-chemistry-origins) | 📈 emerging | [2026-12-11](https://arxiv.org/abs/2612.18880) |
| [QML/QEC security](TRENDS.md#id-trend-017-qmlqec-security-adversarial-attacks-on-and-defenses-for-quantum-classical-ml-components) | 📈 emerging | [2026-12-08](https://arxiv.org/abs/2612.08831) |
| [Quantum transformers and attention](TRENDS.md#id-trend-016-quantum-transformers-and-attention-pqc-based-attention-mechanisms-for-sequence-and-signal-processing) | 💤 dormant | [2026-11-12](https://arxiv.org/abs/2611.15250) |

## Worth studying

- [Mixing of Quantum Gibbs Samplers Across the Phase Transition of the Transverse-Field Ising Model](https://arxiv.org/abs/2612.38475) — Chen, Ding, Lu: logarithmic/polynomial/exponential mixing-time regimes across the TFIM phase transition, AI-assisted and Lean-4-verified in 2D.
- [Introducing PennyLane 2.0](https://pennylane.ai/blog) — Xanadu: an open-beta SDK major version with resource-estimation, FT-compilation tooling and the Backline decoder interface built in.
- [On the quantum complexity of free fermions in disguise](https://arxiv.org/abs/2612.37507) — Pozsgay: a compact quantum circuit for exact eigenstates of "free fermions in disguise" spin chains, with ChatGPT credited for the key transformations and calculations.
- [Iterative quantum-selected configuration interaction for a GPCR drug target](https://arxiv.org/abs/2610.23108) — a UCL/TUM/LMU/LRZ/QMatter/NVIDIA/Evotec/Toronto/IQM team: SQD sampling on a real IQM processor plus 1,200-GPU classical post-processing for a genuine drug-discovery active space, no advantage claimed.
- [RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories](https://arxiv.org/abs/2612.34082) — Zhou, Hu, Xu et al.: a 20-workflow, 8-task-family benchmark for autonomous-lab agent capability; the best agent aced compilation but stumbled on inferring physical properties from measurements.
- [Learning to Prepare Many-Body States from Randomized Measurements](https://arxiv.org/abs/2612.32750) — Xiao, Xu, Wu, Zhao, Fan, Zeng: maps one equilibrium measurement record to a reusable state-preparation circuit, transferred to a real 16-qubit Fermi-Hubbard experiment.
- [Flexible quantum error correction in silicon](https://arxiv.org/abs/2612.31343) — IBM Silicon Spin Qubit Team: the first QEC demonstration on a silicon-spin-qubit platform, broadening the field's hardware base.
- [Towards evaluation-ready QKD key rates](https://arxiv.org/abs/2612.30233) — Huber, Verghese, Croci, Kasper, Tomamichel, Tan, George: an honest account of an AI-agent attempt at a complete QKD security proof and key-rate engine.
- [Quantum optimization with exact geodesic transport](https://www.nature.com/articles/s41534-026-01425-6) — Ferreira-Martins, Farias, Camilo et al.: cuts gradient-estimation cost 62.5% over quantum natural gradient, with real-hardware training on IonQ's Forte processor.
- [Iterative Krylov-based Quantum Sampling for combinatorial optimization](https://arxiv.org/abs/2612.28270) — Im, Park: beats QAOA baselines on real IBM processors up to 154 qubits without any variational parameter training.
- [Efficient Classical Simulation of Quantum Kernels Based on Instantaneous Quantum Polynomial Embeddings](https://arxiv.org/abs/2612.25597) — Egginger, Mandl, Kueng, Kofler: a provably efficient classical simulation protocol for quantum kernels built from IQP embeddings — a concrete, checkable test for a widely-used QML data-encoding family.
- [Robust Passive Quantum Memory in Three Dimensions, Part I](https://arxiv.org/pdf/2611.21749) — Patrick Hayden: working with Gemini 4, settles that passive quantum memory is possible in 3D, a question open since Kitaev, Lean-4-verified.

## Community pulse

_Unverified intake — community signals, not trend evidence._

- Hacker News's quantum-tagged front page carried no stories this pass.
- Quantum Zeitgeist's own writeups surfaced an AI-assisted Gibbs-sampler mixing-time proof and an IBM Research quantum-speedup-with-remote-payoff result the main sweep also caught.
- r/QuantumComputing and the YouTube Qiskit/Sabine Hossenfelder feeds have both needed non-default fetch methods this week; neither recovered this pass.

---

**Output map:** [TRENDS.md](TRENDS.md) · [watchlist (33)](TRENDS.md#observation_queue) · [reports/](reports/) · daily: [2026-12-25](reports/2026-12-25.md) · weekly: [2026-W51](reports/weekly/2026-W51.md) · [AGENTS.md](AGENTS.md) · [SOURCES.md](SOURCES.md)
