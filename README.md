# greenhouse-rl-nav

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB)](https://www.python.org/)
[![Gymnasium](https://img.shields.io/badge/Gymnasium-0.29+-008080)](https://gymnasium.farama.org/)
[![Stable-Baselines3](https://img.shields.io/badge/SB3-2.3+-orange)](https://stable-baselines3.readthedocs.io/)

**English** | [한국어](README.ko.md)

Custom **Gymnasium** reinforcement learning environments and progressive policy benchmarks for autonomous greenhouse robot navigation and crop-task execution under partial observability.

Starting from a flat discrete policy (`MaskablePPO`), the project systematically expands to **hierarchical RL** (`PPO` / `DQN` high-level lane selection + masked low-level lane execution) and **continuous velocity control** (`SAC` with compact ego-centric observations and navigation flags).

## Policy Architecture & Progression

```mermaid
flowchart LR
    S1["Step 1: Flat RL<br/>MaskablePPO (720-dim -> 7 actions)"] --> S2["Step 2: Hierarchical PPO<br/>HL: Lane Completion (5-dim)"]
    S2 --> S3["Step 3: Hierarchical DQN<br/>HL: Completion + Distance (10-dim)"]
    S3 --> LL["Low-Level Lane Executor<br/>Masked PPO (900-dim -> 7 actions)"]
    S3 --> S4["Step 4: Continuous 2D Control<br/>SAC + VecNormalize (28-dim -> vx, vy)"]
```

---

## Live Policy Demos

| Step 1: Flat RL (`MaskablePPO`) | Step 2: Hierarchical `PPO` |
|---|---|
| ![Step 1 demo](assets/demos/step1.gif) | ![Step 2 demo](assets/demos/step2.gif) |

| Step 3: Distance Obs + Hierarchical `DQN` | Step 4: Continuous Control (`SAC`) |
|---|---|
| ![Step 3 demo](assets/demos/step3.gif) | ![Step 4 demo](assets/demos/step4.gif) |

---

## Key Results

### Stage-Wise Progression (Steps 1–4)

| Stage | Environment & Map | Policy | Success Rate | Coverage | Steps (Mean ± SD) | Eval Episodes |
|---|---|---|---:|---:|---:|---:|
| **Step 1** | Discrete flat (`12 × 15`, 64 crops, 5 lanes) | `MaskablePPO` | 96.0% | 99.8% | 147 ± 80 | 50 |
| **Step 2** | Discrete hierarchical (`12 × 15`, 64 crops) | `PPO` HL + masked LL | 98.0% | 99.8% | 198 ± 349 | 50 |
| **Step 3** | Discrete hierarchical + lane distances (`12 × 15`) | `DQN` HL + masked LL | **100.0%** | **100.0%** | **141 ± 3** | 50 |
| **Step 4** | Continuous 2D (`9 × 12`, 30 crops, 4 lanes)* | `SAC` (28-dim obs + `VecNormalize`) | 96.7% | 99.9% | 157 ± 194 | 30 |

*\*Note: Step 4 evaluates continuous velocity control on a smaller `9 × 12` greenhouse map (`n_beds=3, field_height=5`, 30 crops) compared with Steps 1–3 (`12 × 15`, `n_beds=4, field_height=8`, 64 crops). In Step 3, the learned `DQN` high-level selector matched a deterministic nearest-lane Greedy heuristic (`100%` success, `141.4` avg steps, `2.0` lane visits over 30 seeds).*

### Algorithm & Design Insights

| Experiment | Comparison | Key Finding |
|---|---|---|
| **Discrete action masking** (`500k` steps) | `MaskablePPO` (**96%**) vs `RecurrentPPO` (`0%`) | Invalid-action masking is critical in constrained aisle layouts |
| **Continuous algorithms** (`9 × 12`, `level=2`) | `SAC` (**96.7%**, 2.0M) vs `TQC` (`3.3%`, 1.5M) vs `TD3` (`0%`, 1.5M) | Maximum-entropy exploration (`SAC`) solved sparse multi-crop navigation under these settings |
| **Continuous obs/reward shaping** | 124-dim base (`0%`) → potential shaping (`6%`) → `+ nav_flags` (`56%`) → compact 28-dim (`96.7%`) | Compact ego-centric crop features + wall-clearance flags unlocked continuous control |

<p align="center">
  <img src="assets/figures/map_structure.png" width="46%" alt="Greenhouse grid map structure"/>
  <img src="assets/figures/results_algo_comparison.png" width="51%" alt="Algorithm comparison"/>
  <br/>
  <em>Left: Two-sided greenhouse crop-bed layout (12 × 15, 64 crop cells, 5 navigable lanes). Right: Algorithm comparison across discrete (RecurrentPPO) and continuous (TD3, TQC, SAC) setups.</em>
</p>

<p align="center">
  <img src="assets/figures/results_greedy_vs_rl.png" width="75%" alt="Greedy vs RL DQN high-level comparison"/>
  <br/>
  <em>Step 3 diagnostic: DQN high-level lane selection vs deterministic nearest-lane Greedy heuristic (n = 30 seeds, both 100% success and 141.4 mean steps).</em>
</p>

For the full design rationale, reward engineering, and negative-result analysis (including continuous hierarchical RL attempts), see [`docs/report.md`](docs/report.md) *(in Korean)*.

---

## Environment Overview

| Aspect | Discrete (`FarmEnv` / `hierarchical`) | Continuous (`ContinuousFarmEnvCurriculum`) |
|---|---|---|
| **Map & partial observability** | `12 × 15` grid, 64 crops (60% healthy, 25% harvest, 15% pest); states hidden until scouted | `9 × 12` m continuous space, 30 crops; automatic scouting (`r = 0.9 m`) and action (`r = 0.7 m`) |
| **Observation space** | Flat: `Box(0, 1, (720,))` · LL: `(900,)` · HL: `(5,)` or `(10,)` with lane distances | Compact `Box(-1, 1, (28,))`: pose (4) + 4-dir `nav_flags` (4) + 5 nearest pending crops (20) |
| **Action space** | `Discrete(7)` with dynamic `action_masks()` (4 moves + scout/harvest/pest); HL: `Discrete(5)` | `Box(-1, 1, (2,))`: 2D velocity `(vx, vy)` scaled to `0.4 m/step` |

---

## Quick Start

Python 3.10+ is recommended.

```bash
pip install -r requirements.txt
pytest tests -q
```

All scripts are run as modules from the repository root. Trained checkpoints are saved under `models/` (excluded from Git; run the corresponding `scripts.train.*` command before evaluation or GIF recording):

```bash
# Train Steps 1–4
python -m scripts.train.step1
python -m scripts.train.step2
python -m scripts.train.step3
python -m scripts.train.step4

# Evaluate Steps 1–3 and Greedy baseline (requires trained checkpoints in models/)
python -m scripts.evaluate.compare_steps
python -m scripts.evaluate.compare_greedy

# Record Step 3 & Step 4 GIF demos (requires trained checkpoints in models/)
python -m scripts.record.step3
python -m scripts.record.step4
```

---

## Repository Structure

```text
.
├── env/                        # Custom Gymnasium environments (discrete, hierarchical, continuous)
│   ├── hierarchical/           # Step 2 & 3 discrete hierarchical LL / HL environments
│   └── hierarchical_continuous/# Continuous hierarchical RL prototype environments
├── scripts/
│   ├── train/                  # Step 1–4 training entry points
│   ├── evaluate/               # Step 1–3 comparison and Greedy baseline evaluation
│   ├── record/                 # Step 3 & 4 GIF demo recorders
│   └── experiments/            # Comparative and negative-result experiments (TD3, TQC, RecurrentPPO, etc.)
├── tests/                      # Unit tests for map generation, action masking, and environments
├── models/                     # Local checkpoint directory (ignored by Git)
├── assets/
│   ├── demos/                  # Step 1–4 animated GIF demos
│   └── figures/                # Map diagram and evaluation plots
└── docs/                       # Detailed Korean technical report (docs/report.md)
```

Every directory includes its own `README.md`.
