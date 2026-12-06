# 5단계: 실습 & 미니 프로젝트

## 목표
이론과 코드 분석에서 배운 내용을 직접 실행 가능한 스크립트와 소규모 실험으로 검증합니다.

## 환경별 실습 아이디어

### 1. 경량/CPU 환경에서도 가능한 실습
- **궤적(Trajectory) 시각화 도구**: 0.1초 간격 64개 미래 포즈(6.4초 예측)와 CoC 추론 텍스트를 2D/BEV 플롯으로 시각화
- **Diffusion Trajectory Decoder 미니 구현**: PyTorch로 간단한 조건부 궤적 디퓨전(Flow Matching / DDPM) 토이 모델 구현 및 샘플링 시각화
- **CoC 데이터 포맷 파서**: 입력 시나리오(멀티뷰 메타데이터, ego history, 내비게이션 지시) → 프롬프트/출력 JSON 파싱 실습

### 2. GPU 환경(24GB+ VRAM 등) 확보 시 실습
- `NVlabs/alpamayo2-edge` (2B) 또는 `NVlabs/alpamayo` (10B) 체크포인트 추론 실행
- `NVlabs/alpamayo-recipes`의 SFT 레시피 분석 및 소규모 커스텀 데이터 파인튜닝 실험
- (선택) `NVlabs/alpamayo2-edge-robotics` 또는 `autowarefoundation/alpamayo-autoware` 연동 테스트
