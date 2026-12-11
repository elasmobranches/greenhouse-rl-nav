# `env/`

Custom **Gymnasium** environments for partially observable greenhouse robot navigation and crop-task execution.

## Contents

| Path | Role |
|---|---|
| `constants.py` | Shared cell types, crop state codes (`0`–`5`), action indices, and reward constants for discrete environments |
| `map_generator.py` | Procedural two-sided greenhouse grid generator (`n_beds`, `field_height`, headlands, lanes) |
| `farm_env.py` | Step 1 flat discrete POMDP environment (`FarmEnv`, `Discrete(7)` + `action_masks()`) |
| `continuous_farm_env.py` | Base 2D continuous-control environment (`ContinuousFarmEnv`, 124-dim obs, velocity actions) |
| `continuous_farm_env_curriculum.py` | Step 4 compact 28-dim continuous environment with 4-dir `nav_flags` and curriculum spawn levels |
| [`hierarchical/`](hierarchical/README.md) | Step 2 & 3 discrete hierarchical environments (`LaneExecutorEnv`, `HighLevelFarmEnv`) |
| [`hierarchical_continuous/`](hierarchical_continuous/README.md) | Prototype continuous hierarchical environments |
