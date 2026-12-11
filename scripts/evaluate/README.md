# `scripts/evaluate/`

Evaluation scripts comparing trained checkpoints stored in `models/`. Run the corresponding `scripts/train/` scripts first to generate checkpoints.

| Script | Description | Command |
|---|---|---|
| `compare_steps.py` | Evaluates Step 1, Step 2, and Step 3 checkpoints over 50 episodes | `python -m scripts.evaluate.compare_steps` |
| `compare_greedy.py` | Compares the Step 3 `DQN` high-level policy against a deterministic nearest-lane Greedy heuristic over 30 seeds (`assets/figures/results_greedy_vs_rl.png`) | `python -m scripts.evaluate.compare_greedy` |
