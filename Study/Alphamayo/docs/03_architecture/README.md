# 3단계: 공식 코드베이스 구조 분석

## 학습 목표
- NVIDIA 공식 리포지토리의 코드 구조를 파악하고, 입력 데이터가 모델 내부를 거쳐 **추론 텍스트 + 미래 궤적**으로 출력되는 전체 흐름을 추적할 수 있다.

## 분석 대상 리포지토리
1. [`NVlabs/alpamayo-recipes`](https://github.com/NVlabs/alpamayo-recipes): 공식 개발자 허브 및 SFT/학습 레시피
2. [`NVlabs/alpamayo2-edge`](https://github.com/NVlabs/alpamayo2-edge): 2B 모델 독립 PyTorch 추론 코드 (6개 카메라 + ego history + 내비게이션 지시 → 추론 + 0.1초 간격 64 포즈)
3. [`NVlabs/alpamayo`](https://github.com/NVlabs/alpamayo): Alpamayo 1 Nano (10B) 추론 코드
4. [`NVlabs/alpamayo2`](https://github.com/NVlabs/alpamayo2): Alpamayo 2 Super (34B) 파운데이션 모델 코드

## 코드 리딩 체크포인트
- [ ] 입력 텐서 형상(shape) 및 좌표계(Ego frame) 정의 확인
- [ ] 비전 인코더 & 멀티 카메라 토큰화 방식 확인
- [ ] VLM 추론 토큰 생성과 Action/Diffusion 헤드 연결 방식 확인
- [ ] 출력 궤적 후처리 및 물리적 제약/변환 확인

## 작성 예정 문서
- `01_codebase_map.md`: 공식 리포지토리 구조 및 역할 매핑
- `02_inference_flow.md`: `alpamayo2-edge` / `alpamayo` Forward 패스 상세 분석
