# 1단계: 배경 지식 & Alpamayo 생태계 개요

## 학습 목표
- 기존 자율주행 파이프라인의 한계와 추론 기반 VLA(Vision-Language-Action) 모델의 등장 배경을 이해한다.
- NVIDIA Alpamayo 모델군(1 / 1.5 / 2 Super / 2 Edge / Robotics)과 주변 플랫폼 구성요소의 역할을 구분할 수 있다.

## 세부 주제
1. **자율주행 패러다임 변화**
   - 모듈형 파이프라인(Perception → Prediction → Planning → Control)
   - End-to-End 모방학습(Imitation Learning)의 장점과 Long-tail 취약성
   - Reasoning VLA + Chain-of-Causation(CoC)의 도입 의의
2. **NVIDIA Alpamayo 모델 패밀리**
   - `Alpamayo 1 / 1.5 Nano` (10B): 연구·개발용 오픈 추론 VLA
   - `Alpamayo 2 Super` (34B): Cosmos 3 기반 멀티태스크 파운데이션 모델 (계획, 오토라벨링, 평가)
   - `Alpamayo 2 Edge` (2B): Cosmos 3 Edge(Nemotron 기반), Adaptive Reasoning 적용 차량용 실시간 모델 (DRIVE AGX Thor 타깃)
   - `Alpamayo 2 Edge for Robotics` (2B/2.6B): 실내외 이동 로봇/휴머노이드/AMR용 공간 추론 내비게이션 모델
3. **Alpamayo 생태계 전체 구성**
   - Open Models / Open Datasets / Simulation & RL (`AlpaSim`, `AlpaGym`) / Evaluation (`AlpaJudge`) / Safety Stack (`NVIDIA Halos`)

## 작성 예정 문서
- `01_paradigm_shift.md`: 모듈형 vs E2E vs Reasoning VLA 비교
- `02_alpamayo_ecosystem.md`: Alpamayo 모델군 및 플랫폼 구성도
