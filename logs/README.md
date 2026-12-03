# 개발 기록

작업하면서 확인한 문제, 선택한 방법, 검증 결과와 남은 한계를 기록합니다.

## 기록 목록

최근 것이 위에 있습니다. 날짜는 해당 PR 이 병합된 날입니다.

- [2026-11-25 · 사례 목록 최근 수정순 — '수정' 의 범위를 감사 기록으로 넓히기](2026-11-25-ispot-case-list-recent-order.md)
- [2026-11-24 · 타입 검사와 빌드가 못 잡은 화면 오류 세 건](2026-11-24-ispot-screen-bugs-build-missed.md)
- [2026-11-20 · 팀원 PR 을 main 에 합치며 리뷰에서 찾은 오류 3건 고치기](2026-11-20-ispot-teammate-pr-review-fixes.md)
- [2026-11-19 · 아이 앱 질문 발송 예약 — 스케줄러 없이 읽을 때 거르기](2026-11-19-ispot-scheduled-child-questions.md)
- [2026-11-13 · 회차 삭제 권한 — 화면에서만 막던 것을 서버에서](2026-11-13-ispot-session-delete-permission.md)
- [2026-11-04 · AI 분석 결과를 두 번에 나눠 저장하기](2026-11-04-ispot-analysis-two-step-save.md)
- [2026-11-03 · 회원가입 — 이메일 인증번호 → 대기 신청 → 관리자 승인](2026-11-03-ispot-signup-approval.md)
- [2026-11-02 · 다음 상담 체크리스트에 공식 근거 붙이기 — RAG 연동](2026-11-02-ispot-followup-rag-checklist.md)
- [2026-11-02 · 아동 · 가족 실명과 생년월일을 암호화해 저장하기](2026-11-02-ispot-personal-info-encryption.md)
- [2026-10-29 · 사람이 확인하는 단계 지키기 — 승인 풀기 · 위험도 판단 · 단계 잠금](2026-10-29-ispot-review-gates.md)
- [2026-10-28 · 화면과 팀 모듈 사이의 API 네 개 — 신호 이력 · 음성 다시 듣기 · 음성 참고 표시 · 법령 질문](2026-10-28-ispot-apis-for-screens.md)
- [2026-10-23 · 시연 서버 배포 스크립트 — 저장소로 옮기기 · 스스로 다시 시작 · GPU](2026-10-23-ispot-deploy-script.md)
- [2026-10-22 · 외부 AI 로 보내기 전 이름 가리기 — 긴 글 · 화자 표식 · 대괄호 빈틈](2026-10-22-ispot-outbound-masking-gaps.md)
- [2026-10-20 · AI 분석의 시간 초과와 늦게 끝난 결과 다루기](2026-10-20-ispot-ai-timeout.md)
- [2026-10-19 · 늦게 온 응답이 다른 회차 · 다른 계정의 화면을 덮는 문제](2026-10-19-ispot-stale-responses.md)
- [2026-10-13 · 화면이 통째로 바뀌어도 남는 서버 연결 — 연결 계층과 데이터 훅](2026-10-13-ispot-counselor-web-data-hooks.md)
- [2026-10-06 · 테스트를 PostgreSQL 에서도 돌리기](2026-10-06-ispot-postgres-tests.md)
- [2026-10-01 · 계정 상태 관리 — 실패 잠금 · 휴면 · 임시 비밀번호 · 강제 로그아웃](2026-10-01-ispot-account-state.md)
- [2026-09-29 · LangGraph Agent 골격을 어댑터 안에 두기](2026-09-29-ispot-langgraph-agent.md)
- [2026-09-14 · 코드 리뷰에서 찾은 오류 4건을 재현 테스트부터 고치기](2026-09-14-ispot-review-fixes.md)
- [2026-09-11 · 공통 조상이 없는 브랜치들을 한 트리로 — 통합 PR 과 그 뒤](2026-09-11-ispot-team-branch-integration.md)
- [2026-09-04 · I-SPOT 산출물 점검과 통합 후속 작업](2026-09-04-ispot-integration-review.md)

2026-09-14 부터의 기록은 2026-12-03 에 각 PR 의 설명(문제 · 재현 · 검증 · 보지 않은 것)을 바탕으로 정리했습니다. 수치는 그 PR 을 올릴 때의 값입니다.

## 작성 방법

새 기록은 [_template.md](_template.md)를 복사해 `YYYY-MM-DD-topic.md`로 저장합니다. 완료 후 이 목록에 링크를 추가합니다.

문제 발견·수정 중·검증 완료 상태를 구분하고, 작업에 참여한 사람과 사용한 AI 도구, 실제 측정 범위를 함께 적습니다.

[포트폴리오 홈으로](../README.md)
