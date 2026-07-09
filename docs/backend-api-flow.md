# Backend API Flow

이 문서는 `mongle-server`가 프론트엔드(`mongle-web`)와 AI 서버(`mongle-ai`) 사이에서 API를 어떻게 중계하고 저장하는지 정리한다.

## 기본 원칙

- 브라우저는 내부 서비스 토큰을 알면 안 된다.
- 프론트엔드가 호출하는 Django API는 `Authorization: Bearer {access_token}` 기반으로 인증한다.
- Django가 AI 서버를 호출할 때는 내부 헤더를 붙인다.
- AI 내부 인증은 **`X-API-Key` 단독**이다 (mongle-ai `require_api_key`, ADR 0005). 과거 문서의
  `X-Internal-Service-Token`은 AI가 읽지 않는 헤더였고 2026-07-09 코드에서도 제거됐다.
- DB 저장은 Django가 담당한다.

## 공통 헤더

### Web -> Django

| Header | 설명 |
| --- | --- |
| `Authorization: Bearer {access_token}` | 로그인 사용자 인증 |
| `Content-Type: application/json` | JSON 요청 |
| `X-Client-Type` | 클라이언트 구분 |
| `X-Client-Version` | 클라이언트 버전 |

### Django -> AI

| Header | 설명 |
| --- | --- |
| `X-API-Key` | AI 내부 인증 (`MONGLE_API_KEY`) — 유일한 인증 헤더 |
| `X-Request-Id` | 요청 추적 ID |
| `User-Agent: mongle-server/1.0` | RunPod 프록시(Cloudflare)의 기본 urllib UA 차단(1010) 우회 |
| `Content-Type: application/json` | JSON 요청 |

## TODO 플래너 흐름

### 1. 멀티턴 대화

```text
mongle-web
  POST /api/v1/todos/chat/
    Authorization: Bearer {access_token}

mongle-server
  POST {MONGLE_AI_API_BASE}/v1/todo/chat
    X-API-Key: {MONGLE_AI_API_KEY}

mongle-ai
  202 pending + job_id 반환

mongle-web
  GET /api/v1/todos/chat/{job_id}/
    Authorization: Bearer {access_token}

mongle-server
  GET {MONGLE_AI_API_BASE}/v1/todo/chat/{job_id}
    X-API-Key: {MONGLE_AI_API_KEY}

mongle-ai
  pending, error, done + follow_up 또는 candidates 반환
```

프론트는 `/todos/chat/` 응답으로 받은 `job_id`를 폴링한다. 최종 응답이 `follow_up`이면 같은 `thread_id`로 대화를 이어가고, `candidates`이면 생성된 계획을 화면에 보여준다. 플랜 생성은 RunPod/LLM 호출 시간이 길 수 있으므로 브라우저 요청 하나를 끝까지 붙잡지 않는다.

### 2. 프론트 플래너 저장

```text
mongle-web
  POST /api/v1/todos/planner-confirm/
    Authorization: Bearer {access_token}

mongle-server
  현재 로그인 사용자 기준으로 Todo/Schedule 저장
  오늘 날짜 Todo가 있으면 quest 생성 시도

mongle-ai
  POST /v1/quest/generate
    X-API-Key: {MONGLE_AI_API_KEY}
```

`/todos/planner-confirm/`은 브라우저에서 호출하는 저장 API다. 내부 서비스 토큰을 요구하지 않고, 저장 대상 사용자는 `request.user`다.

저장 시 후보는 날짜 기준으로 다시 분류한다.

| 조건 | 저장 위치 |
| --- | --- |
| `due_date == 오늘` | `Todo` |
| `due_date != 오늘` | `Schedule` |

### 3. (제거됨) AI 내부 commit — `/todos/commit/`

과거 문서는 AI/internal이 `POST /api/v1/todos/commit/`로 저장을 콜백하는 계약을 기술했으나,
**이 라우트는 현재 존재하지 않는다** (`apps/todos/urls.py`에 없음 — 미정의 뷰와 함께 제거됨).
저장은 전부 브라우저 인증 경로(`/todos/planner-confirm/`, `/todos/confirm/`)로 이뤄진다.
AI의 `/v1/todo/commit`은 별개 엔드포인트이며 Django가 현재 호출하지 않는다(아래 표 참조).

## TODO 관련 endpoint 구분

| Endpoint | 호출자 | 인증 | 역할 |
| --- | --- | --- | --- |
| `POST /api/v1/todos/generate/` | Web | `Authorization` | 싱글턴 TODO 후보 생성 |
| `POST /api/v1/todos/chat/` | Web | `Authorization` | 멀티턴 플래너 대화 job 생성 |
| `GET /api/v1/todos/chat/{job_id}/` | Web | `Authorization` | 멀티턴 플래너 대화 job 상태/결과 조회 |
| `POST /api/v1/todos/planner-confirm/` | Web | `Authorization` | 플래너 후보를 현재 사용자 Todo/Schedule로 저장 |
| `POST /api/v1/todos/confirm/` | Web | `Authorization` | 일반 TODO 후보 확정 저장 |

## AI 서버 endpoint 구분

| AI endpoint | Django 호출 위치 | 역할 |
| --- | --- | --- |
| `POST /v1/todo/generate` | `TodoAIClient.generate()` | 싱글턴 후보 생성 |
| `POST /v1/todo/chat` | `TodoAIClient.submit_chat()` | 플래너 멀티턴 대화 job 생성 |
| `GET /v1/todo/chat/{job_id}` | `TodoAIClient.poll_chat()` | 플래너 멀티턴 대화 job 상태/결과 조회 |
| `POST /v1/todo/commit` | 현재 Django에서 직접 사용하지 않음 | AI 내부 commit 그래프 |
| `POST /v1/quest/generate` | `_assign_quests_to_todos()` | 저장된 오늘 Todo에 퀘스트 분배 |

## 주의사항

- Django `/todos/commit/` 라우트는 제거됐다. AI의 `/v1/todo/commit`과 혼동하지 말 것(후자도 현재 Django가 호출하지 않음).
- 저장은 `/todos/planner-confirm/`(플래너) 또는 `/todos/confirm/`(일반)을 사용한다.
- AI 내부 인증 헤더는 `X-API-Key` 하나다. `X-Internal-Service-Token`은 AI가 읽지 않아 2026-07-09 코드·문서에서 제거됐다.
