# API 스펙 — 채팅 (초안)

- 기준: [PRD 4-4 채팅](../PRD.md#4-4-채팅) (spec main), 디자인 답변 (12/1, 12/2), 웹 답변 W-01 · W-04 · W-05 (11/30), 와이어프레임 채팅 (12/2), 스키마 V9
- 채팅 API는 모두 새로 만든다. 담당 나현
- 화면 문구는 이 스펙에 적지 않는다. PRD 4-4 화면 상태를 따른다

---

## 공통 규칙

[인증 · 계정 API 스펙](api-auth.md#공통-규칙)과 같은 규칙이다.

- 경로는 `/api/v1/...`
- 인증은 `Authorization: Bearer <액세스 토큰>`
- 성공 응답은 `{ "data": ... }`. 내용이 없으면 204
- 실패 응답은 `{ "code": "...", "message": "..." }`
- 시각은 UTC ISO-8601 문자열

---

## 1. API 목록

| # | 메서드 · 경로 | 하는 일 | 쓰는 화면 |
|---|---|---|---|
| C-1 | `GET /api/v1/chats/current` | 채팅 화면 불러오기 | 챗봇 탭 진입, 다시 들어옴 |
| C-2 | `POST /api/v1/chats/current/messages` | 질문 보내기 | 전송 버튼 |
| C-3 | `GET /api/v1/chats/current/messages/{messageId}` | 답변 하나 다시 불러오기 | 답변을 기다리는 동안 2~3초마다 |
| C-4 | `POST /api/v1/chats/current/messages/{messageId}/retry` | 다시 묻기 | 실패 안내의 버튼 |
| C-5 | `POST /api/v1/chats` | 새 대화 시작하기 | 더보기 메뉴 |

- 프리런칭은 회원당 대화가 하나라 `current`로 부른다. 나중에 채팅방이 여러 개가 되면 `/chats`, `/chats/{chatId}`를 더하고 `current`는 그대로 둔다
- 관련 저장물을 눌러 원문을 여는 것은 채팅 API가 아니라 저장물의 "원문 열기" API를 쓴다 (4절)

---

## 2. 공통 모양

### 메시지

```json
{
  "id": 102,
  "role": "ASSISTANT",
  "status": "DONE",
  "content": "노션 회의록 템플릿을 저장해 두셨어요. 안건 · 결정 · 할 일 칸이 나뉜 양식이에요.",
  "failCode": null,
  "retryable": false,
  "createdAt": "2026-12-12T03:00:10Z",
  "references": [
    { "savedItemId": 55, "title": "노션 회의록 템플릿", "savedAt": "2026-11-20T01:00:00Z",
      "originalUrl": "https://...", "videoStartSeconds": null,
      "cited": true, "memoOnly": false, "deleted": false },
    { "savedItemId": 31, "title": "주간 회고 양식", "savedAt": "2026-11-20T02:00:00Z",
      "originalUrl": "https://...", "videoStartSeconds": null,
      "cited": false, "memoOnly": true, "deleted": false }
  ]
}
```

| 필드 | 설명 |
|---|---|
| `role` | `USER`(질문), `ASSISTANT`(답변) |
| `status` | `GENERATING`(만드는 중), `DONE`, `FAILED`. 질문은 항상 `DONE` |
| `content` | 말풍선의 글. 만드는 중이거나 실패하면 빈 문자열. 답변 글은 굵게(`**글**`), 목록(`- `), 줄바꿈만 쓴다. 링크 · 이미지 · 표는 들어가지 않는다 (PRD 확정 12/1). 와이어프레임의 굵은 첫 줄도 이 글 안의 굵은 글씨다 |
| `failCode` | `FAILED`일 때만. `ERROR`, `LIMIT_EXCEEDED` |
| `retryable` | 참이면 [다시 묻기]를 보여 준다. 대화의 마지막 메시지가 `ERROR` 실패일 때만 참이다 |
| `references` | 답변의 관련 저장물. 최대 5개, 화면에 보일 순서대로. 질문과 실패한 답변은 빈 배열 |

관련 저장물

| 필드 | 설명 |
|---|---|
| `title`, `savedAt` | 목록에 보이는 제목과 저장일. 지금 저장물의 값이다 (제목을 고치면 예전 답변에도 바뀐 제목이 보인다) |
| `originalUrl`, `videoStartSeconds` | 원문을 새 탭으로 열 때 쓴다. 유튜브 시작 시점은 화면이 주소에 붙인다 |
| `cited` | 참이면 답변에 쓴 저장물. 거짓이면 "관련 자료"로 구분해 보여 준다 |
| `memoOnly` | 참이면 "메모" 뱃지. 내용 없이 메모만 있는 저장물(인스타그램처럼 링크만 저장된 것)이다 |
| `deleted` | 참이면 "삭제된 정보예요."로 보이고 누를 수 없다. 이때 `title`, `originalUrl`은 `null`이다 |

상태별로 화면에 보이는 것 (서버는 상태만 준다)

| 상태 | 화면에 보이는 것 |
|---|---|
| `GENERATING` | 로딩 |
| `FAILED` + `ERROR` | 실패 안내 + 다시 묻기 (`retryable`이 참일 때) |
| `FAILED` + `LIMIT_EXCEEDED` | 한도 초과 안내, 다시 묻기 없음 |

- 문구는 PRD 4-4 화면 상태를 따른다
- 답변 글(`DONE`의 `content`)은 서버가 만든다
- 관련 저장물을 찾지 못하면 안내 글을 `content`로 내려준다. 문구는 PRD 4-4 화면 상태와 UX 라이팅 가이드를 따른다. 이때 `references`는 빈 배열이다

### 하루 한도

```json
{ "used": 5, "limit": 30, "resetAt": "2026-12-12T15:00:00Z" }
```

| 필드 | 설명 |
|---|---|
| `used` | 오늘 쓴 질문 수. 어떤 질문을 세는지는 5절 2번 (논의) |
| `limit` | 하루 한도 (30) |
| `resetAt` | 다시 채워지는 시각 |

---

## 3. 상세

### C-1. 채팅 화면 불러오기

`GET /api/v1/chats/current?before={messageId}&limit=50`

| 파라미터 | 필수 | 설명 |
|---|---|---|
| `before` | 아니오 | 이 메시지보다 앞의 메시지를 받는다. 없으면 가장 최근부터 |
| `limit` | 아니오 | 기본 50, 최대 100 |

응답 200

```json
{
  "data": {
    "chatId": 7,
    "hasSavedItems": true,
    "hasProcessingItems": false,
    "dailyLimit": { "used": 5, "limit": 30, "resetAt": "2026-12-12T15:00:00Z" },
    "messages": [ { "…메시지…": "" } ],
    "hasMore": false
  }
}
```

| 필드 | 설명 |
|---|---|
| `chatId` | 지금 대화. 아직 질문한 적이 없으면 `null`이고 `messages`는 빈 배열 |
| `hasSavedItems` | 거짓이면 0개 화면(PRD 4-4 화면 상태의 저장 안내 + [첫 링크 담기])을 보여 주고 전송 버튼을 끈다. 정리 전 · 정리 중인 저장물도 센다 |
| `hasProcessingItems` | 참이면 정리 전 · 정리 중인 저장물이 있다. 정리 중 안내에 쓴다 (5절 1번) |
| `messages` | 오래된 것부터. 화면은 맨 아래(최신)를 보여 준다 |
| `hasMore` | 더 앞의 메시지가 있는지 |

- 대화가 없어도 404가 아니라 200이다
- 마지막 메시지가 `GENERATING`이면 화면은 로딩을 이어서 보여 주고 C-3으로 다시 불러온다 (W-04-1)

### C-2. 질문 보내기

`POST /api/v1/chats/current/messages`

요청

```json
{ "content": "회의록 템플릿 저장한 거 있었지?" }
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `content` | 예 | 질문. 앞뒤 공백을 뺀 1~500자 (PRD: 질문은 500자까지 입력할 수 있다) |

응답 201

```json
{
  "data": {
    "chatId": 7,
    "question": { "id": 101, "role": "USER", "status": "DONE", "content": "회의록 템플릿 저장한 거 있었지?", "…": "" },
    "answer":   { "id": 102, "role": "ASSISTANT", "status": "GENERATING", "content": "", "…": "" },
    "dailyLimit": { "used": 6, "limit": 30, "resetAt": "2026-12-12T15:00:00Z" }
  }
}
```

- 바로 응답한다. 답변은 뒤에서 만들고, 화면은 `answer.id`로 C-3을 2~3초마다 부른다
- 대화가 없으면 이때 만든다
- **하루 한도를 넘었으면** 에러가 아니라 201이다. `answer`가 `FAILED` + `LIMIT_EXCEEDED`로 바로 온다. 질문과 안내가 대화에 남아야 하기 때문이다
- 서버는 30초 안에 답변을 못 만들면 `FAILED` + `ERROR`로 바꾼다. 웹은 요청 제한 시간을 따로 길게 둘 필요가 없다 (W-04-2)

에러

| HTTP | code | 언제 |
|---|---|---|
| 400 | `INVALID_INPUT` | 질문이 비었거나 너무 김 |
| 409 | `CHAT_ANSWER_IN_PROGRESS` | 만드는 중인 답변이 있음. 기다리는 동안에는 새 질문을 보낼 수 없다 |
| 409 | `CHAT_NO_SAVED_ITEM` | 저장물이 0개. 화면은 전송 버튼을 꺼 두지만 서버도 막는다 |

### C-3. 답변 하나 다시 불러오기

`GET /api/v1/chats/current/messages/{messageId}`

응답 200

```json
{
  "data": {
    "message": { "id": 102, "role": "ASSISTANT", "status": "DONE", "content": "…", "references": [], "…": "" },
    "dailyLimit": { "used": 6, "limit": 30, "resetAt": "2026-12-12T15:00:00Z" }
  }
}
```

- `status`가 `GENERATING`이 아니게 되면 그만 부른다
- 답변이 `DONE`이 되면 `references`가 같이 채워져 온다

에러

| HTTP | code | 언제 |
|---|---|---|
| 404 | `CHAT_MESSAGE_NOT_FOUND` | 내 지금 대화의 메시지가 아님 (새 대화를 시작한 뒤 포함) |

### C-4. 다시 묻기

`POST /api/v1/chats/current/messages/{messageId}/retry`

- `messageId`는 실패한 답변의 id다. 요청 본문은 없다
- 새 메시지를 만들지 않는다. 그 답변이 `GENERATING`으로 돌아가고, 답이 오면 **같은 자리에** 보인다 (디자인 답 12/2)

응답 200: C-3과 같은 모양. `message.status`는 `GENERATING`

- 다시 묻는 시점에 하루 한도를 넘었으면 200이고 `message`가 `FAILED` + `LIMIT_EXCEEDED`로 온다

에러

| HTTP | code | 언제 |
|---|---|---|
| 404 | `CHAT_MESSAGE_NOT_FOUND` | 내 지금 대화의 메시지가 아님 |
| 409 | `CHAT_RETRY_NOT_ALLOWED` | 대화의 마지막 메시지가 아님, `ERROR` 실패가 아님 (`retryable`이 거짓) |

### C-5. 새 대화 시작하기

`POST /api/v1/chats`

- 요청 본문은 없다. 지금 대화를 비운다. 지난 대화는 다시 볼 수 없다
- 하루 한도는 그대로다. 비운 대화에서 쓴 질문 수도 센다

응답 204

- 비울 대화가 없어도 204다. 동시에 두 번 와도 둘 다 204다

에러

| HTTP | code | 언제 |
|---|---|---|
| 409 | `CHAT_ANSWER_IN_PROGRESS` | 답변을 만드는 중. 화면은 버튼을 꺼 두지만 서버도 막는다 |

---

## 4. 같이 쓰는 다른 API

| API | 쓰는 곳 | 스펙 |
|---|---|---|
| `GET /api/v1/members/me` | 인사 문구의 닉네임 | [인증 · 계정 A-5](api-auth.md#a-5-내-정보--새로) |
| 원문 열기 (저장물) | 관련 저장물을 눌러 원문을 새 탭으로 열 때. 누른 위치 `CHAT`을 싣는다. 그 저장물이 확인으로 바뀐다 (PRD CHAT-02, 논의) | 저장물 스펙 (나현, 아직 안 씀) |
| 링크 저장 (가져오기) | 0개 화면의 [첫 링크 담기] | 가져오기 스펙 (승환) |

- 원문 열기는 웹이 새 탭을 먼저 열고 뒤에서 보낸다(`keepalive`). 실패해도 원문은 열린다 (W-01-1)

---

## 5. 정해야 하는 것

| # | 질문 | 누구 | 제안 | 상태 |
|---|---|---|---|---|
| 1 | 정리 중 안내("방금 담은 정보는 정리가 끝나면 꺼내볼 수 있어요")를 어느 답변에 붙일지. PRD는 "질문하는 순간 정리 중인 저장물이 있으면"인데, 서버는 그 순간의 상태를 답변마다 저장하지 않는다 | 디자인 + 웹 | **가장 마지막 답변 아래에만**, 지금 정리 중인 저장물이 있을 때(`hasProcessingItems`) 붙인다. 정리가 끝나면 안내가 사라진다. 예전 답변에는 붙이지 않는다 | 논의 |
| 2 | 하루 질문 한도(`used`)에 어떤 질문을 셀지. PRD에는 "질문은 하루 30번까지"만 있다 | 나현 | 답변이 만들어졌거나 만드는 중인 질문만 센다. 실패한 질문은 세지 않는다 | 논의 |

## 6. 웹이 따르는 흐름

진입

1. C-1을 부른다. `hasSavedItems`가 거짓이면 0개 화면
2. `messages`가 비어 있으면 인사 문구, 아니면 대화를 그리고 맨 아래로 간다
3. 마지막 메시지가 `GENERATING`이면 C-3 반복으로 이어진다

질문

1. C-2를 부른다. 받은 `question`, `answer`를 대화에 붙인다. 전송 버튼과 [새 대화 시작하기]를 끈다
2. `answer.status`가 `GENERATING`이면 C-3을 2~3초마다 부른다
3. `DONE`이면 답변과 관련 저장물을, `FAILED`면 `failCode`에 맞는 안내를 그린다. 버튼을 다시 켠다

다시 묻기

1. `retryable`인 실패 안내의 버튼을 누르면 C-4를 부른다
2. 그 말풍선을 로딩으로 바꾸고 C-3 반복으로 이어진다
