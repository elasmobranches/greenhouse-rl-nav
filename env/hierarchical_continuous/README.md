# `env/hierarchical_continuous/`

Prototype two-level continuous hierarchical RL environments evaluated in `scripts/experiments/hierarchical_*_continuous.py`.

| File | Role |
|---|---|
| `continuous_lane_executor_env.py` | Low-level continuous executor conditioned on a target lane `x`-coordinate (`29-dim` obs) |
| `high_level_continuous_env.py` | High-level discrete lane selector (`Discrete(4)`, `8-dim` obs) wrapping a trained continuous low-level policy |
