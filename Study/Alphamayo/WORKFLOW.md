# NVIDIA Alpamayo 지속 학습 워크플로우 (`WORKFLOW.md`)

이 문서는 새 대화를 시작하더라도 일관된 방식으로 NVIDIA Alpamayo 학습을 이어가기 위한 표준 규칙을 정의합니다.

---

## 세션 시작 방법

새 대화에서 아래와 같이 요청하면 전용 학습 코치(`alpamayo-study-coach` 스킬)가 자동으로 실행됩니다.
- `"알파마요 학습 이어서 하자"`
- `"오늘 Alpamayo 다음 진도 진행해 줘"`
- `"지난 내용 복습 퀴즈 먼저 풀고 다음 주제 가자"`

---

## 1회차 표준 학습 루틴 (20~40분 권장)

### 1. 컨텍스트 로드 & 1분 복습
- `Study/Alphamayo/PROGRESS.md`와 `Study/Alphamayo/README.md`를 읽고 현재 진도를 확인한다.
- 직전 세션의 핵심 개념을 3줄로 복습한다.

### 2. 핵심 개념 학습 (1세션 = 소주제 1개)
- 최신 공식 자료(`NVlabs/alpamayo*`, arXiv 논문, NVIDIA 기술 블로그)를 근거로 정확하게 설명한다.
- 직관적 비유 + 구조도(Mermaid 다이어그램) + 비교표를 적극 활용한다.
- 코드/아키텍처 단계에서는 실제 리포지토리 파일 구조와 핵심 텐서 흐름을 함께 짚는다.

### 3. 이해도 점검 (선택/대화형)
- 핵심 개념 확인 질문 2~3개를 통해 이해도를 점검한다.
- 사용자의 답변에 피드백을 제공하고, 추가로 궁금한 점을 해결한다.

### 4. 문서화 & 저장소 동기화
- 해당 단계 디렉터리(`docs/01_overview/`, `docs/02_papers/`, `docs/03_architecture/`, `docs/04_pipeline/`, `experiments/`)에 학습 노트를 마크다운으로 저장한다.
- 새로 등장한 핵심 용어는 `resources/glossary.md`에 추가한다.
- `README.md` 체크박스와 `PROGRESS.md` 세션 기록/다음 목표를 업데이트한다.
- 변경 사항을 Git으로 커밋하고 원격 저장소(`HwanyubJoo/DevelopHouse`)에 푸시한다.

---

## 보조 에이전트 역할 분담 (필요 시 호출)
- **`alpamayo-researcher`**: NVIDIA 공식 GitHub 리포지토리, arXiv 논문, 기술 문서를 심층 조사해 정확한 출처와 함께 요약
- **`alpamayo-quizzer`**: 방금 학습한 내용에 맞춘 개념·아키텍처·응용 확인 문제 출제 및 채점·피드백
