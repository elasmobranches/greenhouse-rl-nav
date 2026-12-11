# `env/hierarchical/`

Discrete two-level hierarchical RL environments used in Steps 2 and 3.

| File | Role |
|---|---|
| `lane_executor_env.py` | Low-level (`LL`) environment that navigates to a target lane and completes all adjacent crops (`Box(0, 1, (900,))`, `Discrete(7)` + `action_masks()`) |
| `high_level_env.py` | High-level (`HL`) lane-selection environment (`Discrete(5)`); Step 2 uses 5-dim lane completion rates (`include_distances=False`) and Step 3 adds 5 normalized lane distances (`include_distances=True`, 10-dim) |
