# greenhouse-rl-nav

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB)](https://www.python.org/)
[![Gymnasium](https://img.shields.io/badge/Gymnasium-0.29+-008080)](https://gymnasium.farama.org/)
[![Stable-Baselines3](https://img.shields.io/badge/SB3-2.3+-orange)](https://stable-baselines3.readthedocs.io/)

[English](README.md) | **한국어**

부분 관측(POMDP) 온실 환경에서 자율 로봇이 작물 상태를 예찰하고 수확·방제 작업을 수행하도록 학습하는 커스텀 **Gymnasium** 강화학습 프로젝트입니다.

단일 이산 정책(`MaskablePPO`)에서 출발해 **계층형 강화학습**(`PPO`/`DQN` 상위 레인 선택 + 마스킹 하위 주행)과 **연속 속도 제어**(`SAC` + 28차원 압축 관측 + `nav_flags`)까지 4단계로 확장하며 환경·관측·알고리즘 설계의 영향을 분석합니다.

## 정책 아키텍처 및 단계별 확장

```mermaid
flowchart LR
    S1["Step 1: Flat RL<br/>MaskablePPO (720차원 -> 7행동)"] --> S2["Step 2: 계층형 PPO<br/>상위: 레인 완료율 (5차원)"]
    S2 --> S3["Step 3: 계층형 DQN<br/>상위: 완료율 + 거리 (10차원)"]
    S3 --> LL["하위 레인 실행기<br/>마스킹 PPO (900차원 -> 7행동)"]
    S3 --> S4["Step 4: 연속 2D 제어<br/>SAC + VecNormalize (28차원 -> vx, vy)"]
```

---

## 단계별 데모

| Step 1: Flat RL (`MaskablePPO`) | Step 2: Hierarchical `PPO` |
|---|---|
| ![Step 1 demo](assets/demos/step1.gif) | ![Step 2 demo](assets/demos/step2.gif) |

| Step 3: 거리 관측 + Hierarchical `DQN` | Step 4: 연속 제어 (`SAC`) |
|---|---|
| ![Step 3 demo](assets/demos/step3.gif) | ![Step 4 demo](assets/demos/step4.gif) |

---

## 핵심 결과

### 단계별 성능 비교 (Step 1–4)

| 단계 | 환경 및 맵 크기 | 정책 | 성공률 | 커버리지 | 평균 스텝 (Mean ± SD) | 평가 에피소드 |
|---|---|---|---:|---:|---:|---:|
| **Step 1** | 이산 Flat (`12 × 15`, 64작물, 5레인) | `MaskablePPO` | 96.0% | 99.8% | 147 ± 80 | 50 |
| **Step 2** | 이산 계층형 (`12 × 15`, 64작물) | `PPO` HL + 마스킹 LL | 98.0% | 99.8% | 198 ± 349 | 50 |
| **Step 3** | 이산 계층형 + 레인 거리 관측 (`12 × 15`) | `DQN` HL + 마스킹 LL | **100.0%** | **100.0%** | **141 ± 3** | 50 |
| **Step 4** | 연속 2D (`9 × 12`, 30작물, 4레인)* | `SAC` (28차원 + `VecNormalize`) | 96.7% | 99.9% | 157 ± 194 | 30 |

*\*참고: Step 4는 Step 1–3(`12 × 15`, 64작물)보다 축소된 `9 × 12` 연속 온실 맵(`n_beds=3, field_height=5`, 30작물)에서 평가되었습니다. Step 3의 `DQN` 상위 정책은 가장 가까운 미완료 레인을 고르는 Greedy 휴리스틱과 동일한 집계 성능(성공률 `100%`, 평균 `141.4`스텝, `n=30`)을 기록했습니다.*

### 주요 비교 실험 및 설계 인사이트

| 실험 | 비교 대상 | 핵심 결과 |
|---|---|---|
| **이산 행동 마스킹** (`500k` steps) | `MaskablePPO` (**96%**) vs `RecurrentPPO` (`0%`) | 좁은 통로 제약 환경에서 유효 행동 마스킹이 결정적 |
| **연속 알고리즘 비교** (`9 × 12`, `level=2`) | `SAC` (**96.7%**, 2.0M) vs `TQC` (`3.3%`, 1.5M) vs `TD3` (`0%`, 1.5M) | 현재 설정에서 최대 엔트로피 탐색 기반 `SAC`가 가장 안정적 |
| **연속 관측·보상 개선** | 124차원 기본(`0%`) → potential shaping(`6%`) → `+ nav_flags`(`56%`) → 28차원 압축(`96.7%`) | 최근접 미처리 작물 상대좌표 + 4방향 이동 가능 플래그가 핵심 |

<p align="center">
  <img src="assets/figures/map_structure.png" width="46%" alt="온실 격자 맵 구조"/>
  <img src="assets/figures/results_algo_comparison.png" width="51%" alt="알고리즘 비교 결과"/>
  <br/>
  <em>좌: 양면 접근 재배단 온실 구조 (12 × 15, 64작물, 5레인). 우: 이산(RecurrentPPO) 및 연속(TD3, TQC, SAC) 알고리즘 성능 비교.</em>
</p>

<p align="center">
  <img src="assets/figures/results_greedy_vs_rl.png" width="75%" alt="Greedy vs RL DQN 비교"/>
  <br/>
  <em>Step 3 검증: DQN 상위 정책과 최근접 Greedy 휴리스틱 비교 (n = 30 시드, 두 방법 모두 성공률 100%, 평균 141.4스텝).</em>
</p>

자세한 환경 설계, 보상 구조, 연속 계층형 RL 실패 분석은 [상세 기술 보고서](docs/report.md)에서 확인할 수 있습니다.

---

## 설치 및 실행

Python 3.10 이상을 권장합니다. 모든 명령은 저장소 루트에서 실행합니다.

```bash
pip install -r requirements.txt
pytest tests -q
```

학습된 체크포인트는 `models/`에 저장되며 Git에는 포함되지 않습니다(평가·GIF 생성 전 해당 학습 스크립트를 먼저 실행해야 합니다):

```bash
# Step 1–4 학습
python -m scripts.train.step1
python -m scripts.train.step2
python -m scripts.train.step3
python -m scripts.train.step4

# 평가 (models/에 학습된 체크포인트 필요)
python -m scripts.evaluate.compare_steps
python -m scripts.evaluate.compare_greedy

# Step 3 & Step 4 GIF 데모 생성 (models/에 학습된 체크포인트 필요)
python -m scripts.record.step3
python -m scripts.record.step4
```

각 하위 폴더에도 역할과 파일 구성을 정리한 `README.md`가 포함되어 있습니다.
