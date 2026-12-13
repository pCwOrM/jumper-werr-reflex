# 🦀 Jumper WERR Reflex & Dual Biomech Skins

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![MuJoCo](https://img.shields.io/badge/MuJoCo-3.17.0-brightgreen.svg)](https://mujoco.org)
[![Platform](https://img.shields.io/badge/Robot-Jumper_22--DoF-orange.svg)](https://github.com/KingKongRobotics/jumper)
[![Challenge](https://img.shields.io/badge/Competition-Crab_Robot_Challenge_2026-red.svg)](https://beunlimited.me/en/events/crab-robot-challenge-2026)

Official submission repository for the **Crab Robot Challenge 2026**, hosted by **KingKong Robotics** on the [BeUnlimited](https://beunlimited.me/en/events/crab-robot-challenge-2026) platform.

This project introduces two fully verified, production-ready community skins (`kk-skin-package/3` standard) and a 22-DoF kinematic reflex simulation harness for **Jumper**, the 22-DoF biomimetic crab robot.

---

## 🌟 Contenders Overview

| Concept | Theme & Philosophy | Package | Verification Status |
| :--- | :--- | :--- | :--- |
| **WERR Nazar Sentinel** | Anatolian evil-eye ceramic porcelain talisman & concentric defense telemetry | [`werr-nazar-sentinel.skin`](skins/werr-nazar-sentinel.skin) | ✅ `Passed (MuJoCo 3.17.0)` |
| **WERR Akıncı Cyber-Mech** | Aerospace Damascus titanium & forged carbon tactical debris clearance | [`werr-akinci-cyber.skin`](skins/werr-akinci-cyber.skin) | ✅ `Passed (MuJoCo 3.17.0)` |

### 🧿 1. WERR Nazar Sentinel Crab
Combining cultural cyber-heritage with bio-mechanical multi-legged agility. Designed with Ottoman cobalt blue enamel, porcelain white ceramic limbs, and radiant imperial gold accents.

| Concept Vision | 3D MuJoCo Physics Model |
| :---: | :---: |
| ![Nazar Concept](media/nazar_concept.jpg) | ![Nazar Simulation](media/nazar_sim.png) |

* **Live Thread:** [https://x.com/pCwOrM/status/2113646229431169146](https://x.com/pCwOrM/status/2113646229431169146) · **16s 60fps MuJoCo Video:** [https://x.com/pCwOrM/status/2113646232274907392](https://x.com/pCwOrM/status/2113646232274907392)

---

### ⚡ 2. WERR Akıncı Cyber-Mech
Engineered for rapid urban debris traversal and reconnaissance. Features lightweight forged carbon panels, Damascus titanium joint sleeves, and laser-cyan sensor nodes.

| Concept Vision | 3D MuJoCo Physics Model |
| :---: | :---: |
| ![Akıncı Concept](media/akinci_concept.jpg) | ![Akıncı Simulation](media/akinci_sim.png) |

* **Live Thread:** [https://x.com/pCwOrM/status/2113646523841913266](https://x.com/pCwOrM/status/2113646523841913266) · **16s 60fps MuJoCo Video:** [https://x.com/pCwOrM/status/2113646526543049103](https://x.com/pCwOrM/status/2113646526543049103)

---

## 🔬 Kinematic Reflex Architecture

The 22 degrees of freedom on Jumper are decoupled across four coordinated quadrants ($Q_1..Q_4$) using a harmonic reflex model augmented with a supercritical pitchfork bifurcation:

$$\frac{d\phi}{dt} = \mu \phi - \beta \phi^3 + \Omega(t)$$

* **Spontaneous Symmetry Breaking ($\mu = 0.20$):** Spontaneously resolves lateral crab-walk deadlocks when encountering physical obstacles without requiring deep neural re-planning.
* **Harmonic Resonance Matrix:** Coordinates alternating tetrapod/tripod gait cycles with active claw counterbalancing torques.
* **Cadence Ballistic Jump:** High-thrust spring compression with dynamic airborne flare and soft 4-point landing stabilization.

---

## 🛠️ Verification & Simulation Quickstart

Both skins conform strictly to KingKong Robotics' `kk-skin-package/3` protocol and pass native MuJoCo forward verification.

### 1. Verify with Shellflow CLI
```bash
python scripts/shellflow.py verify-package \
    --profile robots/jumper/profile.json \
    --mujoco \
    skins/werr-nazar-sentinel.skin
```

Expected output:
```json
{"ok": true, "schema": "kk-skin-package/3", "platform_id": "jumper", "whole_robot": {"links": 41, "joints": 22}, "native_mujoco": {"passed": true}}
```

### 2. Standalone Quick Simulation
```python
import mujoco

# Load assembled skin scene
model = mujoco.MjModel.from_xml_path("unpacked_skins/werr-nazar-sentinel/assembled/jumper/scene.xml")
data = mujoco.MjData(model)
mujoco.mj_step(model, data)
print("Robot base height:", data.qpos[2])
```

---

## 📜 Acknowledgements & License

- Special thanks to the **KingKong Robotics** team for open-sourcing the remarkable 22-DoF Jumper crab robot platform.
- Appearance packages and simulation harness are distributed under the [Apache-2.0 License](LICENSE).
- Developed with pride from Türkiye 🇹🇷.

---

## 🏛️ Associated Formal Verification, World Records & Scientific Corpus

All monographs, formal Lean 4 specifications, and empirical datasets across the **WERR & ITouch Systems Research Group** are permanently archived on **CERN Zenodo**, **arXiv**, **Elsevier SSRN**, and **Hugging Face**.  
*(Primary links use **CERN Zenodo Concept DOIs / Çatı DOI**, which automatically resolve to the latest published version while preserving exact version-pinned reproducibility.)*

| # | Pillar / Monograph | Core Contribution & Focus | 👑 Concept DOI (Always Latest) | 📌 Latest Version DOI | arXiv / SSRN / Hugging Face & Verification Status | Primary Repository |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Paper 1: FNS** | Constant-Storage Procedural Weight Derivation via Complex Quadratic Boundary Dynamics (v4.0) | [**`10.5281/zenodo.22774934`**](https://doi.org/10.5281/zenodo.22774934) | [`10.5281/zenodo.24495977`](https://doi.org/10.5281/zenodo.24495977) | [`arXiv:2611.32393 [cs.LG]`](https://arxiv.org/abs/2611.32393) • [**SSRN: 7659198**](https://papers.ssrn.com/abstract=7659198) • 4 Apertures, 10-Fold CV (`10.7x–129x` Flash) | [`pCwOrM/fractal-neural-synthesis`](https://github.com/pCwOrM/fractal-neural-synthesis) |
| **02** | **Paper 2: OED** | Orbital Error Dynamics, Ephemeral Parameter Resonance & CD4+ Gating (v1) | [**`10.5281/zenodo.22900464`**](https://doi.org/10.5281/zenodo.22900464) | [`10.5281/zenodo.22900465`](https://doi.org/10.5281/zenodo.22900465) | [`arXiv:2609.30115`](https://arxiv.org/abs/2609.30115) • [🤗 HF Paper](https://huggingface.co/papers/2609.30115) *(Verified)* • `TR 2026/016285` | [`pCwOrM/fractal-neural-synthesis`](https://github.com/pCwOrM/fractal-neural-synthesis) |
| **03** | **Paper 3: WERR Map** | Universal Natural Language Decision Map & Real-Time Edge Triage (v2) | [**`10.5281/zenodo.22867425`**](https://doi.org/10.5281/zenodo.22867425) | [`10.5281/zenodo.22939253`](https://doi.org/10.5281/zenodo.22939253) | [`arXiv:2609.25498`](https://arxiv.org/abs/2609.25498) • [🤗 HF Paper](https://huggingface.co/papers/2609.25498) • [🤗 HF Dataset](https://huggingface.co/datasets/pCwOrM/werr_open_decisions) | [`pCwOrM/werr`](https://github.com/pCwOrM/werr) • [`pCwOrM/answerr`](https://github.com/pCwOrM/answerr) |
| **04** | **Paper 4: Werracle** | Constant-Storage EVM Procedural Oracles, Multi-Chain OEV Surveillance & Formal Models (v2.0) | [**`10.5281/zenodo.22942598`**](https://doi.org/10.5281/zenodo.22942598) | [`10.5281/zenodo.24732862`](https://doi.org/10.5281/zenodo.24732862) | [`arXiv:2609.30719`](https://arxiv.org/abs/2609.30719) • [**SSRN: 7626279**](https://papers.ssrn.com/abstract=7626279) • [🤗 HF Paper](https://huggingface.co/papers/2609.30719) | [`pCwOrM/werracle`](https://github.com/pCwOrM/werracle) • [`pCwOrM/werralem`](https://github.com/pCwOrM/werralem) |
| **05** | **Paper 5: Formal Lean 4** | Constant-Storage Procedural Synthesis: Lean 4 Verification & 40-Core Validation | [**`10.5281/zenodo.22774934`**](https://doi.org/10.5281/zenodo.22774934) | [`10.5281/zenodo.22867037`](https://doi.org/10.5281/zenodo.22867037) | [`arXiv:2609.33066`](https://arxiv.org/abs/2609.33066) • [🤗 HF Paper](https://huggingface.co/papers/2609.33066) • **Lean 4 (`10 Theorems, 0 sorry`)** | [`pCwOrM/werr`](https://github.com/pCwOrM/werr) • [`pCwOrM/werracle`](https://github.com/pCwOrM/werracle) |
| **06** | **Paper 6: GAP-Lean4** | Machine-Checked Computational Group Theory: Schreier-Sims & BSGS Sifting (v2) | [**`10.5281/zenodo.23092708`**](https://doi.org/10.5281/zenodo.23092708) | [`10.5281/zenodo.23156544`](https://doi.org/10.5281/zenodo.23156544) | [`arXiv:2609.38492`](https://arxiv.org/abs/2609.38492) • [🤗 HF Paper](https://huggingface.co/papers/2609.38492) • **Lean 4 (`35 Theorems, 0 sorry`)** | [`pCwOrM/gap-lean4-port`](https://github.com/pCwOrM/gap-lean4-port) |
| **07** | **Paper 7: Black Hole v5** | Unitary Black Hole Page Curve via Dynamical Horizon Orbifolds & GKP Stabilizers (v5) | [**`10.5281/zenodo.22961999`**](https://doi.org/10.5281/zenodo.22961999) | [`10.5281/zenodo.23072120`](https://doi.org/10.5281/zenodo.23072120) | `S(t=1) = 0.00` · `Tr(ρ²) = 1.00` · `R² = 0.9822` · **573× Stress Quench** • **Lean 4 (`10 Theorems`)** | [`pCwOrM/fractal-neural-synthesis`](https://github.com/pCwOrM/fractal-neural-synthesis) • [`pCwOrM/werr`](https://github.com/pCwOrM/werr) |
| **08** | **Paper 8: WerrSoma** | Bio-Synthetic Neuromorphic Interfacing with 158K-Neuron *Drosophila* Connectome (v1) | [**`10.5281/zenodo.22996625`**](https://doi.org/10.5281/zenodo.22996625) | [`10.5281/zenodo.22996626`](https://doi.org/10.5281/zenodo.22996626) | `arXiv:submit/8161759` • [Live 3D Portal (`werrsoma.answerr.me`)](https://werrsoma.answerr.me/) • `TR 2026/016633` | [`Lexovian/WerrSoma`](https://github.com/Lexovian/WerrSoma) • [`pCwOrM/WerrSoma`](https://github.com/pCwOrM/WerrSoma) |
| **09** | **Paper 9: WerreduR** | Procedural Pedagogy: Resolving the Saturn School Disequilibrium Paradox (v2) | [**`10.5281/zenodo.22999420`**](https://doi.org/10.5281/zenodo.22999420) | [`10.5281/zenodo.23128224`](https://doi.org/10.5281/zenodo.23128224) | [**SSRN: 7641538**](https://papers.ssrn.com/abstract=7641538) *(Distributed)* • **Lean 4 (`7 Theorems, 0 sorry`)** • [Live Portal](https://pcworm.github.io/WerreduR/) | [`jesmaat/WerreduR`](https://github.com/jesmaat/WerreduR) • [`pCwOrM/WerreduR`](https://github.com/pCwOrM/WerreduR) |
| **10** | **Paper 10: Schönhage** | Bipartite Carrier Compression in Schönhage Trilinear Multiplication Tensors (v2) | [**`10.5281/zenodo.23232541`**](https://doi.org/10.5281/zenodo.23232541) | [`10.5281/zenodo.23295370`](https://doi.org/10.5281/zenodo.23295370) | [`arXiv:2610.14263`](https://arxiv.org/abs/2610.14263) • [🤗 HF Paper](https://huggingface.co/papers/2610.14263) • [CrocSwap #226 (`50d76881`)](https://github.com/CrocSwap/integer-mult-bounds/pull/226) | [`pCwOrM/integer-mult-bounds`](https://github.com/pCwOrM/integer-mult-bounds) |
| **11** | **Paper 11: Sun Language (*Güneş Dili*)** | Deterministic Morpho-Semantic Tokenization, 53-TET Field & Algebraic Morphotactics in Lean 4 (v2.0) | [**`10.5281/zenodo.23273005`**](https://doi.org/10.5281/zenodo.23273005) | [`10.5281/zenodo.25154049`](https://doi.org/10.5281/zenodo.25154049) | **Lean 4.21 (`73 Theorems, 0 sorry`)** • [Live Studio](https://pcworm.github.io/gunes-dili/) • [Library](https://pcworm.github.io/gunes-dili/library/) | [`pCwOrM/gunes-dili`](https://github.com/pCwOrM/gunes-dili) |
| **12** | **Paper 12: Niemeier A₈³** | Machine-Certified 24D Niemeier Lattice A₈³, K3 Hodge Duality & Umbral Moonshine (v1) | [**`10.5281/zenodo.23324066`**](https://doi.org/10.5281/zenodo.23324066) | [`10.5281/zenodo.23324067`](https://doi.org/10.5281/zenodo.23324067) | **Zenodo Archival Only** • **Lean 4 (`0 sorry, 0 axioms`)** • `χ(X) = 24` · `order(G_glue) = 27` · `ℓ = 9` | [`pCwOrM/niemeier-a8-umbral-moonshine`](https://github.com/pCwOrM/niemeier-a8-umbral-moonshine) |
| **13** | **Paper 13: GDT v3.0** | Machine-Certified Lean 4 Formalization of the General Divisor Theorem (v2) | [**`10.5281/zenodo.23316068`**](https://doi.org/10.5281/zenodo.23316068) | [`10.5281/zenodo.23425590`](https://doi.org/10.5281/zenodo.23425590) | **Lean 4 (`81 Theorems, 0 sorry`)** • Companion v1: [`10.5281/zenodo.23426323`](https://doi.org/10.5281/zenodo.23426323) ([`v1: 23426324`](https://doi.org/10.5281/zenodo.23426324)) | [`pCwOrM/general-divisor-theorem`](https://github.com/pCwOrM/general-divisor-theorem) |
| **14** | **Paper 14: Elliptic Sieve** | Multi-Layer Algebraic Sieve & Vélu Isogeny Engine: 230 Curves on NSF ICARM (v1) | [**`10.5281/zenodo.23436282`**](https://doi.org/10.5281/zenodo.23436282) | [`10.5281/zenodo.23436283`](https://doi.org/10.5281/zenodo.23436283) | [**NSF ICARM Leaderboard (`user/114`)**](https://elliptic-rank.icarm.cloud/user/114): **30x #1 Gold Records**, 80 Top-3, 100% `log N` | [`pCwOrM/werr-elliptic-sieve`](https://github.com/pCwOrM/werr-elliptic-sieve) |
| **15** | **Paper 15: Empirical OEV** | Empirical OEV & Liquidation Dynamics: Chainlink SVR on Base & Ethereum L1 (v2) | [**`10.5281/zenodo.23623588`**](https://doi.org/10.5281/zenodo.23623588) | [`10.5281/zenodo.23642090`](https://doi.org/10.5281/zenodo.23642090) | [🤗 HF Dataset (`1.16k+ views, 126 likes`)](https://huggingface.co/datasets/pCwOrM/werracle-oev-liquidation-dataset-2026) • 94.4% Aggregate / 98.3% Median SVR Recapture | [`pCwOrM/werracle`](https://github.com/pCwOrM/werracle) • [`pCwOrM/werrealm`](https://github.com/pCwOrM/werrealm) |
| **HW** | **Edge Robotics Core** | Constant-Storage Embedded C/C++11 System-1 Reflex Kernel (`WerrCoreEdge.h` v0.5.1) | [**`10.5281/zenodo.22867425`**](https://doi.org/10.5281/zenodo.22867425) | [`10.5281/zenodo.22939253`](https://doi.org/10.5281/zenodo.22939253) | ATmega328P / ESP32 / RP2040 (`0 Bytes Heap`, `<128B Stack`, `TR 2026/016633`, `pico-dumen-hub#1` Merged · **Lean 4 `13 thms, 0 sorry`**) | [`pCwOrM/WERRobotics`](https://github.com/pCwOrM/WERRobotics) |


---

## 🏆 Global Records, Formal Proofs, Curated Awesome Merges & On-Chain Infrastructure

### 1. Certified Mathematical Records & Formal Verification (`0 sorry`)
* **🥇 NSF ICARM Elliptic Curve Rank Leaderboard ([`elliptic-rank.icarm.cloud/user/114`](https://elliptic-rank.icarm.cloud/user/114)):** **230 certified high-rank elliptic curves** (`#4308–#4537`) over $\mathbb{Q}$ with **100% complete prime conductor factorization ($\log N$)** up to Rank $\ge 19$ (`#4323`), achieving **30 First-Place (#1 Gold) Records**, **80 Podium (Top-3)**, and **418 Top-10** placements across 43 categories (building upon the foundational fibration families of Elkies, Dujella, Rubinstein, and Klagsbrun; supported under NSF Grant `DMS-2425401`).
* **🥇 Schönhage Trilinear Multiplication Tensor Bound ([`arXiv:2610.14263`](https://arxiv.org/abs/2610.14263) • [`CrocSwap/integer-mult-bounds#226`](https://github.com/CrocSwap/integer-mult-bounds/pull/226)):** Constructive 15-round bipartite carrier matching at dimensions $h=23, 25$ eliminating 185 carrier roles and **377,890 physical wires** ($W = 177,284,805 \to 176,906,915$), certifying $\kappa = 826,215,307 / 20,000,000,000,000 \approx 4.131076535 \times 10^{-5}$ ($1.377\times$ net gain over PR #49), formally incorporated into `CrocSwap/integer-mult-bounds` (`commit 50d76881`) and verified in Lean 4 (`0 sorry`).
* **📐 1,642 Machine-Checked Theorems/Lemmas in Lean 4 (`17 Suites · 105 Files · 0 sorry`, plus `1,653` Curated External Axiom-Free Reference Theorems = `3,295` Searchable):**
  * **Lean-TR-Law (`pCwOrM/lean-tr-law` `v0.5.0`, Apache-2.0):** 441 original machine-checked Turkish legislation & human-rights treaty theorems (`27` files, `0 sorry`, zero Mathlib) bridged onto `lexifina/lean-us-law` (`75` CC0-1.0 universal legal logic theorems).
  * **Schönhage Trilinear Tensor Compression (`integer-mult-bounds`):** 397 theorems/lemmas (`0 sorry`, [`arXiv:2610.14263`](https://arxiv.org/abs/2610.14263) · [`10.5281/zenodo.23232541`](https://doi.org/10.5281/zenodo.23232541)).
  * **Computational Group Theory (`gap-lean4-port` Phases 1–3):** 100 theorems/lemmas in Phase 1–2 (`pCwOrM/gap-lean4-port`, `v2.0.1`, [`arXiv:2609.38492v2`](https://arxiv.org/abs/2609.38492) · [`10.5281/zenodo.25019442`](https://doi.org/10.5281/zenodo.25019442)) + 162 theorems/lemmas in Phase 3 (`Lexovian/gap-lean4-port`, `arXiv:submit/8416655 [cs.LO]`, [`10.5281/zenodo.24448459`](https://doi.org/10.5281/zenodo.24448459)).
  * **Erdős Problem #30 Sidon Formalizations (`9` Engines, `224` Theorems, `0 sorry`) & GDT (`v3.1.0`):** 91 theorems in Renewal, Zero-$\Psi$ Microscopic Bochner & Cyclic/Linear Anti-Hyperuniformity ([`10.5281/zenodo.25064340`](https://doi.org/10.5281/zenodo.25064340) · `arXiv:submit/8510442 [cs.LO]`) + 51 theorems in Universal-Field Galois Parity & Lasserre-2 ([`10.5281/zenodo.25069726`](https://doi.org/10.5281/zenodo.25069726) · `arXiv:submit/8511047 [cs.LO]`) + 82 theorems in Waves 42–46 ($O(1)$ Root-Disproof, Subgroup Carry-Sum, $1/11$ Spatial-Residue Uncertainty & `C1` Spectral Idempotency) · **General Divisor Theorem (`GDT v3.1.0`):** 82 theorems/lemmas (`0 sorry`, [`10.5281/zenodo.24663045`](https://doi.org/10.5281/zenodo.24663045)).
  * **Sun Language (`gunes-dili` `v2.0`, `73` theorems), Werracle Fixed-Point (`41`), WerrScienceBridge (`34`), Single-Seed Procedural XOR (`29`, [`arXiv:2612.10752`](https://arxiv.org/abs/2612.10752)), Holomorphic Collatz (`20`, [`arXiv:2611.11641`](https://arxiv.org/abs/2611.11641)), Niemeier $A_8^3$ (`15`), WERRobotics Maritime Helm (`13`, `TR 2026/020266`), WerreduR (`7`) & `werr-pitch-tracker` (`4`):** All `0 sorry` · **External Axiom-Free References (Cited with Attribution):** [`richardsondx/lean-geometry-pde`](https://github.com/richardsondx/lean-geometry-pde) (659 MIT), [`google-deepmind/formal-papers`](https://github.com/google-deepmind/formal-papers) curated `PaperLib` core (630 Apache-2.0, `0 megatheorem`), [`OperatorPhoenix/lean4-standalone-proofs`](https://github.com/OperatorPhoenix/lean4-standalone-proofs) (289 Apache-2.0/CC-BY-4.0), and [`lexifina/lean-us-law`](https://github.com/lexifina/lean-us-law) (75 CC0-1.0) indexed in [`werr.lean_registry`](https://github.com/pCwOrM/werr) & [`hermes-verifiable-math`](https://github.com/pCwOrM/hermes-verifiable-math).
### 2. Curated Ecosystem Recognitions & Benchmark Evaluations
* **Merged Upstream Pull Requests:**
  * ✅ **[`wbierbower/awesome-physics#16`](https://github.com/wbierbower/awesome-physics/pull/16):** Featured in *Quantum Physics* for unitary Black Hole Page Curve simulation.
  * ✅ **[`34j/best-of-lean4#292`](https://github.com/34j/best-of-lean4/pull/292):** Indexed in the curated *Best of Lean 4* theorem proving directory.
  * ✅ **[`yh-yao/awesome-edge-ai-agents#13`](https://github.com/yh-yao/awesome-edge-ai-agents/pull/13) & [`#16`](https://github.com/yh-yao/awesome-edge-ai-agents/pull/16):** Featured for both `werr` / `answerr` and `WerreduR` edge reflex engines.
  * ✅ **[`MartinuzziFrancesco/awesome-scientific-machine-learning#9`](https://github.com/MartinuzziFrancesco/awesome-scientific-machine-learning/pull/9) & [`#10`](https://github.com/MartinuzziFrancesco/awesome-scientific-machine-learning/pull/10):** Featured under *Model Discovery*.
  * ✅ **[`meta-introspector/lean-workers-union#2`](https://github.com/meta-introspector/lean-workers-union/pull/2):** Registered verified member (`gap-lean4-port`).
  * ✅ **Jev Ecosystem & Agentic Benchmarks:** Listed on [`boyuh/Awesome-Jev`](https://github.com/boyuh/Awesome-Jev) (ICT-CAS Survey) & [`awesome-jev#69`](https://github.com/hellogumbo/awesome-jev/issues/69) / `madewithjev`; **100% (49/49)** on [WindTunnel WebMCP (`3.35 ms`, `constant-storage`)](https://github.com/nekuda-ai/WindTunnel/issues/25); **100% Tool Schema Adherence (`0.38 ms`)** on [Sierra Tau-Bench](https://github.com/sierra-research/tau-bench/issues/95); **23.74** on [JevBench v1.4.1 (`7.32 ms`)](https://github.com/fstandhartinger/jevbench/issues/10); **38.0× speedup** on [Jevenator 2](https://github.com/mmastrac/jevenator2/issues/1).

### 3. Sovereign On-Chain Deployments (`Werrium / $WERR`), Multi-Chain Testnets & Grant Pipelines
* **💎 Base L2 Mainnet (`Chain ID: 8453`) — Live & BaseScan Verified:**
  * **Werrium (`$WERR`) Token Contract:** [`0xFfa2c95b68B76af00FBD84295cBA5e5268a996d2`](https://basescan.org/address/0xFfa2c95b68B76af00FBD84295cBA5e5268a996d2) *(Fixed 1,000,000,000 supply, No-Mint, EIP-2612 Gasless Permit, `burnForATP` metabolic compute quota & `burnForReflex` on-chain decision sealing • [Optimism Superchain Token List PR #1391](https://github.com/ethereum-optimism/ethereum-optimism.github.io/pull/1391))*.
  * **Gnosis Safe 2/3 Multisig Treasury:** [`0x7CC5fd367e210F4678Bcfca054cbe0F87291E355`](https://basescan.org/address/0x7CC5fd367e210F4678Bcfca054cbe0F87291E355) (`949,501,000 WERR` locked).
  * **WerrTreasuryTimelock (Vesting & Cliff):** [`0x839A6d7E726D60EA2B587e793aE36342297e8C63`](https://basescan.org/address/0x839A6d7E726D60EA2B587e793aE36342297e8C63) (`40,000,000 WERR` locked).
  * **Aerodrome Finance DEX Liquidity Pools (Base Mainnet):** [`vAMM-WERR/USDC`](https://basescan.org/address/0xdA15b610f7De7A494CD1F7f80B6B73E8b34108A5) & [`vAMM-WERR/WETH`](https://basescan.org/address/0x53D7Ff2ef9B02860bf9F476602832f75594Bfa06).
* **🌐 Multi-Chain Testnets & Grant Tracks:**
  * **Starknet Foundation Seed Grant (*In Screening*):** Cairo 2.x / Sierra `WerracleTripodZMod9` (`single felt252` seed, `~1,420 Cairo steps`, Ekubo v2 LVR extension).
  * **Ethereum Sepolia Testnet (`Chain ID: 11155111`):** `Werrium ($WERR)` at [`0xe6ecc9575B4D52642c55FCf64E8E2d3baa6e6EF7`](https://sepolia.etherscan.io/address/0xe6ecc9575B4D52642c55FCf64E8E2d3baa6e6EF7) & `Werracle` live liquidation arbitrage telemetry.
  * **NEAR Aurora Testnet (`Chain ID: 1313161555`) & Bare-Metal EVM Node (`Chain ID: 4242`):** Live `Werracle.sol` & `WerracleFeeHook.sol` deployments ([`radar.werracle.com`](https://radar.werracle.com)).
  * **Active Research Proposals:** Flashbots MEV Research ([`FRP #205`](https://github.com/flashbots/mev-research/pull/205) & [`PR #206`](https://github.com/flashbots/mev-research/pull/206)), Morpho DAO (`MIP-81` OEV Observatory), Uniswap v4 / Unichain Hook Grants.

