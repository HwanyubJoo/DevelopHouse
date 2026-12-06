# 2단계: 핵심 논문 정독 & 아키텍처 이해

## 학습 목표
- Alpamayo의 기술적 토대가 되는 **Alpamayo-R1 (arXiv:2511.00088)**의 문제 정의, 모델 아키텍처, 데이터 구축, 학습 파이프라인을 깊이 있게 이해한다.
- Alpamayo 2 세대에서 도입된 핵심 개선점을 비교·정리한다.

## 핵심 읽을거리
1. **Alpamayo-R1: Bridging Reasoning and Action Prediction for Generalizable Autonomous Driving** (`arXiv:2511.00088`)
   - 멀티 카메라 영상 및 Ego-motion 히스토리 입력 처리
   - VLM 기반 Chain-of-Causation(CoC) 추론 생성
   - Diffusion 기반 Trajectory Decoder (물리적으로 타당한 궤적 예측)
   - 700K 규모 CoC 데이터셋 구축 방식
   - Multi-stage 학습 (SFT → RL) 및 Reasoning-Action 일관성
2. **Alpamayo 2 기술 블로그 / 테크니컬 리포트**
   - Alpamayo 2 Super (34B) 멀티태스크 확장
   - Alpamayo 2 Edge (2B) Adaptive Reasoning(상황 복잡도에 따른 추론 연산 조절) 및 엣지 최적화

## 작성 예정 문서
- `01_alpamayo_r1_review.md`: Alpamayo-R1 논문 상세 리뷰
- `02_v1_vs_v2_comparison.md`: Alpamayo 1 → Alpamayo 2 아키텍처 및 기능 비교
