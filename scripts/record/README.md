# `scripts/record/`

Scripts for rendering trained policies into animated GIFs under `assets/demos/`. Requires trained checkpoints in `models/`.

| Script | Output | Command |
|---|---|---|
| `step3.py` | `assets/demos/step3.gif` (discrete hierarchical `DQN` rollout) | `python -m scripts.record.step3` |
| `step4.py` | `assets/demos/step4.gif` (continuous 2D `SAC` trajectory rollout) | `python -m scripts.record.step4` |
