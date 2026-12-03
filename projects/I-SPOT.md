# I-SPOT — 아동 상담 기록 · 분석 보조 서비스

**기간:** 2026-09-01 ~ 2026-11-30 · **팀:** 5명 · **역할:** Backend 담당, 팀 산출물 통합, 상담사 웹 서버 연결, 시연 서버 배포

**기록 기준:** 2026-12-03, 팀 저장소 `main` [`d3410bb1`][commit]

[팀 저장소][repo] · [Backend 코드][backend] · [API 계약서][contract] · [내가 올려 병합된 PR 목록][my-prs]

## 한눈에 보기

| 항목 | 값 | 비고 |
| --- | --- | --- |
| 병합된 PR | 118개 | 팀 전체 병합 202개 중 내가 올린 것 |
| Backend 커밋 | 322개 | `backend/` 를 바꾼 커밋 520개 중 내 것(머지 커밋 제외) |
| 테스트 | 2,285개 | Backend pytest, 팀 전체. CI 가 SQLite 와 PostgreSQL 두 DB 에서 실행 |
| API | 100개 | Backend 엔드포인트, 팀 전체 |
| DB 마이그레이션 | 39개 | Alembic, 팀 전체 |

숫자는 2026-12-03 에 저장소와 CI 기록에서 직접 센 값입니다. '팀 전체' 라고 적은 것은 혼자 만든 수가 아닙니다.

## 어떤 서비스인가

아동 상담 음성을 글로 옮기고, 위험과 관련된 발화와 학대 유형별 참고 신호를 근거 발화와 함께 보여 주며, 상담 기록 초안을 만들어 상담사의 검수를 돕는 서비스입니다.

AI 는 참고 정보만 냅니다. 학대 여부 같은 최종 판단은 상담사가 하고, 모든 AI 결과는 아래 순서를 거칩니다.

> AI 생성 → 상담사 확인 → 수정 · 제외 → 승인 → 저장

이 원칙이 그대로 Backend 의 제약이 됐습니다. 사람이 확인하는 단계를 건너뛸 수 없어야 하고, 근거 발화가 없는 위험 신호는 저장하지 않으며, 개발과 시연에는 가상 사례만 씁니다.

## 담당 범위

| 영역 | 내가 한 일 | 팀원의 산출물 |
| --- | --- | --- |
| Backend | 사례 · 회차 · 음성 · 원문 · 분석 · 요약 · 문서 API, 권한, 회차 상태 전이, 계정 보안, 감사 로그, 실명 암호화, 처리 대기 업무 · 위험도 판단 · 신호 이력 · 음성 다시 듣기 · 법령 질문 API, 아이 앱 질문 발송 예약 | 아이 앱 · 알림 · 일정 · 문서함 API, 상담 본문 암호화 |
| AI 연결 | STT · AI 어댑터, LangGraph Agent 골격, 결과 계약 검증, 시간 초과 · 실패 처리, 검색 근거(RAG)를 다음 상담 체크리스트에 연결, 외부 전송 전 가리기의 회귀 시험과 실제 모델 확인, 음성 참고 표시 · 법령 질문 모듈을 API 로 연결 | STT 엔진 · 화자 분리, 학대 분류 모델 · LLM 분석 파이프라인, 외부 전송 전 가리기 모듈, RAG 색인 · 검색, 음성 참고 표시 모듈, 법령 질문 응답 모듈 |
| 상담사 웹 | 서버 연결 계층(요청 · 타입 · 데이터 훅), 로그인부터 일지 승인까지 화면 연결, 바뀐 디자인 반영, STT 검수 화면의 다시 듣기 · 문단 보기 | 화면 디자인, 원본 화면 코드, 그 밖의 화면 구현 |
| 통합 · 운영 | 팀 브랜치 통합, GitHub Actions CI, 팀 모듈을 담는 서버 이미지, AWS 시연 서버 배포 스크립트 | |

## 구조

```mermaid
flowchart LR
    Web[상담사 웹 · React] --> API[FastAPI]
    API --> Service[서비스 계층 · 권한 · 상태 전이 · 감사 로그]
    Service --> DB[(PostgreSQL)]
    Service --> Storage[음성 저장소]
    Service --> STT[STT 어댑터]
    Service --> AI[AI 어댑터]
    STT --> STTModule[팀 STT 모듈]
    AI --> Mock[mock]
    AI --> Pipeline[팀 LLM 파이프라인]
    AI --> Agent[LangGraph Agent]
    AI --> Modeling[팀 모델링 파이프라인]
```

회차(상담 한 번)는 아래 상태를 차례로 지납니다. `검수 필요` 두 곳은 상담사가 직접 넘겨야 합니다.

> 음성 업로드 대기 → 원문 변환 대기 → 원문 변환 중 → **원문 검수 필요** → AI 분석 대기 → AI 분석 중 → **AI 결과 검수 필요** → 승인 완료

실패하면 `원문 변환 실패` · `AI 분석 실패` 로 가고, 다시 시도할 수 있습니다.

기술: Python, FastAPI, Pydantic, SQLAlchemy 2.x, Alembic, PostgreSQL, LangGraph, pytest, React, TypeScript, Vite, Docker, GitHub Actions, AWS.

## 사례 1. 사람이 확인하는 단계를 서버가 강제하기

### 문제

한 회차 안에 AI 가 만든 값, 상담사가 고친 값, 승인된 기록이 함께 있습니다. 원문을 확정하기 전에 분석을 요청하거나, 재분석이 상담사의 수정을 덮어쓰거나, 승인한 기록이 조용히 바뀌면 '사람이 확인했다' 는 말이 의미를 잃습니다.

### 구현

- 회차 상태 8단계와 실패 2종 사이에 허용되는 이동을 [한 파일][state-machine]에 정의하고, 상태를 바꾸는 서비스 코드가 이 표로 검사합니다.
- 원문을 고치면 새 버전이 생기고, AI 분석은 자신이 읽은 원문 버전을 기록합니다.
- 상담사가 고친 요약은 재분석이 덮어쓰지 않습니다.
- 승인한 요약과 일지는 바로 고칠 수 없습니다. '승인 풀기' 를 거쳐 고친 뒤 다시 승인합니다([#54][pr54]).
- AI 가 낸 유형별 심각도(1 ~ 5)와 상담원의 위험도 판단(상 · 중 · 하)을 따로 저장합니다. 판단을 저장할 때 그 시점의 AI 제안 값을 같은 행에 적어 두고, 두 값을 서로 바꾸는 규칙은 두지 않았습니다([#51][pr51] · [#119][pr119]).
- 회차 삭제는 담당 상담사면 원문 확정 전 회차만, 그 뒤는 관리자만 할 수 있습니다. 화면만 관리자에게 열어 두고 서버는 상태와 상관없이 받던 것을 서버에서 막았습니다([#177][pr177]).

화면이 지키는 것도 있습니다. 단계 표시는 끝난 단계와 지금 할 단계만 누를 수 있고([#92][pr92]), 위험도 판단을 고르기 전에는 요약 · 일지 작성으로 넘어가지 않습니다([#119][pr119]). 단계 순서는 서버의 상태 전이가 함께 지키지만, '판단을 고른 뒤에만 다음 단계' 는 화면만 지킵니다. 서버는 판단 없이 요약을 승인하는 요청을 거절하지 않습니다.

### 검증

로그인부터 승인까지 한 번에 도는 [흐름 테스트][t-e2e], [요약 검수 테스트][t-summary](재분석 뒤 수정본 보존 · 승인 뒤 수정 거절 · 승인 풀기 뒤 다시 승인), [분석 테스트][t-analysis], [위험도 판단][t-risk] · [회차 전체 판단][t-overall-risk], [회차 삭제 권한][t-sessions].

경과: [검수 단계 지키기](../logs/2026-10-29-ispot-review-gates.md) · [회차 삭제 권한](../logs/2026-11-13-ispot-session-delete-permission.md)

## 사례 2. 팀원이 만든 AI 모듈을 같은 계약 뒤에 연결하기

### 문제

STT 와 AI 분석은 다른 팀원이 만들었고, 석 달 동안 구현이 여러 번 바뀌었습니다. 외부 API 는 느리고, 실패하고, 비용이 듭니다. 그래도 Backend 는 따로 개발하고 검증할 수 있어야 했고, 모듈이 바뀌어도 화면이 받는 응답은 같아야 했습니다.

### 구현

- **설정 값 하나로 구현을 고르는 [어댑터][ai-adapter].** `AI_PROVIDER=mock | pipeline | langgraph | modeling`. 결과는 같은 Pydantic 계약으로 검증한 뒤 저장하고, 실제 모델 결과에서 근거 발화(`segment_id`)를 댈 수 없는 위험 항목은 저장 전에 뺍니다.
- **LangGraph Agent 를 흐름의 맨 위가 아니라 어댑터 안에 뒀습니다([#10][pr10]).** 회차가 어느 단계인지는 DB 의 상태 하나만 정답이어야 하기 때문입니다. STT 는 분 단위로 걸리고 중간에 상담사 검수가 있어 그래프에 넣지 않았습니다. 그래프는 `가리기 → 분석 → 위험 추출 → (근거가 부족하면 검색 → 재분석) → 보고` 이고, 근거 판정은 조건부 엣지로, 재분석은 횟수 상한으로 묶었습니다. ([그래프][agent-graph] · [설계 문서][plan-agent])
- **운영 잠금.** 상담 원문이 가려지지 않은 채 외부로 나갈 수 있는 경로는 운영 설정에서 서버가 시작을 거부합니다. 켜려면 허용 설정을 따로 적어야 합니다([#43][pr43] · [#50][pr50]).
- **시간 초과와 늦은 결과.** 분석 요청은 `202` 로 받고 화면이 상태를 조회합니다. 제한 시간을 넘기면 `AI_TIMEOUT` 으로 마감하고, 이미 실패로 마감한 회차를 늦게 끝난 분석이 덮어쓰지 않도록 '아직 그 작업을 기다리는 회차일 때만' 저장합니다([#62][pr62] · [#68][pr68]).
- **먼저 필요한 값부터 저장.** 5분 녹음의 분석에 56 ~ 79초가 걸려 다음 화면이 늦게 떴습니다. 설계 제안서([#152][pr152])를 올려 팀이 확인하게 하고, 위험 신호 확인에 필요한 값을 먼저 저장해 회차를 넘기고 문서 초안은 뒤에 채우도록 바꿨습니다. 초안만 실패한 경우의 상태도 따로 뒀습니다([#154][pr154]).
- **검색 근거(RAG)를 다음 상담 체크리스트에 연결([#125][pr125]).** 팀원이 만든 공식 근거 검색 패키지를 Backend 와 화면에 이었습니다. 질문은 한 곳에서만 만들고, 검색 결과는 검토를 통과한 것만 근거로 붙입니다. 재분석과 겹치면 예전 분석의 결과가 새 결과를 덮는 경합이 교차검증에서 나와, 작업을 차지하는 UPDATE 에 '더 새 분석이 없음' 조건을 함께 넣어 막았습니다. 기본은 꺼져 있습니다.

### 검증

외부 API 없이 가짜 모듈로 확인합니다. [LangGraph 어댑터][t-lg] · [그래프][t-graph] · [modeling 어댑터][t-modeling] · [늦은 결과 버리기][t-late] · [먼저 저장][t-signals] · [체크리스트][t-followup].

경과: [LangGraph Agent 골격](../logs/2026-09-29-ispot-langgraph-agent.md) · [시간 초과와 늦은 결과](../logs/2026-10-20-ispot-ai-timeout.md) · [두 번에 나눠 저장](../logs/2026-11-04-ispot-analysis-two-step-save.md) · [RAG 연동](../logs/2026-11-02-ispot-followup-rag-checklist.md)

### 지금 상태

LangGraph 는 구조 · 분기 · 재시도 상한 · '가리기 전에는 외부 호출 금지' 검사까지 만들었고 노드 본문은 비어 있습니다. 실제 분석 경로는 팀원의 modeling 파이프라인을 어댑터로 연결한 것입니다. RAG 체크리스트는 가짜 LLM 으로만 시험했고 서버 기본값은 꺼짐입니다.

## 사례 3. 코드 리뷰에서 찾은 오류를 재현 테스트부터 고치기

테스트 커버리지를 재서 한 번도 실행되지 않던 코드를 찾고, 그 코드를 읽어 실제 오류 4건을 확인했습니다. 네 건 모두 실패하는 재현 테스트를 먼저 만든 뒤 고쳤습니다([#13][pr13]).

| 문제 | 고친 방법 |
| --- | --- |
| 운영에서 저장소에 공개된 기본 JWT 키로 서버가 뜸 | 운영 설정이면 공개된 값과 32자 미만 키를 거부해 시작하지 않음 |
| 분석 · STT 요청이 동시에 두 번 통과(두 번 누르기, 재시도) | `UPDATE … WHERE status = 읽은 상태` 로 먼저 온 요청만 통과시키고 나머지는 `409`. 행 잠금 대신 조건부 UPDATE 를 쓴 것은 SQLite 와 PostgreSQL 에서 똑같이 동작해 테스트로 확인할 수 있기 때문 |
| 원문을 동시에 고치면 규약 밖의 `500` | 버전 중복을 잡아 `409` 로 응답. 먼저 저장한 수정은 그대로 남음 |
| 처리 중에 서버가 재시작하면 회차가 '처리 중' 에 계속 멈춤 | 제한 시간 + 60초를 넘긴 '처리 중' 은 조회 · 재요청 때 실패로 마감해 다시 시도할 수 있게 함. 서버 시작 때 한꺼번에 정리하지 않은 것은, 여러 프로세스로 띄우면 다른 프로세스가 처리 중인 작업까지 실패로 만들기 때문 |

검증: [설정 검사][t-config] · [동시 요청][t-concurrency] · [멈춘 처리][t-stale]. 경과: [개발 기록](../logs/2026-09-14-ispot-review-fixes.md)

같은 방식으로 이어서 고친 것: 감사 로그의 접속 IP 를 요청 헤더로 속이지 못하게([#25][pr25]), NUL 글자와 깨진 유니코드 입력을 `422` 로 거절([#63][pr63]), 다시 요청한 작업을 멈춤 판정이 마감하지 않게([#68][pr68]).

팀원의 PR 을 `main` 에 합치면서 리뷰에서 찾은 오류 3건도 고쳤습니다([#192][pr192] · [기록](../logs/2026-11-20-ispot-teammate-pr-review-fixes.md)).

## 사례 4. 개인 식별 정보 보호

### 문제

아동과 가족의 실명 · 생년월일을 다뤄야 합니다. DB 가 새거나, 로그에 남거나, 외부 AI 로 넘어가는 길을 각각 막아야 했습니다.

### 구현

- **저장([#127][pr127]).** AES-256-GCM 으로 암호화합니다. 값마다 새 nonce 를 쓰고, 인증 데이터에 사례 ID 와 칸 이름을 넣어 다른 사례 · 다른 칸으로 옮겨 붙인 암호문은 풀리지 않습니다. 저장 값에 키 이름을 넣어 키를 바꿀 수 있게 했고, 다시 암호화하는 스크립트를 함께 만들었습니다. ([암호화 모듈][pii-crypto])
- **검색.** 이름으로 찾을 수 있도록 HMAC-SHA256 색인을 따로 두되, 정확히 같은 이름만 찾습니다. 색인 키가 암호화 키와 같으면 서버가 시작하지 않습니다.
- **열람.** 실명은 일반 사례 응답에 싣지 않고 전용 API 로만 주며, 부를 때마다 열람 기록을 남깁니다. 기록에는 값이 아니라 칸 이름과 사례 ID 만 적습니다.
- **외부 AI([#138][pr138]).** 상담 글을 외부 LLM 으로 보내기 전 이름을 가리는 단계에 사례의 등록 실명을 넘깁니다. 이름은 메모리에서만 풀어 씁니다.
- **가리기의 빈틈([#69][pr69] · [#71][pr71] · [#72][pr72]).** 외부로 보내기 전 가리기 모듈은 팀원의 것이고, 수정도 팀원이 했습니다. 제가 한 일은 그 수정을 `main` 에 반영하고, CI 에서 도는 회귀 시험 20건을 만들고, 판마다 실제 이름 인식 모델과 합성 글로 돌려 확인한 것입니다. 긴 글의 뒷부분이 가려지지 않던 것, 화자 표식을 이름으로 잘못 봐 분석이 막히던 것, 줄 머리 대괄호 안의 이름이 검사에서 빠지던 것을 차례로 막았습니다.
- **로그.** 서버 접속 기록에 쿼리 값을 남기지 않고([#64][pr64]), 오류 기록에서 예외 문구를 뺍니다([#68][pr68]). 상담 발화가 로그로 새지 않게 하기 위해서입니다.
- **운영.** 운영 서버는 키가 없으면 시작하지 않고, 배포 스크립트가 그 전에 멈춥니다.

### 검증

[실명 저장 · 열람][t-pii] · [외부 AI 가리기][t-known] · [긴 글 가리기][t-ner] · [남은 것 다시 가리기][t-residual] · [접속 기록][t-accesslog] · [오류 기록][t-logtext]. 상담 본문 칸의 암호화는 팀원이 이어서 구현했습니다.

경과: [실명 암호화](../logs/2026-11-02-ispot-personal-info-encryption.md) · [외부 AI 로 보내기 전 가리기](../logs/2026-10-22-ispot-outbound-masking-gaps.md)

## 사례 5. 계정 보안과 가입 승인

- **로그인 판정([#19][pr19]).** 비밀번호 5회 실패 시 잠금, 60일 미접속 시 휴면, 임시 비밀번호는 72시간, 최근 비밀번호 3개 재사용 금지. 계정 상태는 비밀번호가 맞은 뒤에만 알려 줍니다. 먼저 알려 주면 등록된 이메일인지 알아내는 단서가 되기 때문입니다. 잠긴 계정은 맞는 비밀번호에도 같은 `401` 을 받습니다.
- **토큰 무효화.** 비밀번호 변경 · 강제 로그아웃 · 역할 변경 때 토큰 버전을 올려 다른 기기의 토큰을 끊습니다.
- **마지막 관리자 보호.** 쓸 수 있는 관리자가 한 명뿐이면 그 계정의 비활성화와 역할 변경을 막습니다.
- **감사 로그.** 로그인 성공과 실패를 접속 IP 와 함께 남기고, 요청 헤더로 IP 를 속이지 못하게 했습니다([#25][pr25]).
- **회원가입([#139][pr139]).** 이메일 인증번호 → 대기 신청 → 관리자 승인 순서이고, 신청만으로는 계정이 생기지 않습니다. 인증번호는 해시로 저장하고 횟수와 시간 제한을 두며, 이미 있는 계정에도 같은 응답을 줍니다. 기본은 꺼져 있습니다.

검증: [계정 상태][t-account] · [로그인 경합][t-auth-races] · [비밀번호 규칙][t-password] · [가입][t-signup] · [가입 경합][t-signup-races].

경과: [계정 상태 관리](../logs/2026-10-01-ispot-account-state.md) · [회원가입](../logs/2026-11-03-ispot-signup-approval.md)

## 사례 6. 테스트 · CI · 배포

- **두 DB 에서 테스트([#28][pr28]).** 운영 DB 는 PostgreSQL 인데 테스트는 SQLite 로만 돌고 있었습니다. 같은 테스트를 PostgreSQL 에서도 돌리는 CI 작업을 추가했습니다. 테스트는 표를 비우므로, 주소의 DB 이름과 실제로 연결된 DB 이름(`current_database()`)이 모두 `_test` 로 끝나야 시작합니다. 접속 옵션(`?dbname=`)으로 개발 DB 에 붙는 빈틈은 리뷰에서 재현해 막았습니다. ([보호 장치][db-guard])
- **CI.** Backend 는 `pytest (SQLite)` · `pytest (PostgreSQL)` · 실행 의존성 검사 · 마이그레이션 검사 · 비밀 값 검사 다섯 작업입니다([워크플로][ci-backend]). 화면은 `tsc` 와 빌드를 검사합니다([#30][pr30]).
- **배포([#42][pr42] · [#76][pr76] · [#79][pr79]).** AWS 서버 한 대에 Docker 로 Backend 를, Caddy 로 화면과 HTTPS 를 올리는 [스크립트][deploy-script]입니다. 다섯 단계 중 하나라도 실패하면 멈추고, 받은 `main` 에서 스크립트 자신이 바뀌었으면 새 판으로 다시 시작합니다. GPU 서버에서는 모델이 GPU 를 쓰도록 빌드 옵션을 뒀습니다.

2026-11-27 `main` 의 [CI 실행 기록][ci-run]: PostgreSQL 2,284개 통과 · 1개 건너뜀, SQLite 2,281개 통과 · 4개 건너뜀.

경과: [PostgreSQL 테스트](../logs/2026-10-06-ispot-postgres-tests.md) · [배포 스크립트](../logs/2026-10-23-ispot-deploy-script.md)

## 사례 7. 새 장치를 들이지 않고 있는 구조로 풀기

11월에 들어온 요구 두 가지는, 처음 떠오른 방법보다 이미 있는 구조를 쓰는 쪽이 단순했습니다.

- **사례 목록 최근 수정순([#203][pr203] → [#205][pr205]).** 고친 사례가 목록 맨 위로 오게 하는 일입니다. 처음에는 '수정' 을 사례 정보 · 개인 식별 정보 · 기관 서식 저장으로 좁게 잡았고, 배포 뒤 요약과 문서를 고쳐도 순서가 그대로인 것을 보고 범위를 다시 잡았습니다. 저장하는 60곳에 코드를 넣는 대신, 저장할 때마다 이미 남기던 [감사 기록][audit-service]이 커밋 직전에 그 사례의 수정 시각을 올리게 했습니다. 사례 행을 마지막에 잡는 것은, 요청마다 잠그는 순서가 달라져 PostgreSQL 에서 서로 기다리는 일을 피하기 위해서입니다.
- **아이 앱 질문 발송 예약([#173][pr173]).** 스케줄러를 두지 않았습니다. 아이 앱은 홈을 열 때 질문을 받아 가므로, 질문 묶음에 '언제부터 보이는지' 를 적고 읽을 때 거르면 됩니다. 작업 큐가 없는 서버에서도 재시작에 예약이 사라지지 않습니다. 아이 앱 API 는 팀원이 만든 것이고, 그 위에 예약 · 취소를 더했습니다.

검증: [사례 목록 순서][t-case-sort] · [발송 예약][t-schedule]. 발송 예약은 서비스 코드 11곳을 하나씩 망가뜨려 시험이 모두 잡는지 확인했습니다.

경과: [사례 목록 최근 수정순](../logs/2026-11-25-ispot-case-list-recent-order.md) · [발송 예약](../logs/2026-11-19-ispot-scheduled-child-questions.md)

## 사례 8. 화면과 팀 모듈 사이에 놓은 API

10월 말에 화면과 팀원의 모듈이 Backend 에 붙을 자리 네 곳을 만들었습니다.

- **신호 이력([#99][pr99]).** 사례 화면이 회차별 추이를 그리려면 회차마다 분석과 판단을 따로 불러, 요청이 회차 수의 두 배로 나갔습니다. 사례 하나의 모든 회차를 한 번에 모아 주는 [읽기 전용 API][signal-history] 를 뒀습니다. AI 를 새로 돌리지 않고 저장된 값만 읽으며, 쿼리 수는 회차 수에 따라 늘지 않습니다.
- **음성 다시 듣기([#103][pr103]).** 토큰을 주소에 넣지 않았습니다. 접속 기록과 브라우저 기록에 남기 때문입니다. `<audio>` 태그는 요청 헤더를 붙이지 못하므로, 화면이 헤더를 붙여 파일을 받은 뒤 브라우저 안의 임시 주소로 재생합니다.
- **음성 참고 표시([#108][pr108]).** 팀원의 모듈이 아동 발화의 떨림 · 웅얼거림 · 작게 말함을 구간별로 표시합니다. 모듈이 실패하거나 이상한 값을 내도 회차의 진행은 막지 않고 '분석 불가' 로 남깁니다. 느린 옛 분석이 새 분석보다 늦게 저장되면 조회가 옛 결과로 되돌아가는 것이 교차검증에서 나와, 조회 기준을 저장 시각에서 원문 버전으로 바꿨습니다.
- **법령 질문([#109][pr109]).** 팀원의 질문 응답 모듈을 화면이 쓸 창구입니다. 질문과 답을 저장하지 않고, 감사 기록에도 질문 원문을 넣지 않습니다. 사용자별 분당 한도와 서버 전체의 동시 실행 수 제한을 뒀습니다. 제한 시간을 넘긴 작업이 뒤에서 도는데 자리를 먼저 돌려줘 실제 작업 수가 상한을 넘는 것이 교차검증에서 나와, 작업이 끝날 때 돌려주게 고쳤습니다.

검증: [신호 이력][t-signal-history] · [음성 파일][t-audio] · [음성 참고 표시][t-voice-marks] · [법령 질문][t-law-guide]. 음성 참고 표시 모듈과 법령 질문 응답 모듈은 팀원의 산출물이고, 음성 참고 표시는 서버 기본값이 꺼짐입니다.

경과: [API 네 개](../logs/2026-10-28-ispot-apis-for-screens.md)

## 팀 산출물 통합

팀원들이 각자 만든 것을 한 저장소에서 함께 돌게 하는 일을 맡았습니다. 기준은 팀원이 쓰고 있는 것은 살리고, 팀원의 코드는 위치와 연결만 맞춘다는 것이었습니다.

- **처음 통합([#6][pr6]).** 9월 초의 산출물은 브랜치마다 따로 있었고, 공통 조상이 README 커밋 하나뿐이라 코드를 한 줄도 공유하지 않았습니다. 235파일 · 커밋 58개 · 작성자 4명의 작업을 한 트리로 모았습니다. PR 이 열려 있는 동안 생긴 것까지 충돌 11건을 풀었고, 팀원 커밋의 이름이 남도록 squash 가 아닌 일반 merge 를 요청했습니다. 파일 복사로 들어와 저작자가 도구 이름으로 적혀 있던 팀원의 2,462줄은 원본 커밋을 이력에 편입해 되살렸습니다.
- **CI 복구([#21][pr21]).** 9월 22일부터 모든 브랜치의 CI 가 lint 에서 멈춰 있었고, 같은 줄 때문에 `backend/` 폴더만 떼어 놓으면 서버가 뜨지 않았습니다. 모듈을 처음 쓸 때 불러오고, 없으면 그 칸만 비우게 고쳤습니다. 팀원의 코드라 동작은 바꾸지 않았고 확인을 요청했습니다.
- **`develop` 을 `main` 으로([#26][pr26]).** PR 10개 · 커밋 135개를 합쳤습니다. 합친 결과의 트리가 CI 를 통과한 `develop` 과 같은 것을 확인하고, 팀원이 알아야 할 변경(실행 옵션, 환경 변수, 바뀐 오류 응답 13가지, 마이그레이션)을 PR 설명에 모았습니다.
- **결과 계약 맞추기([#49][pr49] · [#78][pr78]).** 팀원의 AI 가 만드는 값 가운데 계약에 없어 버려지던 4개를 선택 필드로 더했습니다. 옛 결과는 빈 배열로 읽히고, 심각도 값은 `true` 나 `"3"` 이 숫자로 조용히 바뀌어 저장되지 않게 정수만 받습니다. 문서 · 모델 · 화면에서 서로 다르던 학대 유형 표기는 팀원과 합의해 영문 값으로 정했습니다. 변환은 계약의 경계에서만 하고 팀원의 파이프라인 안은 그대로 둡니다. 경계 코드는 팀원의 폴더에 있어 리뷰를 받았습니다.
- **팀 모듈을 서버 이미지에 담기([#74][pr74] · [#77][pr77]).** 시연 서버에서 실제 모델을 켜자 첫 분석이 `No module named 'ai'` 로 막혔습니다. 이미지를 `backend/` 폴더만으로 만들고 있었기 때문입니다. 빌드 기준을 저장소 맨 위로 옮기고, [`.dockerignore`][dockerignore] 를 '전부 빼고 필요한 것만 넣는' 꼴로 둬 비밀 값 · 로컬 환경 · 모델 파일이 이미지에 들어가지 않게 했습니다. 모델과 STT 패키지는 빌드 옵션을 줄 때만 깔아, 기본 이미지는 326MB 로 거의 그대로이고 모델을 담으면 1.83GB 입니다. 배포 스크립트는 설정과 빌드 옵션이 어긋나면 멈춥니다.
- **팀원 브랜치 반영.** 웹 업로드로 저장소 맨 위에 흩어진 화면 파일 60개를 원래 구조로 옮기고([#32][pr32]), 팀원의 PR 에 `main` 을 합치며 리뷰 수정을 얹었습니다([#192][pr192]).

검증: [이미지 구성][t-image] · [선택 필드 계약][t-optional] · [modeling 어댑터][t-modeling].

경과: [통합 전 점검](../logs/2026-09-04-ispot-integration-review.md) · [통합 PR 과 그 뒤](../logs/2026-09-11-ispot-team-branch-integration.md)

## 상담사 웹 연결

Backend 만으로는 흐름이 끝까지 도는지 알 수 없어, 화면을 API 에 연결하는 일도 맡았습니다. 병합된 PR 118개 가운데 46개는 화면 쪽 폴더를 바꾸고 `backend/` 는 바꾸지 않은 것입니다. 화면 디자인은 팀원의 산출물이고, 제가 한 일은 그 화면이 실제 서버로 움직이게 하는 것입니다.

- **첫 연결([#23][pr23]).** 팀원이 만든 화면에서 목업 데이터를 부르던 자리를 API 호출로 바꿔, 로그인부터 상담일지 승인까지 실제 서버로 움직이게 했습니다. 연결하고 나서야 보인 문제도 고쳤습니다. 실패한 회차와 대기 중인 회차가 모두 '처리 중' 으로 보였고, 실패한 회차에는 다시 시도할 단추가 없었습니다.
- **화면과 분리한 연결 계층([#33][pr33] · [#35][pr35]).** 10월에 팀이 앱을 새 디자인으로 바꾸기로 해, 서버와 말하는 부분을 화면 밖으로 뺐습니다. 요청 · 오류 규약 · 토큰을 한곳에서 다루는 [client][cw-client], API 계약과 맞춘 [타입][cw-types], 화면을 옮기지 않고 상태만 돌려주는 데이터 훅(예: [원문 검수][cw-transcript])입니다. Backend 에 없는 값은 다른 값으로 대신하지 않고 `—` 로 보입니다. 나머지 화면은 [#46][pr46] 까지의 PR 로 이었습니다.
- **디자인이 다시 바뀌었을 때([#73][pr73]).** 45개 화면 가운데 서버 API 가 있는 화면을 옮기면서, 훅은 두고 디자인의 차이만 반영했습니다. 디자인이 승인 단추와 AI 표시를 없앤 곳, AI 제안을 미리 골라 둔 곳은 팀이 정하기 전이라 기존 동작을 유지하고 PR 설명에 표로 적었습니다.
- **STT 검수 화면([#110][pr110] · [#141][pr141]).** 그 발화부터 다시 듣기, 아동 발화의 음성 참고 표시, 같은 화자가 이어 말한 발화를 문단으로 묶어 보기를 넣었습니다. 문단의 화자를 바꿨다 되돌리면 이웃 발화의 화자까지 바뀌어 저장되는 것이 교차검증에서 나와, 저장된 화자도 같을 때만 한 문단으로 묶게 했습니다.
- **늦게 온 응답이 화면을 덮는 문제([#58][pr58]).** 저장 · 승인 요청을 보낸 뒤 회차나 로그인이 바뀌면, 늦게 도착한 응답이 다른 회차 · 다른 계정의 화면에 반영되거나 다음 요청으로 이어졌습니다. 요청할 때 `대상 · 세대 · 토큰` 을 묶은 표를 잡고, 응답이 왔을 때 셋이 모두 같을 때만 반영하는 [공통 장치][cw-remote]로 막았습니다.
- **타입 검사와 빌드가 못 잡은 오류([#32][pr32] · [#149][pr149] · [#199][pr199]).** 화면을 옮기면 앱 전체가 비는 것, 두 카드를 동시에 저장하면 고른 항목이 사라지는 것, 자료가 오면 화면이 하얗게 되는 것을 재현해 고쳤습니다. 셋 다 빌드는 통과하는 코드였고, 뒤의 둘은 CI 를 통과해 `main` 에 들어가 있었습니다.

화면에는 자동 시험이 없습니다. 타입 검사와 빌드에 더해, 실제 Backend 를 띄우고 응답을 늦추거나 실패시켜 재현하는 방식으로 확인했습니다.

경과: [연결 계층과 데이터 훅](../logs/2026-10-13-ispot-counselor-web-data-hooks.md) · [늦은 응답](../logs/2026-10-19-ispot-stale-responses.md) · [화면 오류 세 건](../logs/2026-11-24-ispot-screen-bugs-build-missed.md)

## 일하는 방식

- **계약이 바뀌는 일은 제안서 먼저.** 변경 이유 · 영향 · 권장안을 문서로 올려 다른 담당자가 확인할 수 있게 했습니다(예: [위험 필드 제안서][proposal-risk], [#152][pr152] → [#154][pr154]).
- **오류 수정은 재현 테스트 먼저.** 고치기 전에 실패하는 것을 확인하고 고쳤습니다.
- **PR 설명에 범위를 밝힘.** 다른 담당자가 알아야 할 변경, 실행한 검증과 하지 않은 검증을 나눠 적었습니다.
- **위험한 경로는 기본으로 잠금.** 설정이 빠지면 켜지지 않고 서버가 시작을 거부하게 했습니다.

## 한계와 남은 과제

- 작업 큐가 없습니다. STT · AI 처리는 같은 프로세스의 BackgroundTasks 로 돌아, 처리 중에 재시작하면 작업이 사라집니다. 지금은 멈춤 판정으로 실패 처리한 뒤 다시 시도하게 합니다.
- 실제 상담 데이터로 검증하지 않았습니다. 개발과 시연은 가상 사례로 했고, 모델 품질 평가는 팀원 담당 영역입니다.
- 음성 파일은 서버 디스크에 저장합니다. 객체 저장소로 옮기지 않았습니다.
- LangGraph Agent 는 구조만 있고 노드 본문이 비어 있습니다.
- 상담사 웹에는 자동 시험과 훅 규칙 검사가 없습니다. 타입 검사 · 빌드 · 브라우저 확인에 기대고 있고, 그 틈으로 화면이 비는 오류가 `main` 에 들어간 적이 있습니다([기록](../logs/2026-11-24-ispot-screen-bugs-build-missed.md)).
- modeling 경로는 외부로 보내기 전 가리기가 완전하지 않아 운영 설정에서 기본으로 잠겨 있습니다.

## 개발 도구 활용

개발 · 검증 · 문서화 전 과정에 AI 코딩 도구(Claude Code, 교차검증에 Codex)를 썼고, 커밋에 `Co-Authored-By` 로 표시돼 있습니다. 무엇을 만들지와 범위를 정하고, 팀과 계약을 합의하고, 재현 테스트 · 교차검증 · CI 결과를 보고 병합을 결정하는 일을 제가 했습니다. 이 문서도 AI 도구의 도움을 받아 정리했고, 수치와 링크는 저장소와 CI 기록에서 확인한 값입니다.

[포트폴리오 홈으로](../README.md)

[repo]: https://github.com/jeongin721/I-SPOT
[commit]: https://github.com/jeongin721/I-SPOT/commit/d3410bb1f06d694f4c0453472e57b996d6911f61
[backend]: https://github.com/jeongin721/I-SPOT/tree/d3410bb1f06d694f4c0453472e57b996d6911f61/backend
[contract]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/docs/API_CONTRACT.md
[my-prs]: https://github.com/jeongin721/I-SPOT/pulls?q=is%3Apr+author%3Anocap11+is%3Amerged
[ci-run]: https://github.com/jeongin721/I-SPOT/actions/runs/45927367584

[state-machine]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/app/core/state_machine.py
[ai-adapter]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/app/adapters/ai_adapter.py
[agent-graph]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/agent/graph.py
[plan-agent]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/I-SPOT_DOCS/docs/PLAN_langgraph_agent.md
[proposal-risk]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/I-SPOT_DOCS/docs/PROPOSAL_risk_fields.md
[pii-crypto]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/app/core/pii_crypto.py
[db-guard]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/db_guard.py
[ci-backend]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/.github/workflows/backend-ci.yml
[deploy-script]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/deploy/web-deploy.sh
[cw-client]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/counselor-web/src/api/client.ts
[cw-types]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/counselor-web/src/api/types.ts
[cw-remote]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/counselor-web/src/data/useRemote.ts
[audit-service]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/app/services/audit_service.py
[signal-history]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/app/services/signal_history_service.py
[dockerignore]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/.dockerignore
[cw-transcript]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/counselor-web/src/data/useTranscriptReview.ts

[t-e2e]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_e2e_flow.py
[t-summary]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_summary_review.py
[t-analysis]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_analysis.py
[t-lg]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_langgraph_adapter.py
[t-graph]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_agent_graph.py
[t-modeling]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_modeling_ai_adapter.py
[t-late]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_analysis_late_results.py
[t-signals]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_analysis_signals_first.py
[t-config]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_config_security.py
[t-concurrency]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_concurrency_guards.py
[t-stale]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_stale_processing.py
[t-pii]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_case_personal_info.py
[t-known]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_ai_known_identifiers.py
[t-accesslog]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_access_log_query.py
[t-logtext]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_log_exception_text.py
[t-account]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_account_state.py
[t-auth-races]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_auth_races.py
[t-password]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_password_policy.py
[t-signup]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_signup.py
[t-signup-races]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_signup_races.py
[t-risk]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_risk_assessments.py
[t-overall-risk]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_overall_risk_assessment.py
[t-sessions]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_sessions.py
[t-followup]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_followup_checklist.py
[t-ner]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_modeling_ner_windows.py
[t-residual]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_modeling_gateway_residual.py
[t-case-sort]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_case_list_sort.py
[t-schedule]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_child_app_schedule.py
[t-signal-history]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_signal_history.py
[t-audio]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_audio.py
[t-voice-marks]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_voice_marks_backend.py
[t-law-guide]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_law_guide.py
[t-image]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_backend_image.py
[t-optional]: https://github.com/jeongin721/I-SPOT/blob/d3410bb1f06d694f4c0453472e57b996d6911f61/backend/tests/test_ai_contract_optional_fields.py

[pr6]: https://github.com/jeongin721/I-SPOT/pull/6
[pr10]: https://github.com/jeongin721/I-SPOT/pull/10
[pr13]: https://github.com/jeongin721/I-SPOT/pull/13
[pr19]: https://github.com/jeongin721/I-SPOT/pull/19
[pr21]: https://github.com/jeongin721/I-SPOT/pull/21
[pr23]: https://github.com/jeongin721/I-SPOT/pull/23
[pr25]: https://github.com/jeongin721/I-SPOT/pull/25
[pr26]: https://github.com/jeongin721/I-SPOT/pull/26
[pr28]: https://github.com/jeongin721/I-SPOT/pull/28
[pr30]: https://github.com/jeongin721/I-SPOT/pull/30
[pr32]: https://github.com/jeongin721/I-SPOT/pull/32
[pr33]: https://github.com/jeongin721/I-SPOT/pull/33
[pr35]: https://github.com/jeongin721/I-SPOT/pull/35
[pr42]: https://github.com/jeongin721/I-SPOT/pull/42
[pr43]: https://github.com/jeongin721/I-SPOT/pull/43
[pr46]: https://github.com/jeongin721/I-SPOT/pull/46
[pr49]: https://github.com/jeongin721/I-SPOT/pull/49
[pr50]: https://github.com/jeongin721/I-SPOT/pull/50
[pr51]: https://github.com/jeongin721/I-SPOT/pull/51
[pr54]: https://github.com/jeongin721/I-SPOT/pull/54
[pr58]: https://github.com/jeongin721/I-SPOT/pull/58
[pr62]: https://github.com/jeongin721/I-SPOT/pull/62
[pr63]: https://github.com/jeongin721/I-SPOT/pull/63
[pr64]: https://github.com/jeongin721/I-SPOT/pull/64
[pr68]: https://github.com/jeongin721/I-SPOT/pull/68
[pr69]: https://github.com/jeongin721/I-SPOT/pull/69
[pr71]: https://github.com/jeongin721/I-SPOT/pull/71
[pr72]: https://github.com/jeongin721/I-SPOT/pull/72
[pr73]: https://github.com/jeongin721/I-SPOT/pull/73
[pr74]: https://github.com/jeongin721/I-SPOT/pull/74
[pr76]: https://github.com/jeongin721/I-SPOT/pull/76
[pr77]: https://github.com/jeongin721/I-SPOT/pull/77
[pr78]: https://github.com/jeongin721/I-SPOT/pull/78
[pr79]: https://github.com/jeongin721/I-SPOT/pull/79
[pr92]: https://github.com/jeongin721/I-SPOT/pull/92
[pr99]: https://github.com/jeongin721/I-SPOT/pull/99
[pr103]: https://github.com/jeongin721/I-SPOT/pull/103
[pr108]: https://github.com/jeongin721/I-SPOT/pull/108
[pr109]: https://github.com/jeongin721/I-SPOT/pull/109
[pr110]: https://github.com/jeongin721/I-SPOT/pull/110
[pr119]: https://github.com/jeongin721/I-SPOT/pull/119
[pr125]: https://github.com/jeongin721/I-SPOT/pull/125
[pr127]: https://github.com/jeongin721/I-SPOT/pull/127
[pr138]: https://github.com/jeongin721/I-SPOT/pull/138
[pr139]: https://github.com/jeongin721/I-SPOT/pull/139
[pr141]: https://github.com/jeongin721/I-SPOT/pull/141
[pr149]: https://github.com/jeongin721/I-SPOT/pull/149
[pr152]: https://github.com/jeongin721/I-SPOT/pull/152
[pr154]: https://github.com/jeongin721/I-SPOT/pull/154
[pr173]: https://github.com/jeongin721/I-SPOT/pull/173
[pr177]: https://github.com/jeongin721/I-SPOT/pull/177
[pr192]: https://github.com/jeongin721/I-SPOT/pull/192
[pr199]: https://github.com/jeongin721/I-SPOT/pull/199
[pr203]: https://github.com/jeongin721/I-SPOT/pull/203
[pr205]: https://github.com/jeongin721/I-SPOT/pull/205
