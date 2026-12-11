# `tests/`

Unit tests for map generation, action masking, discrete/hierarchical environments, and curriculum callbacks.

## Running tests

```bash
pytest tests -q
```

## Files

| File | Coverage |
|---|---|
| `test_map_generator.py` | Greenhouse grid dimensions, lane placement, and crop-bed layout |
| `test_farm_env_core.py` | `FarmEnv` reset, partial observability, reward accounting, and termination |
| `test_step.py` | Step dynamics, scouting/harvesting/pest transitions, and collision handling |
| `test_action_masks.py` | Dynamic `action_masks()` validity across lanes, headlands, and crop states |
| `test_lane_executor.py` | `LaneExecutorEnv` target-lane execution and completion logic |
| `test_high_level_env.py` | `HighLevelFarmEnv` observation modes (Step 2 vs Step 3) and lane selection |
| `test_continuous_curriculum.py` | Mock-based tests for `CurriculumCallback` progression logic |
