# NVIDIA Alpamayo 학습 로드맵

NVIDIA Alpamayo(추론 기반 Vision-Language-Action 모델군 및 자율주행·로보틱스 오픈 플랫폼)를 처음부터 체계적으로 학습하기 위한 공간입니다.

---

## 디렉터리 구조

```text
Study/Alphamayo/
├── README.md                 # 전체 학습 로드맵 & 진도 체크리스트
├── PROGRESS.md               # 세션별 학습 로그, 핵심 요약 & 다음 목표
├── WORKFLOW.md               # 지속 학습 표준 루틴 및 에이전트 진행 규칙
├── docs/
│   ├── 01_overview/          # 1단계: 배경 지식 & Alpamayo 생태계 개요
│   ├── 02_papers/            # 2단계: Alpamayo-R1 등 핵심 논문 리뷰
│   ├── 03_architecture/      # 3단계: 공식 코드베이스 분석 & 다이어그램
│   └── 04_pipeline/          # 4단계: CoC 데이터, AlpaSim/AlpaGym, AlpaJudge, Halos
├── experiments/              # 5단계: 궤적 시각화, 미니 구현, 추론/SFT 실습 코드
└── resources/
    ├── links.md              # 공식 GitHub, 논문, Hugging Face, 블로그 링크 모음
    └── glossary.md           # 핵심 용어집
```

---

## 5단계 학습 계획 & 진도 체크리스트

### 1단계. 배경 지식 & Alpamayo 큰 그림 잡기 ([`docs/01_overview/`](./docs/01_overview/README.md))
- [ ] 자율주행 아키텍처의 진화 정리 (모듈형 → E2E 모방학습 → 추론 기반 VLA)
- [ ] Chain-of-Causation(CoC) 추론이 필요한 이유 (Long-tail, 인과적 의사결정, 설명 가능성)
- [ ] Alpamayo 모델 라인업 비교 (Alpamayo 1 / 1.5 Nano, Alpamayo 2 Super, Alpamayo 2 Edge, Robotics)
- [ ] Alpamayo 오픈 플랫폼 & 스택 전체 지도 정리 (Datasets, CoC Auto-Labeler, AlpaSim, AlpaGym, AlpaJudge, Halos)

### 2단계. 핵심 논문 정독 & 아키텍처 이해 ([`docs/02_papers/`](./docs/02_papers/README.md))
- [ ] **Alpamayo-R1 (arXiv:2511.00088)** 논문 정독 및 핵심 요약
- [ ] 입력 표현 이해: 멀티 카메라 영상 + Ego-motion 히스토리 인코딩
- [ ] VLM 기반 CoC 추론 백본 이해 (Cosmos-Reason / Cosmos 3 / Nemotron)
- [ ] Diffusion 기반 궤적(Trajectory) 디코더 원리 이해 (예: 0.1초 간격 64개 미래 포즈)
- [ ] 추론-행동 일관성(Reasoning-Action Consistency)과 다단계 학습(SFT → RL)
- [ ] Alpamayo 1 → Alpamayo 2 세대 변화점(Adaptive Reasoning, 멀티태스크, 경량화) 정리

### 3단계. 공식 코드베이스 구조 분석 ([`docs/03_architecture/`](./docs/03_architecture/README.md))
- [ ] 공식 허브(`NVlabs/alpamayo-recipes`) 구조 파악
- [ ] `NVlabs/alpamayo2-edge` (2B) 중심의 PyTorch 추론 파이프라인 코드 리딩
- [ ] `NVlabs/alpamayo` (10B) 및 `NVlabs/alpamayo2` (34B) 구조 비교
- [ ] 전처리 → 모델 Forward → CoC 텍스트 & 궤적 출력 흐름 도식화

### 4단계. 데이터·학습·평가·시뮬레이션 파이프라인 ([`docs/04_pipeline/`](./docs/04_pipeline/README.md))
- [ ] NVIDIA Physical AI Open Datasets 구조 파악
- [ ] `NVlabs/alpamayo-coc-autolabeler` 자동 CoC 라벨링 파이프라인 이해
- [ ] Open-loop vs. Closed-loop 평가 차이 이해
- [ ] **AlpaSim**(Omniverse NuRec 기반) + **AlpaGym**(`NVlabs/alpagym`) 폐루프 RL 구조 분석
- [ ] **AlpaJudge** 추론 평가 모델 및 **NVIDIA Halos** 안전 스택(Halos SAFE, Policy Evaluator, Safety Monitors) 이해

### 5단계. 실습 & 미니 프로젝트 ([`experiments/`](./experiments/README.md))
- [ ] 궤적(64 poses @ 0.1s) 및 CoC 추론 결과 시각화 스크립트 작성
- [ ] 핵심 모듈(Diffusion Trajectory Decoder 등) 경량 PyTorch 구현 및 동작 검증
- [ ] (GPU 환경 보유 시) Alpamayo 2 Edge 추론 실행 및 SFT 레시피(`alpamayo-recipes`) 실험
- [ ] (선택) 로보틱스(`alpamayo2-edge-robotics`) 또는 Autoware 연동(`autowarefoundation/alpamayo-autoware`) 탐구

---

## 빠른 참고 자료

- [학습 진도 로그 (`PROGRESS.md`)](./PROGRESS.md)
- [지속 학습 워크플로우 (`WORKFLOW.md`)](./WORKFLOW.md)
- [공식 리소스 및 참고 링크 모음](./resources/links.md)
- [핵심 용어집 (Glossary)](./resources/glossary.md)
