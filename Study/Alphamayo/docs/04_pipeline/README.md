# 4단계: 데이터·학습·평가·시뮬레이션 파이프라인

## 학습 목표
- Alpamayo 모델이 단순히 오프라인 모방학습에 그치지 않고, **자동 라벨링 → 폐루프 시뮬레이션 RL → 자동 평가 → 런타임 안전 가드레일**로 이어지는 전체 엔지니어링 파이프라인을 이해한다.

## 세부 주제
1. **데이터 & 오토라벨링**
   - NVIDIA Physical AI Open Datasets (25개국 멀티 센서 주행 데이터)
   - [`NVlabs/alpamayo-coc-autolabeler`](https://github.com/NVlabs/alpamayo-coc-autolabeler): 원시 주행 클립에서 Chain-of-Causation 라벨과 메타 액션 생성
2. **폐루프 시뮬레이션 & 강화학습**
   - Open-loop 평가의 한계(누적 오차 미반영) vs. Closed-loop 평가
   - **AlpaSim** + **Omniverse NuRec**(실제 주행 데이터의 3D 뉴럴 재구성)
   - [`NVlabs/alpagym`](https://github.com/NVlabs/alpagym): 시뮬레이션 기반 고처리량 폐루프 RL 사후학습 프레임워크
3. **평가 & 안전 스택**
   - **AlpaJudge**: 자율주행 추론 품질 평가 모델 (Reference-based / Reference-free)
   - **NVIDIA Halos Stack**: Halos SAFE, Policy Evaluator, Safety Monitors, Halos OS on NVIDIA Hyperion

## 작성 예정 문서
- `01_coc_data_and_autolabeler.md`: 데이터 포맷 및 CoC 오토라벨링 분석
- `02_alpasim_and_alpagym.md`: 폐루프 시뮬레이션 및 RL 학습 구조
- `03_alpajudge_and_halos.md`: 추론 평가 및 안전 가드레일 아키텍처
