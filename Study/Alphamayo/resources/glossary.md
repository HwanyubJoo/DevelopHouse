# NVIDIA Alpamayo 핵심 용어집 (Glossary)

학습을 진행하면서 자주 등장하는 핵심 용어를 정리하고 계속 업데이트합니다.

| 용어 | 설명 |
|---|---|
| **VLA (Vision-Language-Action)** | 시각(카메라 영상)과 언어(추론/지시)를 함께 이해해 실제 행동(차량 궤적, 로봇 이동 경로 등)을 직접 출력하는 멀티모달 모델 |
| **Chain-of-Causation (CoC)** | 단순한 생각의 사슬(CoT)을 넘어, 주행 상황의 **인과관계**(원인 이벤트 → 주행 결정 → 궤적)에 기반해 구조화된 추론을 생성하는 방식 |
| **Long-tail 시나리오** | 일상 주행에서는 드물지만 사고 위험이 큰 예외적·복합적 주행 상황 (공사 구간, 비정상 보행자, 긴급 차량 등) |
| **Ego-motion History** | 자차(Ego vehicle)의 과거 위치·속도·자세(pose) 변화 이력 |
| **Diffusion Trajectory Decoder** | 디퓨전(확산) 생성 원리를 이용해 다봉성(multi-modal)과 물리적 타당성을 갖춘 미래 주행 궤적을 생성하는 액션 디코더 |
| **Adaptive Reasoning** | 상황의 난이도에 따라 추론 연산량을 동적으로 조절해 차량 내 실시간성(latency)과 안전성을 균형 있게 유지하는 기법 (Alpamayo 2 Edge) |
| **Open-loop vs. Closed-loop** | Open-loop은 녹화된 데이터에서 단일 스텝 예측만 평가하는 방식, Closed-loop은 모델의 행동이 환경 상태를 바꾸고 다음 관측에 누적 반영되는 연속 시뮬레이션 방식 |
| **AlpaSim** | NVIDIA의 마이크로서비스 기반 폐루프 자율주행 시뮬레이션 플랫폼 (Omniverse NuRec 3D 뉴럴 재구성 연동) |
| **AlpaGym** | AlpaSim 위에서 E2E 자율주행 정책을 폐루프 강화학습(RL)으로 사후학습(post-training)하는 프레임워크 |
| **AlpaJudge** | 자율주행 모델의 추론(reasoning) 품질과 일관성을 평가하기 위한 평가 전용 모델 |
| **NVIDIA Halos** | Alpamayo 스택과 결합되는 자율주행 안전 시스템 (Halos SAFE, Policy Evaluator, Safety Monitors, Halos OS) |
| **DRIVE AGX Thor / Hyperion** | NVIDIA의 차세대 차량용 AI 컴퓨팅 하드웨어(Thor) 및 풀스택 자율주행 레퍼런스 플랫폼(Hyperion) |
