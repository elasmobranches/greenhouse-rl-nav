# `scripts/experiments/`

Comparative algorithm benchmarks and exploratory / negative-result experiments documented in [`docs/report.md`](../../docs/report.md).

| Script | Experiment |
|---|---|
| `recurrent_ppo.py` | Discrete `RecurrentPPO` (`MlpLstmPolicy`, no action masking) on `FarmEnv` |
| `sac_baseline.py` | Initial 124-dim continuous `SAC` baseline (`ContinuousFarmEnv`) |
| `td3.py` | Continuous `TD3` comparison on `ContinuousFarmEnvCurriculum` (`level=2`) |
| `tqc.py` | Continuous `TQC` comparison on `ContinuousFarmEnvCurriculum` (`level=2`) |
| `sac_large.py` | Continuous `SAC` scaling attempt on the larger `12 × 15` (`n_beds=4, field_height=8`) map |
| `hierarchical_sac.py` | Continuous hierarchical prototype (`SAC` LL + `DQN` HL) |
| `hierarchical_ppo_continuous.py` | Continuous hierarchical prototype (`PPO` LL + Greedy HL) |
| `hierarchical_a2c_continuous.py` | Continuous hierarchical prototype (`A2C` LL + Greedy HL) |
