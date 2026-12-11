# `scripts/train/`

Main training scripts for Steps 1–4. Checkpoints are saved under `models/` (ignored by Git).

| Script | Stage & Policy | Command |
|---|---|---|
| `step1.py` | Step 1 — Flat `MaskablePPO` (`FarmEnv`) | `python -m scripts.train.step1` |
| `step2.py` | Step 2 — Hierarchical `PPO` (`LaneExecutorEnv` + `HighLevelFarmEnv`) | `python -m scripts.train.step2` |
| `step3.py` | Step 3 — Distance obs + Hierarchical `DQN` | `python -m scripts.train.step3` |
| `step4.py` | Step 4 — Continuous 2D `SAC` (`ContinuousFarmEnvCurriculum`, `level=2`, `VecNormalize`) | `python -m scripts.train.step4` |
