# 최민규 | Mingyu Choe

Python · FastAPI 기반 백엔드를 개발합니다. API 를 만드는 데서 끝내지 않고, 데이터가 바뀌는 흐름과 외부 서비스 연동, 실패했을 때의 동작을 테스트로 확인하고 기록합니다.

[GitHub · nocap11](https://github.com/nocap11)

## 기술

- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy 2.x, Alembic
- **Database:** PostgreSQL
- **AI 연동:** LangGraph, 외부 STT · LLM 어댑터
- **Frontend:** React, TypeScript, Vite (서버 연결 계층)
- **Test · 운영:** pytest, GitHub Actions, Docker, AWS

## 프로젝트

### I-SPOT — 아동 상담 기록 · 분석 보조 서비스

2026-09 ~ 2026-11 · 5명 팀 프로젝트 · Backend 담당

상담 음성을 글로 옮기고 AI 가 낸 참고 정보와 기록 초안을 상담사가 검수 · 수정 · 승인하도록 돕는 서비스입니다. AI 는 참고 정보만 내고 최종 판단은 상담사가 합니다.

| 항목 | 값 |
| --- | --- |
| 병합된 PR | 118개 (팀 전체 202개 중) |
| Backend 테스트 | 2,285개, SQLite 와 PostgreSQL 두 DB 에서 CI 실행 (팀 전체) |
| 맡은 일 | Backend, 팀 산출물 통합, 상담사 웹 서버 연결, CI, 시연 서버 배포 |

다룬 문제:

- **사람이 확인하는 단계를 서버가 강제** — 회차 상태 전이, 원문 버전 추적, 승인 뒤 수정은 '승인 풀기' 를 거치게
- **팀원의 AI 모듈을 같은 계약 뒤에 연결** — 설정 값으로 바꾸는 어댑터, LangGraph Agent 골격, 시간 초과와 늦은 결과 처리
- **코드 리뷰에서 찾은 오류를 재현 테스트부터** — 동시 요청, 동시 수정, 재시작 뒤 멈춘 처리, 운영 키 검사
- **개인 식별 정보 보호** — 실명 암호화 저장(AES-256-GCM), 열람 기록, 외부 AI 로 보내기 전 가리기
- **계정 보안** — 실패 잠금 · 휴면 · 임시 비밀번호 · 강제 로그아웃, 관리자 승인 회원가입
- **테스트와 배포** — PostgreSQL 에서도 도는 CI, AWS 배포 스크립트
- **팀 산출물 통합과 상담사 웹 연결** — 공통 조상이 없는 브랜치 통합, 화면과 분리한 서버 연결 계층, 늦게 온 응답 처리

[프로젝트 상세와 구현 근거](projects/I-SPOT.md) · [팀 저장소](https://github.com/jeongin721/I-SPOT) · [병합된 PR 목록](https://github.com/jeongin721/I-SPOT/pulls?q=is%3Apr+author%3Anocap11+is%3Amerged)

## 개발 기록

문제의 재현, 선택한 방법, 검증 결과와 남은 한계를 작업 단위로 정리합니다.

- [개발 기록 목록 (22건)](logs/README.md)
- [2026-11-25 · 사례 목록 최근 수정순 — '수정' 의 범위를 감사 기록으로 넓히기](logs/2026-11-25-ispot-case-list-recent-order.md)
- [2026-11-04 · AI 분석 결과를 두 번에 나눠 저장하기](logs/2026-11-04-ispot-analysis-two-step-save.md)
- [2026-11-02 · 아동 · 가족 실명과 생년월일을 암호화해 저장하기](logs/2026-11-02-ispot-personal-info-encryption.md)
- [2026-10-28 · 화면과 팀 모듈 사이의 API 네 개 — 신호 이력 · 음성 다시 듣기 · 음성 참고 표시 · 법령 질문](logs/2026-10-28-ispot-apis-for-screens.md)
- [2026-10-22 · 외부 AI 로 보내기 전 이름 가리기 — 긴 글 · 화자 표식 · 대괄호 빈틈](logs/2026-10-22-ispot-outbound-masking-gaps.md)
- [2026-10-20 · AI 분석의 시간 초과와 늦게 끝난 결과 다루기](logs/2026-10-20-ispot-ai-timeout.md)
- [2026-10-13 · 화면이 통째로 바뀌어도 남는 서버 연결 — 연결 계층과 데이터 훅](logs/2026-10-13-ispot-counselor-web-data-hooks.md)
- [2026-09-14 · 코드 리뷰에서 찾은 오류 4건을 재현 테스트부터 고치기](logs/2026-09-14-ispot-review-fixes.md)
- [2026-09-11 · 공통 조상이 없는 브랜치들을 한 트리로 — 통합 PR 과 그 뒤](logs/2026-09-11-ispot-team-branch-integration.md)

이 저장소는 개인 포트폴리오와 개발 기록을 관리합니다. 팀 전체 산출물과 개인 담당 범위를 구분해 적고, 개발에 AI 코딩 도구를 쓴 사실과 범위는 프로젝트 문서에 밝혔습니다.
