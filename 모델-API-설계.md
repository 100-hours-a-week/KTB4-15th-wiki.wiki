## [API 명세서](https://docs.google.com/spreadsheets/d/1YdbOJV-dArVgpkopkFan-Zb9h85m2N2_MvXofYRC5Wg/edit?gid=2042086698#gid=2042086698)

# 1. 설계 목적

AI Server가 담당하는 기능을 안정적으로 제공하기 위한 API 구조와 서비스 간 연동 방식을 설계하는 것을 목적으로 한다.

Backend와 AI Server 사이의 역할과 호출 방향을 명확히 정의하고,
LLM 기반 대화 및 상품 추천, 사용자 이미지 검증, 가상피팅과 같은 AI 기능을
RESTful API를 통해 일관된 방식으로 제공할 수 있도록 각 Endpoint의 Request/Response 구조와 처리 흐름을 정의한다.

또한 장시간 소요될 수 있는 가상피팅 작업을 안정적으로 처리하기 위해
동기·비동기 처리 방식과 Webhook 기반 결과 전달 구조를 설계하고,
Runware 플랫폼에서 제공하는 Pruna API와 Local IDM-VTON을 활용한 fallback 전략을 통해 외부 모델 실패 상황에도 대응할 수 있도록 한다.

이와 함께 AI PostgreSQL과 `pgvector`를 활용한 상품 검색·추천 구조,
Backend와 AI Server 간 상품 데이터 분리 및 가격 갱신·알림 방식,
공통 오류 처리와 서버 간 인증 방식을 정의하여
각 서비스의 책임을 분리하고 향후 기능 확장과 모델 변경에 대응하기 쉬운 구조를 구축하는 것을 목표로 한다.

AI Server 담당 기능 :

- OpenAI 기반 대화 및 사용자 요구 조건 해석
- LangGraph State 기반 대화 문맥 유지
- PostgreSQL `pgvector` 기반 상품 metadata 필터링 및 유사도 검색
- 사용자 전신 이미지 검증 및 전처리
- Runware 플랫폼에서 제공하는 Pruna API 및 로컬 IDM-VTON 기반 가상피팅
- V1 Pruna API 동기 가상피팅 처리
- V2 Pruna API 비동기 처리 및 Pruna API 동기 fallback
- V3 Pruna API 비동기 처리 및 로컬 IDM-VTON fallback
- 비동기 결과 수신 후 Backend로 결과 전달
- 가상피팅 결과에 대한 OpenAI 기반 제목 및 코멘트 생성

---

# 2. AI Server의 서비스 내 역할

## 전체 서비스 연동 구조

```mermaid
flowchart LR
    FE[Frontend]
    BE[Backend]
    BDB[(Backend DB)]

    AI[AI Server]
    AIDB[(AI PostgreSQL + pgvector)]
    OPENAI[OpenAI]
    PRUNA[Pruna API]
    RUN[Runware 플랫폼]
    LOCAL[Local IDM-VTON]

    FE -->|사용자 요청| BE
    BE -->|서비스 데이터 조회/저장| BDB
    BE -->|AI API 호출| AI

    AI -->|대화 / LLM 요청| OPENAI
    AI -->|상품 정보 조회 / Vector 유사도 검색| AIDB

    RUN -->|Pruna API 제공| PRUNA
    AI -->|V1 동기 / V2·V3 비동기 요청| PRUNA
    PRUNA -->|동기 결과 또는 Runware 플랫폼 Webhook| AI

    AI -->|V3 fallback| LOCAL
    LOCAL -->|fallback 결과| AI

    AI -->|V1 응답 또는 V2·V3 결과 전달| BE
    AI -->|가격 하락 알림 전달| BE
    BE -->|결과 저장| BDB

    BE -->|응답 / 상태 반환| FE
```

AI Server는 Frontend에서 직접 호출되지 않고 Backend를 통해 호출된다.

Backend는 사용자, 채팅방, 찜 목록, 가상피팅 작업 상태 등 서비스의 핵심 데이터를 관리하며,
AI Server는 Backend에서 전달받은 요청을 기반으로 AI 기능을 수행한다.

Backend DB와 AI DB는 분리하며, AI DB는 PostgreSQL을 사용한다.
상품 설명 embedding과 유사도 검색은 별도 PostgreSQL `pgvector`를 두지 않고 PostgreSQL의 `pgvector`를 사용한다.

AI Server는 기능에 따라 OpenAI, AI PostgreSQL의 `pgvector`, Runware 플랫폼에서 제공하는 Pruna API를 사용한다.

- OpenAI : 사용자 요청 해석, 대화 응답 생성, 가상피팅 완료 이미지를 기반으로 `llm_title`, `llm_comment` 생성
- AI PostgreSQL : 상품 metadata, 상품 설명, 가격, 추천 여부 등 AI 처리에 필요한 상품 정보 관리
- `pgvector` : 상품 설명 embedding 저장 및 유사도 검색
- Pruna API : Runware 플랫폼에서 제공되는 가상피팅 API
- Local IDM-VTON : V3에서 Pruna API 비동기 처리 실패 시 사용하는 fallback 가상피팅 모델

가상피팅은 처리 전략에 따라 V1, V2, V3으로 구분한다.

- **V1** : Pruna API 동기 방식
- **V2** : Pruna API 비동기 방식 + fallback Pruna API 동기
- **V3** : Pruna API 비동기 방식 + fallback Local IDM-VTON

V2와 V3의 fallback은 AI Server 내부 처리 전략이므로 Backend가 별도의 fallback API를 호출하지 않는다.

각 방식의 세부 처리 흐름은 아래의 `가상피팅 상세 흐름`에서 별도로 설명한다.

## 채팅 요청 처리 구조

Backend는 사용자의 모든 채팅 입력을 `/api/v1/chat/stream`으로 전달하고,
AI Server가 LangGraph State와 현재 메시지를 기반으로 처리 방향을 판단한다.

```mermaid
flowchart TD
    FE[Frontend] --> BE[Backend]
    BE -->|POST /api/v1/chat/stream| AI[AI Server]
    AI --> STATE[LangGraph State + 현재 message]
    STATE --> JUDGE{Intent 판단}

    JUDGE -->|일반 대화| CHAT[OpenAI LLM 응답]
    JUDGE -->|상품 추천 의도| SUMMARY[현재 조건 요약 및 추천 확인]

    SUMMARY -->|사용자 동의| REC[상품 검색 및 추천]
    SUMMARY -->|사용자 거절 + 변경 조건 명시| UPDATE[조건 갱신]
    SUMMARY -->|사용자 거절만 표현| ASK[변경 희망 사항 질문]

    UPDATE --> SUMMARY

    CHAT --> SSE[SSE]
    SUMMARY --> SSE
    ASK --> SSE
    REC --> SSE

    SSE --> TOKEN[token 이벤트]
    SSE --> PRODUCTS[products 이벤트]
    SSE --> DONE[done 이벤트]
```

이 구조를 통해 `"응"`, `"오버핏"`, `"다른 것도 보여줘"`처럼 현재 메시지만으로 의미를 판단하기 어려운 입력도
이전 대화 State와 함께 해석할 수 있다.

---

# 3. 상품 데이터 분리 및 가격 갱신 구조

```mermaid
sequenceDiagram
    participant C as 상품 목록 페이지
    participant AI as AI Server
    participant AIDB as AI PostgreSQL
    participant BE as Backend

    C->>AI: 전체 상품 가격 재수집
    AI->>AIDB: 전체 상품 가격 갱신 및 가격 변동 확인
    AIDB-->>AI: 추천 이력 있는 가격 하락 상품 조회
    AI->>AI: 설정된 최대 전송 개수 적용
    AI->>BE: 가격 하락 알림 API 호출
    BE-->>AI: 처리 결과 반환
```

AI Server와 Backend는 각각 별도의 DB를 사용한다.

- **AI DB** : PostgreSQL을 사용하며 추천, 검색, 가상피팅 등 AI 기능에 필요한 상품 정보를 관리한다.
  상품명, 상품 설명, 설명 요약본, 색상, 카테고리, 이미지 URL, 상세페이지 URL,
  가격, 추천 여부를 저장한다.
- **Vector 검색** : 별도의 PostgreSQL `pgvector`를 두지 않고 AI PostgreSQL의 `pgvector`에 상품 설명 embedding을 저장하여 유사도 검색을 수행한다.
- **Backend DB** : 사용자, 채팅, 찜 목록, 가상피팅 작업 상태 등 서비스 데이터를 관리한다.

두 서버는 서로의 DB에 직접 접근하지 않는다.

가격 갱신 시에는 찜 목록에 포함된 상품만 확인하지 않고 **AI DB의 전체 상품을 다시 훑어 가격을 갱신**한다.
AI DB에는 해당 상품이 사용자에게 추천된 적이 있는지 확인할 수 있도록 추천 여부를 관리한다.

전체 상품의 가격 갱신이 끝나면 다음 이전에 추천된 적이 있는 상품 중에서 가격이 변동된 상품만 Backend의 가격 하락 알림 Endpoint로 전달한다.

---

# 4. 주요 식별자 설계

| 필드 | 타입 | 의미 | 관리 주체 |
|---|---|---|---|
| `user_id` | Long | 서비스 사용자 식별자 | Backend |
| `chat_id` | Long | 하나의 채팅방/대화 세션 식별자 | Backend |
| `product_id` | String | 상품 식별자 | Backend / AI PostgreSQL |
| `fitting_id` | String | 서비스 내부 가상피팅 작업 식별자 | Backend |
| `taskUUID` | String(UUID v4) | Runware 플랫폼의 Pruna API 작업 요청/응답 매칭 식별자 | AI Server |

### `chat_id`

chat_id는 하나의 사용자가 생성한 여러 채팅방을 구분하기 위한 채팅방 식별자이다.

```text
user_id = 10

chat_id = 101
 ├─ "소개팅에 입을 옷 추천해줘"
 ├─ "검정색이 좋아"
 └─ "응"

chat_id = 102
 ├─ "여름 여행룩 추천해줘"
 └─ "반바지는 싫어"
```

AI Server는 `chat_id`를 기준으로 LangGraph State를 구분하며, LangGraph의 `thread_id`로 `chat_id`를 사용할 수 있다.

### `fitting_id` / `taskUUID`

비동기 가상피팅에서 Backend는 서비스 내부 작업을 식별하기 위한 `fitting_id`를 생성하여 AI Server에 전달한다.

AI Server는 Runware 플랫폼에서 제공하는 Pruna API 비동기 요청 전에 UUID v4 형식의 `taskUUID`를 생성하고,
`fitting_id`와 `taskUUID`를 내부적으로 매핑한다.

```text
fitting_id = fit_12345
taskUUID = a770f077-f413-47de-9dac-be0b26a35da6
```

Runware 플랫폼의 Pruna API 비동기 결과에는 요청에 사용한 `taskUUID`가 함께 반환되므로,
AI Server는 Webhook으로 전달된 `taskUUID`를 이용하여 서비스 내부 `fitting_id`를 찾는다.

```text
Pruna API taskUUID
        ↓
AI Server 내부 매핑 조회
        ↓
Backend fitting_id
```

---

# 5. 엔드포인트 목록

| 구분 | Method | Endpoint | 호출 방향 | 기능 |
|---|---|---|---|---|
| 대화 및 상품 추천 스트리밍 | POST | `/api/v1/chat/stream` | Backend → AI | 대화 문맥을 기반으로 일반 대화·추천 조건 확인·상품 추천을 판단하고 SSE로 반환 |
| 찜 목록 기반 상품 추천 | POST | `/api/v2/chat/wishlist-recommendation` | Backend → AI | 최근 찜 상품을 기반으로 최대 6개 추천 |
| 가격 하락 알림 전송 | POST | `/api/v1/internal/price-drop-alerts` | AI → Backend | 전체 상품 가격 갱신 후 추천 이력이 있는 가격 하락 상품을 Backend에 전달 |
| 사용자 전신 이미지 검증 | POST | `/api/v1/validation/body-image` | Backend → AI | 전신 이미지 적합성 검증 및 전처리 |
| V1 동기 가상피팅 | POST | `/api/v1/sync-fitting` | Backend → AI | Pruna API 동기 방식으로 처리 후 동일 HTTP Response로 결과 반환 |
| V2 비동기 가상피팅 | POST | `/api/v2/async-fitting` | Backend → AI | Pruna API 비동기 처리, 실패 시 Pruna API 동기 fallback |
| V3 비동기 가상피팅 | POST | `/api/v3/async-fitting` | Backend → AI | Pruna API 비동기 처리, 실패 시 Local IDM-VTON fallback |
| Pruna API Webhook 수신 | POST | `/api/v2/webhooks/runware` | Runware 플랫폼 → AI | V2/V3 Pruna API 비동기 작업 결과 수신 |

---

# 6. 공통 오류 처리 정책

공통 오류는 여러 AI API에서 동일하게 발생할 수 있는 오류만 정의한다.

각 Endpoint에서만 발생하는 오류는 해당 API 상세 명세의 `특수 오류 처리`에서 별도로 정의한다.

## 공통 오류 응답 형식

일반 JSON Response를 사용하는 API는 오류 발생 시 다음 형식을 사용한다.

```json
{
  "code": 400,
  "message": "invalid_request",
  "data": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `code` | Integer | HTTP Status와 동일한 상태 코드 |
| `message` | String | Backend가 오류 유형을 식별하기 위한 메시지 코드 |
| `data` | Object / null | 오류에 따라 추가 정보가 필요한 경우 사용 |

## 공통 오류

| HTTP Status | message | 적용 대상 | 발생 예 |
|---:|---|---|---|
| `400 Bad Request` | `invalid_request` | 모든 Backend → AI API | 필수 필드 누락, 잘못된 타입, 허용되지 않은 enum, 비어 있는 배열 |
| `401 Unauthorized` | `unauthorized` | 인증이 필요한 내부 API | Backend 인증 정보 누락 또는 유효하지 않은 인증 정보 |
| `403 Forbidden` | `forbidden` | 인증이 필요한 내부 API | 인증은 되었지만 AI API 호출 권한이 없는 경우 |
| `500 Internal Server Error` | `internal_server_error` | 모든 AI API | 처리 중 예상하지 못한 AI Server 내부 예외 |
| `503 Service Unavailable` | `service_unavailable` | 외부 서비스 또는 로컬 모델 의존 API | 필수 외부 서비스 또는 내부 추론 자원을 사용할 수 없는 경우 |

### 400 Bad Request

Request 자체가 API Schema를 만족하지 못하는 경우 사용한다.

예:

- 필수 필드 누락
- `products` 배열이 비어 있음
- `main_category`가 `TOP`, `BOTTOM` 외 값
- URL 형식 오류
- `product_ids` 개수 조건 불일치

```json
{
  "code": 400,
  "message": "invalid_request",
  "data": null
}
```

### 401 / 403

AI Server는 Backend가 호출하는 내부 API 구조이므로 서버 간 인증 실패를 일반 입력 오류와 분리한다.

```json
{
  "code": 401,
  "message": "unauthorized",
  "data": null
}
```

```json
{
  "code": 403,
  "message": "forbidden",
  "data": null
}
```

### 500 Internal Server Error

AI Server 내부 로직에서 예상하지 못한 예외가 발생한 경우 사용한다.

외부 모델 자체의 실패나 사용자의 이미지 검증 실패처럼 원인이 명확한 오류는 가능한 한 각 Endpoint의 특수 오류로 구분하고,
모든 실패를 `500`으로 처리하지 않는다.

```json
{
  "code": 500,
  "message": "internal_server_error",
  "data": null
}
```

### 503 Service Unavailable

AI Server 자체는 동작하고 있지만 요청 처리에 필요한 외부 서비스 또는 추론 자원을 사용할 수 없어
현재 요청을 정상적으로 처리할 수 없는 경우 사용한다.

예:

- LLM 서비스 장시간 장애
- PostgreSQL `pgvector` 검색 불가
- AI PostgreSQL 연결 불가
- 가상피팅 기본 모델과 fallback 모델을 모두 사용할 수 없는 상태

```json
{
  "code": 503,
  "message": "service_unavailable",
  "data": null
}
```

---

# 7. API 상세 명세


## 대화 및 상품 추천 스트리밍

### Endpoint

```http
POST /api/v1/chat/stream
```

사용자의 모든 채팅 입력은 해당 Endpoint로 전달한다.

AI Server가 `chat_id`에 연결된 LangGraph State와 현재 `message`를 함께 분석하여 처리 방향을 결정한다.

### Request Body

```json
{
  "chat_id": 123,
  "user_id": 10,
  "message": "여름 소개팅에 입을 셔츠 추천해줘. 빨간색은 싫어."
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `chat_id` | Long | O | 채팅방/대화 세션 식별자 |
| `user_id` | Long | O | 사용자 식별자 |
| `message` | String | O | 사용자의 현재 입력 메시지 |

기존 검색 추천 API에서 사용하던 외부 필드 `query`는 제거한다.
상품 검색에 필요한 검색 Query는 AI Server가 LangGraph State와 현재 `message`를 기반으로 내부에서 생성한다.

### 처리 과정

1. `chat_id`를 기준으로 LangGraph State를 조회하거나 생성한다.
2. 기존 State와 현재 `message`를 함께 분석한다.
3. AI Server가 현재 사용자의 의도를 판단한다.
4. 일반 대화인 경우 OpenAI를 통해 LLM 응답을 생성하여 `token` SSE 이벤트로 스트리밍한다.
5. 상품 추천 의도인 경우 현재까지 파악된 조건을 요약하여 `"이 조건으로 추천해 드릴까요?"` 형태의 확인 응답을 `token` 이벤트로 스트리밍한다.
6. 사용자 응답에 대한 별도의 추가 질문을 생성하지 않는다.
7. 사용자가 요약 내용에 동의하면 현재까지 누적된 조건을 기준으로 검색을 진행한다.
8. 사용자가 `"아니오"`처럼 거절 의사만 표현하고 변경 조건을 제시하지 않은 경우에만 변경 희망 사항을 질문한다.
9. 사용자가 거절과 함께 변경 조건을 함께 제시한 경우 해당 조건을 State에 반영하고 다시 요약 확인 응답을 생성한다.
10. 누적된 사용자 조건을 기반으로 검색 조건을 생성한다.
11. 검색 조건을 embedding하여 query vector를 생성한다.
12. metadata를 이용하여 카테고리, 색상, 가격, 품절 여부 등의 조건을 필터링한다.
13. PostgreSQL `pgvector`에 저장된 상품 설명 embedding과 유사도 검색을 수행한다.
14. 최종 추천 상품을 최대 3개 선정한다.
15. 선정된 상품은 AI PostgreSQL에서 추천 이력이 있는 상품으로 표시한다.
16. 각 상품의 `product_id`를 기준으로 AI PostgreSQL에서 `product_name`, `image_url`, `detail_url`, `color`, `description_summary`를 조회한다.
17. 검색 기반 추천에서는 사전에 생성해 둔 `description_summary`를 `llm_comment`로 사용한다.
18. 추천 상품의 `product_id`, `product_name`, `image_url`, `detail_url`, `color`, `llm_comment`를 `products` SSE 이벤트로 반환한다.
19. 모든 처리가 완료되면 `done` 이벤트를 반환한다.

### SSE 이벤트

#### 상품 추천 조건 요약 및 확인

현재까지 파악된 조건을 요약하여 추천 진행 여부를 확인한다.

```text
event: token
data: {"chat_id":123,"content":"지금까지 말씀해주신 조건으로"}

event: token
data: {"chat_id":123,"content":" 추천해 드릴까요?"}

event: done
data: {"chat_id":123}
```

사용자가 `"아니오"`처럼 거절 의사만 표현하고 변경할 조건을 따로 말하지 않은 경우에만 변경 희망 사항을 질문한다.

```text
event: token
data: {"chat_id":123,"content":"어떤 걸 원하시나요?"}

event: done
data: {"chat_id":123}
```

#### 상품 추천이 발생한 경우

LLM 텍스트는 `token` 단위로 스트리밍하고,
추천 상품은 Top 3가 확정된 뒤 `products` 이벤트 한 번으로 전달한다.

```text
event: token
data: {"chat_id":123,"content":"조건에 맞는 상품을 찾아봤어요."}

event: products
data: {"chat_id":123,"products":[{"product_id":"0000001","product_name":"오버핏 코튼 셔츠","image_url":"https://example.com/products/0000001.jpg","detail_url":"https://shop.example.com/products/0000001","color":"NAVY","llm_comment":"차분한 네이비 컬러와 여유로운 실루엣이 특징인 셔츠입니다."},{"product_id":"0000002","product_name":"미니멀 드롭 숄더 셔츠","image_url":"https://example.com/products/0000002.jpg","detail_url":"https://shop.example.com/products/0000002","color":"BLUE","llm_comment":"깔끔한 디자인과 오버핏이 특징인 셔츠입니다."},{"product_id":"0000003","product_name":"데일리 레귤러 셔츠","image_url":"https://example.com/products/0000003.jpg","detail_url":"https://shop.example.com/products/0000003","color":"NAVY","llm_comment":"단정한 실루엣이 특징인 데일리 셔츠입니다."}]}

event: done
data: {"chat_id":123}
```

상품 결과의 JSON을 토큰 단위로 나누어 스트리밍하지 않는다.

- `token` : 채팅 말풍선에 이어 붙이는 LLM 텍스트
- `products` : 상품 카드 UI에 사용할 추천 결과
- `done` : 현재 SSE 응답 종료

### 검색 기반 상품 추천 내부 처리

채팅 중 사용자가 요약된 추천 조건에 동의한 경우 기존 검색 추천 로직을 내부적으로 실행한다.

```text
LangGraph State + 현재 message
        ↓
검색 조건 생성
        ↓
Query Embedding 생성
        ↓
Metadata Filtering
        ↓
PostgreSQL pgvector 유사도 검색
        ↓
Top 3 선정
        ↓
AI PostgreSQL 상품 상세 정보 조회
        ↓
description_summary → llm_comment 구성
        ↓
products SSE
```

검색 기반 상품 추천의 `llm_comment`는 추천 요청 시점에 새롭게 생성하지 않는다.

상품 데이터 수집 및 전처리 단계에서는 먼저 전체 상품 크롤링을 완료한 뒤,
별도 단계에서 상품 이미지 검증을 수행한다.
검증이 완료된 이미지에 대해 특징 추출 및 설명 생성 과정을 진행한다.

```mermaid
flowchart LR
    A[전체 상품 크롤링 완료] --> B[상품 이미지 검증]
    B --> C[이미지 특징 추출]
    C --> D[상품 설명 생성]
    D --> E[상품 설명 요약본 생성]
    E --> F[(AI PostgreSQL 저장)]
```

즉 검색 기반 추천의 추천 이유 생성 방식은 다음과 같다.

```text
이미지 특징
↓
상품 설명 생성
↓
상품 설명 요약본 description_summary 생성
↓
AI PostgreSQL에 사전 저장
↓
추천 시 조회하여 llm_comment로 사용
```

따라서 검색 기반 상품 추천 시에는 `llm_comment` 생성을 위한 추가 LLM 호출을 수행하지 않는다.

최종 추천 상품이 선정되면 AI Server가 AI PostgreSQL을 조회하여 Frontend 표시와 상세페이지 이동에 필요한 상품 정보를 함께 구성한다.
Backend는 추천 결과를 다시 AI DB에서 조회하지 않고, AI Server가 반환한 상품 정보를 Frontend에 전달할 수 있다.

추천 상품 한 건에 포함되는 주요 값은 다음과 같다.

- `product_id` : 상품 식별 및 후속 처리에 사용하는 ID
- `product_name` : 상품명
- `image_url` : 상품 이미지 URL
- `detail_url` : 상품 상세페이지 URL
- `color` : 상품 색상
- `llm_comment` : 추천 상품에 대한 LLM 기반 코멘트

---

### 특수 오류 처리

이 API는 `text/event-stream`을 사용하는 SSE API이므로 오류가 발생한 시점에 따라 처리 방식이 다르다.

#### SSE 연결 시작 전 오류

Request 검증, 인증, `chat_id` 형식 검증 등 스트림을 열기 전에 확인 가능한 오류는 일반 HTTP 오류 Response로 반환한다.

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `400` | `invalid_request` | `chat_id`, `user_id`, `message` 누락 또는 잘못된 타입 |
| `404` | `chat_not_found` | Backend가 전달한 `chat_id`에 대한 대화 컨텍스트를 사용할 수 없는 경우 |
| `503` | `recommendation_dependency_unavailable` | 추천 분기에서 AI PostgreSQL 또는 `pgvector`를 사용할 수 없는 경우 |

```json
{
  "code": 404,
  "message": "chat_not_found",
  "data": {
    "chat_id": 123
  }
}
```

#### SSE 연결 후 오류

이미 `200 OK`와 `Content-Type: text/event-stream`으로 스트림이 시작된 후에는 HTTP Status를 다시 변경할 수 없다.

따라서 스트림 처리 중 LLM 호출, 추천 검색, 상품 조회 등에 실패하면 `error` SSE 이벤트를 전송한 뒤 `done` 이벤트로 종료한다.

```text
event: error
data: {"chat_id":123,"code":"recommendation_search_failed","message":"상품 추천 처리 중 오류가 발생했습니다."}

event: done
data: {"chat_id":123}
```

주요 `error` 이벤트 코드는 다음과 같이 정의한다.

| error code | 발생 조건 |
|---|---|
| `llm_generation_failed` | 일반 대화, 추천 조건 요약 확인 또는 변경 희망 사항 질문 생성 중 OpenAI 호출 실패 |
| `recommendation_search_failed` | Query Embedding 또는 PostgreSQL `pgvector` 검색 실패 |
| `product_metadata_lookup_failed` | AI PostgreSQL에서 상품명, 이미지 URL, 상세페이지 URL, 색상 또는 `description_summary` 조회 실패 |

추천 처리 중 오류가 발생한 경우 불완전한 `products` 이벤트를 보내지 않는다.

## 찜 목록 기반 상품 추천

### Endpoint

```http
POST /api/v2/chat/wishlist-recommendation
```

### Request Body

```json
{
  "user_id": 10,
  "product_ids": [
    "0000001",
    "0000002",
    "0000003",
    "0000004",
    "0000005",
    "0000006",
    "0000007",
    "0000008",
    "0000009",
    "0000010"
  ]
}
```

### Request Schema

| 필드 | 타입 | 필수 | 제한 | 설명 |
|---|---|---:|---|---|
| `user_id` | Long | O | - | 사용자 ID |
| `product_ids` | Array<String> | O | 10개 | 최근 찜 상품 ID 목록 |

### 처리 과정

찜 목록 기반 상품 추천은 사용자의 찜 상품이 10개 이상인 경우에만 제공한다.
Backend는 사용자의 찜 목록에서 최근 상품 10개를 조회하여 AI Server에 전달한다.
찜 상품이 10개 미만인 경우에는 해당 추천 API를 호출하지 않는다.

AI Server는 전달받은 `product_ids`를 기준으로 AI PostgreSQL과 `pgvector`에서 각 상품의 색상, 카테고리, 상품 설명, embedding 정보를 조회한다.

#### 1) 최빈 색상 기반 추천

- 최근 찜 상품 중 가장 많이 등장한 색상을 계산한다.
- 해당 최빈 색상을 가진 찜 상품들을 선별한다.
- 선별된 상품들의 사전 생성 상품 설명을 조회한다.
- 여러 상품 설명에서 반복적으로 나타나는 스타일, 분위기 등의 공통 특징을 추출한다.
- 추출한 공통 특징을 embedding하여 색상 기반 대표 query vector를 생성한다.
- PostgreSQL `pgvector`에 저장된 상품 설명 embedding과 유사도 검색을 수행한다.
- 색상 기반 후보 상품을 최대 3개 선정한다.

#### 2) 최빈 카테고리 기반 추천

- 최근 찜 상품의 카테고리 중 가장 많이 등장한 카테고리를 계산한다.
- 해당 최빈 카테고리에 속하는 찜 상품들을 선별한다.
- 선별된 상품들의 사전 생성 상품 설명을 조회한다.
- 여러 상품 설명에서 반복적으로 나타나는 스타일, 분위기, 실루엣 등의 공통 특징을 추출한다.
- 추출한 공통 특징을 embedding하여 카테고리 기반 대표 query vector를 생성한다.
- PostgreSQL `pgvector`에 저장된 상품 설명 embedding과 유사도 검색을 수행한다.
- 카테고리 기반 후보 상품을 최대 3개 선정한다.

#### 3) 최종 추천 상품 선정

- 사용자가 이미 찜한 상품은 추천 결과에서 제외한다.
- 품절 상품을 추천 결과에서 제외한다.
- 최빈 색상 기반 추천과 최빈 카테고리 기반 추천 결과 사이의 중복 상품을 제거한다.
- 색상 기반 최대 3개와 카테고리 기반 최대 3개를 합쳐 최종적으로 최대 6개의 상품을 선정한다.
- 중복 제거 및 검색 결과에 따라 실제 추천 개수는 6개 미만일 수 있다.
- 최종 선정된 상품은 AI PostgreSQL에서 추천 이력이 있는 상품으로 표시한다.

#### 4) 상품별 개인화 LLM Comment 생성

찜 목록 기반 추천에서는 검색 기반 추천과 달리,
사전에 저장된 상품 설명 요약본을 그대로 `llm_comment`로 사용하지 않는다.

최종 추천 상품이 선정된 후 각 상품에 대해 다음 정보를 OpenAI에 전달한다.

- 최근 찜 상품을 분석하여 파악한 사용자 취향 정보
- 추천 상품의 이미지 특징을 기반으로 사전에 생성해 둔 상품 설명

즉 찜 목록 기반 추천의 `llm_comment`는 다음 방식으로 생성한다.

```text
사용자 취향 정보
+
추천 상품 설명
↓
OpenAI 호출
↓
개인화 llm_comment 생성
```

OpenAI는 사용자 정보와 추천 상품의 특징을 비교하여
해당 상품을 사용자에게 추천하는 이유를 자연어 문장으로 생성한다.

따라서 찜 목록 기반 추천의 `llm_comment`는 요청 시점에
LLM이 생성하는 개인화된 추천 코멘트이다.

```mermaid
flowchart LR
    A[최근 찜 상품 10개] --> B1[최빈 색상 계산]
    A --> B2[최빈 카테고리 계산]

    B1 --> C1[해당 색상 찜 상품 선별]
    C1 --> D1[선별 상품 설명 조회]
    D1 --> E1[설명 공통 특징 추출]
    E1 --> F1[공통 특징 Embedding]
    F1 --> G1[PostgreSQL pgvector 상품 설명 유사도 검색]
    G1 --> H1[색상 기반 최대 3개]

    B2 --> C2[해당 카테고리 찜 상품 선별]
    C2 --> D2[선별 상품 설명 조회]
    D2 --> E2[설명 공통 특징 추출]
    E2 --> F2[공통 특징 Embedding]
    F2 --> G2[PostgreSQL pgvector 상품 설명 유사도 검색]
    G2 --> H2[카테고리 기반 최대 3개]

    H1 --> I[기존 찜 상품 / 품절 / 중복 제거]
    H2 --> I
    I --> J[최종 최대 6개]

    J --> K[추천 상품 이미지 설명 조회]
    A --> L[사용자 취향 정보]

    K --> M[LLM]
    L --> M

    M --> N[개인화 llm_comment 생성]
```

예를 들어 사용자가 최근 미니멀한 무채색 상품과 여유로운 실루엣의 상품을 주로 찜했고, 추천된 상품의 설명이 다음과 같다고 가정한다.

```text
사용자 취향:
- 무채색 계열 상품 선호
- 미니멀한 디자인 선호
- 여유로운 실루엣의 상품을 자주 찜함

추천 상품 설명:
오프화이트 컬러의 오버핏 후드 집업으로,
여유로운 실루엣과 심플한 디자인이 특징이다.
```

OpenAI는 이를 바탕으로 다음과 같은 `llm_comment`를 생성할 수 있다.
```text
최근 찜한 상품과 비슷한 여유로운 실루엣과 미니멀한 디자인을 가진 상품입니다.
```
따라서 찜 목록 기반 추천의 `llm_comment`는 **각 사용자와 상품의 관계를 기반으로 요청 시점에 LLM이 생성하는 개인화된 추천 코멘트**이다.

최종 추천 상품이 선정되면 AI Server는 각 `product_id`를 기준으로 AI PostgreSQL에서
`product_name`, `image_url`, `detail_url`, `color`을 조회한다.
이후 개인화된 `llm_comment`와 상품 정보를 함께 Backend에 반환한다.

### Response

```json
{
  "code": 200,
  "message": "wishlist_products_recommended",
  "data": {
    "products": [
      {
        "product_id": "0000011",
        "product_name": "오버핏 후드 집업",
        "image_url": "https://example.com/products/0000011.jpg",
        "detail_url": "https://shop.example.com/products/0000011",
        "color": "IVORY",
        "llm_comment": "최근 찜한 상품과 비슷한 차분한 색감과 미니멀한 디자인을 가진 상품입니다."
      },
      {
        "product_id": "0000012",
        "product_name": "미니멀 와이드 팬츠",
        "image_url": "https://example.com/products/0000012.jpg",
        "detail_url": "https://shop.example.com/products/0000012",
        "color": "BLACK",
        "llm_comment": "최근 자주 선택한 여유로운 실루엣과 비슷해 편안한 스타일을 선호하는 취향에 잘 맞습니다."
      }
    ]
  }
}
```

### 두 추천 방식의 `llm_comment` 생성 차이 정리

| 구분 | 검색 기반 상품 추천 | 찜 목록 기반 상품 추천 |
|---|---|---|
| `llm_comment` 생성 시점 | 상품 데이터 수집·전처리 단계 | 실제 추천 API 요청 처리 단계 |
| `llm_comment` 생성 방식 | 이미지 특징 → 상품 설명 → 요약본 생성 | 사용자 취향 정보 + 추천 상품 설명 → LLM |
| OpenAI 호출 | 상품 데이터 구축 시 수행 | 추천 요청 시 수행 |
| 추천 시 추가 LLM 호출 | 없음 | 있음 |
| `llm_comment`의 성격 | 상품 자체의 특징 설명 | 사용자에게 해당 상품을 추천하는 개인화된 이유 |
| 데이터 출처 | `description_summary` | LLM 생성 Comment |
| 최종 Response 필드 | `llm_comment` | `llm_comment` |

---

### 특수 오류 처리

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `400` | `invalid_wishlist_products` | `product_ids`가 정확히 10개가 아니거나 중복/형식 검증에 실패한 경우 |
| `404` | `wishlist_product_not_found` | 전달받은 `product_id` 중 AI PostgreSQL에서 조회할 수 없는 상품이 있는 경우 |
| `422` | `recommendation_candidates_insufficient` | 유효한 후보를 생성했지만 중복 제거·품절 제외 후 추천 가능한 상품이 하나도 없는 경우 |
| `502` | `wishlist_comment_generation_failed` | 최종 추천 상품 선정 후 개인화 `llm_comment` 생성을 위한 OpenAI 호출에 실패한 경우 |

`product_ids`는 Backend가 최근 찜 상품 10개를 선별하여 전달하는 계약이므로,
10개 미만 또는 초과 요청은 `400 Bad Request`로 처리한다.

추천 후보가 1개 이상 존재하면 최대 6개보다 적더라도 정상 성공 Response로 반환한다.
후보가 0개인 경우에만 `422`로 처리한다.

```json
{
  "code": 422,
  "message": "recommendation_candidates_insufficient",
  "data": {
    "products": []
  }
}
```

## 가격 변동 알림 전송

### Endpoint

```http
POST /api/v1/internal/price-drop-alerts
```

### 호출 주체

```text
AI Server → Backend
```

이 Endpoint는 AI Server가 제공하는 API가 아니라 **Backend가 제공하고 AI Server가 호출하는 내부 API**이다.

AI Server는 가격 갱신 작업에서 AI PostgreSQL의 전체 상품을 다시 확인한다.
가격이 변경된 상품 중 **이전에 추천된 적이 있는 상품만** 추려 Backend에 전달한다.

가격이 변동된 상품이 많이 발생한 경우에는 설정된 최대 전송 개수까지만 전달하고,
해당 개수에 도달하면 이후 상품은 현재 전송 대상에서 제외한다.

### Request Body

```json
{
  "products": [
    {
      "product_id": "ABC1234",
      "product_name": "오버핏 코튼 셔츠",
      "old_price": 79000,
      "new_price": 59000,
      "image_url": "https://example.com/products/ABC1234.jpg",
      "detail_url": "https://shop.example.com/products/ABC1234"
    }
  ]
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `products` | Array<Object> | O | 추천 이력이 있는 가격 하락 상품 목록 |
| `products[].product_id` | String | O | 상품 ID |
| `products[].product_name` | String | O | 상품명 |
| `products[].old_price` | Integer | O | 가격 갱신 전 가격 |
| `products[].new_price` | Integer | O | 갱신된 현재 가격 |
| `products[].image_url` | String | O | 상품 이미지 URL |
| `products[].detail_url` | String | O | 상품 상세페이지 URL |

### 처리 과정

1. 가격 갱신 크롤링 시 AI DB의 전체 상품을 다시 확인한다.
2. 기존 가격과 새 가격을 비교하여 가격이 변동된 상품을 찾는다.
3. AI PostgreSQL에서 해당 상품의 추천 여부를 확인한다.
4. 추천 이력이 없는 상품은 Backend에 전달하지 않는다.
5. 추천 이력이 있는 가격 변동 상품만 `products` 배열에 담는다.
6. 설정된 최대 전송 개수까지만 Backend에 전달한다.
7. Backend는 전달받은 상품을 기준으로 가격 변동 알림 처리에 사용한다.

### Response

```json
{
  "code": 200,
  "message": "price_drop_alerts_received",
  "data": {
    "received_count": 1
  }
}
```

---

### 특수 오류 처리

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `400` | `invalid_request` | `products`가 비어 있거나 필수 상품 정보가 누락된 경우 |
| `500` | `internal_server_error` | Backend의 가격 변동 알림 처리 중 예상하지 못한 오류가 발생한 경우 |

```json
{
  "code": 400,
  "message": "invalid_request",
  "data": null
}
```

```json
{
  "code": 500,
  "message": "internal_server_error",
  "data": null
}
```

---

## 사용자 전신 이미지 검증

### Endpoint

```http
POST /api/v1/validation/body-image
```

### Content-Type

```http
multipart/form-data
```

### Request

```text
user_id: 10
image: <original image Blob / binary>
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `user_id` | Long | O | 사용자 ID |
| `image` | File(Blob) | O | 사용자가 업로드한 원본 전신 이미지 |

### 검증 기준

| 번호 | 검증 항목 |
|---|---|
| 1 | 전신이 이미지에 충분히 포함되어 있는가 |
| 2 | 팔과 다리가 식별 가능한가 |
| 3 | 이미지에 사람이 한 명만 존재하는가 |

검증 성공 시 사용자 전신 이미지의 배경을 제거한다.
배경이 제거된 이미지는 투명 배경을 유지할 수 있도록 PNG 형식으로 변환하며,
PNG 이미지 binary(Blob)를 Backend에 반환한다.

### 성공 Response

```http
200 OK
Content-Type: image/png

Body: <background-removed PNG binary>
```

### 검증 실패 Response

```json
{
  "code": 422,
  "message": "body_image_validation_failed",
  "data": {
    "pass": false,
    "reason": "전신이 이미지에 충분히 포함되지 않았습니다."
  }
}
```

---

### 특수 오류 처리

전신 이미지 API는 **Request 형식 오류**와 **이미지 내용 검증 실패**를 구분한다.

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `400` | `invalid_image_request` | 이미지 파일 누락, 지원하지 않는 파일 형식, 이미지 디코딩 실패 |
| `413` | `image_too_large` | 허용한 최대 업로드 크기를 초과한 경우 |
| `422` | `body_image_validation_failed` | 파일 자체는 정상이나 전신 이미지 검증 기준을 통과하지 못한 경우 |
| `500` | `image_processing_failed` | 검증 성공 후 배경 제거 또는 PNG 변환 처리 실패 |

`422`는 서버 오류가 아니라 사용자가 다른 이미지를 다시 업로드해야 하는 검증 실패이다.

```json
{
  "code": 422,
  "message": "body_image_validation_failed",
  "data": {
    "pass": false,
    "reason": "전신이 이미지에 충분히 포함되지 않았습니다."
  }
}
```

배경 제거 과정 자체에서 실패한 경우에는 다음처럼 처리한다.

```json
{
  "code": 500,
  "message": "image_processing_failed",
  "data": null
}
```

## V1 동기 가상 피팅 요청

### Endpoint

```http
POST /api/v1/sync-fitting
```

### Request Body

```json
{
  "user_image_url": "https://example.com/users/15/body-no-bg.png",
  "products": [
    {
      "product_id": "1234333",
      "main_category": "TOP"
    },
    {
      "product_id": "5678111",
      "main_category": "BOTTOM"
    }
  ]
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `user_image_url` | String | O | 검증 및 저장이 완료된 사용자 전신 이미지 URL |
| `products` | Array<Object> | O | 가상피팅 대상 상품. 최소 1개 |
| `products[].product_id` | String | O | 상품 ID |
| `products[].main_category` | String | O | `TOP` 또는 `BOTTOM` |

상의 또는 하의 중 최소 하나의 상품이 존재해야 한다.

`main_category`는 AI Server 내부에서 상의/하의를 구분하기 위한 metadata이며, AI Server는 `product_id`로 AI PostgreSQL에서 실제 상품 이미지 URL을 조회한다.

### 처리 과정

1. `product_id`를 기준으로 AI PostgreSQL에서 가상피팅 대상 상품의 이미지 URL을 조회한다.
2. `main_category`를 이용하여 상의와 하의를 구분한다.
3. 사용자 전신 이미지와 상품 이미지를 이용해 Runware 플랫폼에서 제공하는 Pruna API 가상피팅 작업을 요청한다.
4. 설정된 최대 대기시간 동안 추론 결과를 기다린다.
5. 가상피팅이 완료되면 최종 결과 이미지를 OpenAI 입력으로 사용하여 `llm_title`, `llm_comment`를 생성한다.
6. `result_image_url`, `llm_title`, `llm_comment`를 동일한 HTTP Response로 반환한다.

### Response

```json
{
  "code": 200,
  "message": "fitting_succeeded",
  "data": {
    "result_image_url": "https://im.runware.ai/image/.../result.jpg",
    "llm_title": "차분한 미니멀 데이트룩",
    "llm_comment": "깔끔한 실루엣과 차분한 색감이 자연스럽게 어우러지는 코디입니다."
  }
}
```
---

### 특수 오류 처리

V1은 Pruna API 동기 호출 결과를 동일 HTTP 요청에서 기다리므로
외부 모델 실패와 timeout을 HTTP Response로 직접 반환한다.

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `404` | `product_not_found` | 요청한 `product_id`를 AI PostgreSQL에서 찾을 수 없는 경우 |
| `422` | `invalid_fitting_combination` | 가상피팅에 사용할 수 없는 상품 조합 또는 category 조건인 경우 |
| `502` | `fitting_model_failed` | Pruna API 동기 요청이 실패하거나 유효한 결과 이미지를 반환하지 못한 경우 |
| `504` | `fitting_timeout` | 설정한 최대 대기시간 내 Pruna API 결과를 받지 못한 경우 |
| `500` | `fitting_postprocess_failed` | 결과 이미지는 생성됐지만 OpenAI 기반 제목/코멘트 생성 등 후처리에 실패한 경우 |

```json
{
  "code": 504,
  "message": "fitting_timeout",
  "data": null
}
```

## V2 비동기 가상 피팅 요청

### Endpoint

```http
POST /api/v2/async-fitting
```

### Request Body

```json
{
  "fitting_id": "fit_12345",
  "user_image_url": "https://example.com/users/15/body-no-bg.png",
  "products": [
    {
      "product_id": "1234333",
      "main_category": "TOP"
    },
    {
      "product_id": "5678111",
      "main_category": "BOTTOM"
    }
  ]
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `fitting_id` | String | O | Backend가 생성한 가상피팅 작업 ID |
| `user_image_url` | String | O | 검증 및 저장된 사용자 전신 이미지 URL |
| `products` | Array<Object> | O | 피팅 대상 상품, 최소 1개 |
| `products[].product_id` | String | O | 상품 ID |
| `products[].main_category` | String | O | `TOP` 또는 `BOTTOM` |

### 처리 과정

1. `product_id`를 기준으로 AI PostgreSQL에서 가상피팅 대상 상품의 이미지 URL을 조회한다.
2. AI Server가 UUID v4 형식의 `taskUUID`를 생성한다.
3. `taskUUID`와 Backend에서 전달받은 `fitting_id`를 내부적으로 매핑한다.
4. Runware 플랫폼에서 제공하는 Pruna API 요청에 `taskUUID`와 AI Server의 `webhookURL`을 포함하여 비동기 가상피팅 작업을 요청한다.
5. 최종 결과를 기다리지 않고 `202 Accepted`를 Backend에 반환한다.
6. Runware 플랫폼 Webhook을 통해 해당 `taskUUID`의 결과를 수신한다.
7. Pruna API 비동기 처리가 성공하면 해당 가상피팅 완료 이미지를 최종 결과 이미지로 사용한다.
8. Pruna API 비동기 처리가 실패하면 **Pruna API 동기 방식으로 fallback하여 다시 가상피팅을 수행한다.**
9. fallback 결과가 성공하면 해당 가상피팅 완료 이미지를 최종 결과 이미지로 사용한다.
10. 최종 가상피팅 완료 이미지를 OpenAI 입력으로 사용하여 `llm_title`, `llm_comment`를 생성한다.
11. 최종 처리 결과는 Backend에 전달한다.

### Response

```json
{
  "code": 202,
  "message": "fitting_request_accepted",
  "data": {
    "fitting_id": "fit_12345",
    "status": "PROCESSING"
  }
}
```

---

### 특수 오류 처리

V2는 최초 요청 접수 단계와 비동기 실행 단계의 오류를 구분한다.

#### 1) `202 Accepted` 반환 전 오류

Pruna API 비동기 작업 자체를 등록하지 못한 경우에는 작업이 시작되지 않은 것이므로 HTTP 오류를 반환한다.

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `404` | `product_not_found` | 요청한 상품을 AI PostgreSQL에서 조회할 수 없는 경우 |
| `502` | `async_fitting_submit_failed` | Pruna API 비동기 작업 생성 요청 자체가 실패한 경우 |
| `500` | `fitting_task_mapping_failed` | `fitting_id`와 `taskUUID` 매핑 저장에 실패한 경우 |

#### 2) `202 Accepted` 반환 후 오류

`202 Accepted`를 반환한 뒤 발생한 Pruna API 비동기 실패는 기존 HTTP 요청의 오류 Status로 변경하지 않는다.

- Pruna API 비동기 실패 → Pruna API 동기 fallback 실행
- Pruna API 동기 fallback 성공 → 정상 최종 결과 전달
- Pruna API 동기 fallback까지 실패 → 해당 `fitting_id`의 최종 상태를 `FAILED`로 처리하여 Backend에 전달

최종 실패 시 내부 오류 코드는 다음과 같이 구분한다.

| failure_code | 의미 |
|---|---|
| `PRUNA_ASYNC_FAILED` | Pruna API 비동기 작업 실패 |
| `PRUNA_SYNC_FALLBACK_FAILED` | V2 Pruna API 동기 fallback까지 실패 |
| `FITTING_POSTPROCESS_FAILED` | 최종 이미지 생성 이후 후처리 실패 |

Backend에는 Pruna API 원본 오류 메시지를 그대로 노출하지 않고 서비스에서 관리하는 `failure_code`, `failure_reason`으로 변환하여 전달한다.

## V3 비동기 가상 피팅 요청

### Endpoint

```http
POST /api/v3/async-fitting
```

### Request Body

```json
{
  "fitting_id": "fit_12345",
  "user_image_url": "https://example.com/users/15/body-no-bg.png",
  "products": [
    {
      "product_id": "1234333",
      "main_category": "TOP"
    },
    {
      "product_id": "5678111",
      "main_category": "BOTTOM"
    }
  ]
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `fitting_id` | String | O | Backend가 생성한 가상피팅 작업 ID |
| `user_image_url` | String | O | 검증 및 저장된 사용자 전신 이미지 URL |
| `products` | Array<Object> | O | 피팅 대상 상품, 최소 1개 |
| `products[].product_id` | String | O | 상품 ID |
| `products[].main_category` | String | O | `TOP` 또는 `BOTTOM` |

### 처리 과정

1. `product_id`를 기준으로 AI PostgreSQL에서 가상피팅 대상 상품의 이미지 URL을 조회한다.
2. AI Server가 UUID v4 형식의 `taskUUID`를 생성한다.
3. `taskUUID`와 Backend에서 전달받은 `fitting_id`를 내부적으로 매핑한다.
4. Runware 플랫폼에서 제공하는 Pruna API에 비동기 가상피팅 작업을 요청하고 `202 Accepted`를 Backend에 반환한다.
5. Runware 플랫폼 Webhook을 통해 해당 `taskUUID`의 결과를 수신한다.
6. Pruna API 비동기 처리가 성공하면 해당 가상피팅 완료 이미지를 최종 결과 이미지로 사용한다.
7. Pruna API 비동기 처리가 실패하면 **AI Server 내부의 Local IDM-VTON 모델로 fallback**하여 가상피팅을 다시 수행한다.
8. fallback 결과가 성공하면 해당 가상피팅 완료 이미지를 최종 결과 이미지로 사용한다.
9. 최종 가상피팅 완료 이미지를 OpenAI 입력으로 사용하여 `llm_title`, `llm_comment`를 생성한다.
10. 최종 처리 결과는 Backend에 전달한다.

### Response

```json
{
  "code": 202,
  "message": "fitting_request_accepted",
  "data": {
    "fitting_id": "fit_12345",
    "status": "PROCESSING"
  }
}
```

---

### 특수 오류 처리

V3 역시 최초 요청 접수 단계와 비동기 실행 단계의 오류를 구분한다.

#### 1) `202 Accepted` 반환 전 오류

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `404` | `product_not_found` | 요청한 상품을 AI PostgreSQL에서 조회할 수 없는 경우 |
| `502` | `async_fitting_submit_failed` | Pruna API 비동기 작업 생성 요청 자체가 실패한 경우 |
| `500` | `fitting_task_mapping_failed` | `fitting_id`와 `taskUUID` 매핑 저장에 실패한 경우 |

#### 2) `202 Accepted` 반환 후 오류

- Pruna API 비동기 실패 → Local IDM-VTON fallback 실행
- Local IDM-VTON fallback 성공 → 정상 최종 결과 전달
- Local IDM-VTON 실행까지 실패 → 해당 `fitting_id`의 최종 상태를 `FAILED`로 처리하여 Backend에 전달

최종 실패 시 내부 오류 코드는 다음과 같이 구분한다.

| failure_code | 의미 |
|---|---|
| `PRUNA_ASYNC_FAILED` | Pruna API 비동기 작업 실패 |
| `LOCAL_FITTING_FALLBACK_FAILED` | IDM-VTON fallback 실패 |
| `LOCAL_FITTING_UNAVAILABLE` | 로컬 모델 또는 GPU 자원을 사용할 수 없음 |
| `FITTING_POSTPROCESS_FAILED` | 결과 생성 이후 후처리 실패 |

Local IDM-VTON 실패의 내부 stack trace나 GPU 오류 메시지는 Backend에 그대로 노출하지 않는다.

## Pruna API 가상피팅 결과 Webhook 수신

### Endpoint

```http
POST /api/v2/webhooks/runware
```

### 호출 주체

```text
Runware 플랫폼 → AI Server
```

Pruna API 비동기 요청 시 AI Server가 `webhookURL`을 설정한다.
작업이 완료되면 Runware 플랫폼이 해당 URL로 작업 결과를 HTTP POST로 전달한다.

Runware 플랫폼의 Pruna API 결과에는 요청에 포함된 `taskUUID`가 반환되므로,
AI Server는 이를 이용해 내부 `fitting_id`를 조회한다.

### Webhook Body

성공한 이미지 작업의 Webhook은 다음과 같은 주요 값을 포함할 수 있다.

```json
{
  "data": [
    {
      "taskType": "imageInference",
      "taskUUID": "a770f077-f413-47de-9dac-be0b26a35da6",
      "imageUUID": "550e8400-e29b-41d4-a716-446655440000",
      "imageURL": "https://im.runware.ai/image/.../result.jpg",
      "model": "<runware-model-id>",
      "createdAt": "2026-09-09T00:30:00Z"
    }
  ]
}
```

실제 응답에는 Pruna API 요청 옵션에 따라 추가 필드가 포함될 수 있다.

### 주요 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `taskUUID` | String(UUID v4) | 요청/응답을 연결하는 Pruna API 작업 식별자 |
| `imageUUID` | String | 생성된 이미지 식별자 |
| `imageURL` | String | 성공 시 생성된 결과 이미지 URL |
| `model` | String | Pruna API 작업에 사용된 모델 식별자 |

### 성공 처리

1. Webhook `data` 배열의 `taskUUID`로 내부 매핑 정보를 조회한다.
2. 연결된 `fitting_id`를 확인한다.
3. `imageURL`에서 최종 가상피팅 완료 이미지 URL을 가져온다.
4. 해당 완료 이미지를 OpenAI 입력으로 사용하여 `llm_title`, `llm_comment`를 생성한다.
5. `fitting_id`, `status`, `result_image_url`, `llm_title`, `llm_comment`를 Backend의 `/api/v2/fittings/result`로 전달한다.

### 실패 처리

Pruna API 오류 응답은 `errors` 배열에 오류 정보를 포함할 수 있으며,
오류 항목에는 `code`, `message`, `taskUUID` 등이 포함될 수 있다.

AI Server는 Pruna API의 원본 오류를 Backend에 그대로 노출하지 않고
서비스 내부 오류 체계의 `failure_code`, `failure_reason`으로 변환한다.

### 중복 Webhook 처리

Runware 플랫폼 Webhook은 네트워크 재시도 등으로 동일 작업에 대해 중복 전달될 수 있다.

동일한 `taskUUID`가 이미 완료 처리되었다면
가상피팅 후처리와 Backend 결과 전달을 다시 실행하지 않는다.

즉 같은 Webhook이 여러 번 들어와도 실제 가상피팅 결과 저장이나 후처리는 한 번만 수행하고,
이미 처리된 요청에는 중복 작업 없이 정상 수신 응답만 반환한다.

### Response

Runware 플랫폼 Webhook Endpoint는 빠르게 `2xx` 응답을 반환하여 수신을 확인한다.

```json
{
  "code": 200,
  "message": "webhook_received",
  "data": {
    "taskUUID": "a770f077-f413-47de-9dac-be0b26a35da6"
  }
}
```

---

### 특수 오류 처리

Webhook Endpoint는 Runware 플랫폼이 호출하는 외부 수신 Endpoint이므로 Backend → AI API와 오류 처리 목적이 다르다.

| HTTP Status | message | 발생 조건 |
|---:|---|---|
| `400` | `invalid_webhook_payload` | `taskUUID`가 없거나 Webhook Body 구조를 해석할 수 없는 경우 |
| `401` | `invalid_webhook_source` | Webhook 출처 검증에 실패한 경우 |
| `404` | `fitting_task_not_found` | 전달된 `taskUUID`에 대응하는 내부 작업을 찾을 수 없는 경우 |
| `200` | `webhook_received` | 신규 Webhook 정상 수신 또는 이미 처리된 동일 `taskUUID`의 중복 Webhook 수신 |

중복 Webhook은 오류로 처리하지 않는다.

이미 완료된 `taskUUID`의 Webhook이 다시 도착하면 가상피팅 후처리와 Backend 결과 전달은 다시 실행하지 않고,
Runware 플랫폼이 불필요하게 재전송하지 않도록 `200 OK`를 반환한다.

```json
{
  "code": 200,
  "message": "webhook_received",
  "data": {
    "taskUUID": "a770f077-f413-47de-9dac-be0b26a35da6"
  }
}
```

Webhook 처리 중 fallback 또는 후처리에서 문제가 발생하더라도,
Webhook 수신 자체와 비동기 작업의 최종 성공/실패 상태는 구분해서 관리한다.
Runware 플랫폼에 대한 Webhook 수신 Response와 Backend에 전달되는 가상피팅 최종 상태를 같은 오류로 취급하지 않는다.

# 8. 가상피팅 상세 흐름

가상피팅 API는 처리 전략에 따라 V1, V2, V3으로 구분한다.

| 구분 | V1 | V2 | V3 |
|---|---|---|---|
| Endpoint | `/api/v1/sync-fitting` | `/api/v2/async-fitting` | `/api/v3/async-fitting` |
| 기본 처리 | Pruna API 동기 | Pruna API 비동기 | Pruna API 비동기 |
| 최초 응답 | 최종 결과 | `202 Accepted` | `202 Accepted` |
| `fitting_id` | 사용하지 않음 | Backend에서 생성 | Backend에서 생성 |
| `taskUUID` | 필수 아님 | Pruna API 비동기 작업 추적에 사용 | Pruna API 비동기 작업 추적에 사용 |
| Runware 플랫폼 Webhook | 사용하지 않음 | 사용 | 사용 |
| fallback | 없음 | Pruna API 동기 | Local IDM-VTON |
| 결과 전달 | 최초 HTTP Response | 비동기 처리 완료 후 Backend 전달 | 비동기 처리 완료 후 Backend 전달 |
| 목적 | 단순한 동기 처리 | Pruna API 내 fallback으로 안정성 확보 | 외부 서비스 장애 시 로컬 모델로 복구 가능 |

### V1: Pruna API 동기

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant PRUNA as Pruna API

    BE->>AI: POST /api/v1/sync-fitting
    AI->>AI: 상품 이미지 URL 조회
    AI->>PRUNA: Pruna API 동기 가상피팅 요청
    PRUNA-->>AI: 가상피팅 결과
    AI->>AI: 완료 이미지 기반 OpenAI llm_title / llm_comment 생성
    AI-->>BE: 최종 결과 반환
```

V1은 Pruna API 동기 방식만 사용한다.
Pruna API 처리 결과가 완료될 때까지 HTTP 요청 연결을 유지하고,
성공 시 가상피팅 완료 이미지를 기반으로 OpenAI 기반 제목/코멘트를 생성하고 동일한 Response로 반환한다.

### V2: Pruna API 비동기 + fallback Pruna API 동기

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant PRUNA as Pruna API

    BE->>BE: fitting_id 생성
    BE->>AI: POST /api/v2/async-fitting

    AI->>AI: taskUUID 생성 및 fitting_id 매핑
    AI->>PRUNA: Pruna API 비동기 요청 + taskUUID + webhookURL
    AI-->>BE: 202 Accepted

    PRUNA->>AI: Webhook 결과

    alt Pruna API 비동기 성공
        AI->>AI: 결과 후처리
    else Pruna API 비동기 실패
        AI->>PRUNA: Pruna API 동기 fallback 요청
        PRUNA-->>AI: fallback 결과
    end

    AI->>AI: 완료 이미지 기반 OpenAI llm_title / llm_comment 생성
    AI->>BE: 최종 결과 전달
```

V2에서는 먼저 Pruna API 비동기 방식을 사용한다.

Pruna API 비동기 처리에 실패하면 AI Server가 내부적으로 Pruna API 동기 방식으로 다시 요청한다.
Backend는 fallback 여부를 판단하거나 별도의 API를 호출하지 않는다.

### V3: Pruna API 비동기 + fallback Local IDM-VTON

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant PRUNA as Pruna API
    participant LOCAL as Local IDM-VTON

    BE->>BE: fitting_id 생성
    BE->>AI: POST /api/v3/async-fitting

    AI->>AI: taskUUID 생성 및 fitting_id 매핑
    AI->>PRUNA: Pruna API 비동기 요청 + taskUUID + webhookURL
    AI-->>BE: 202 Accepted

    PRUNA->>AI: Webhook 결과

    alt Pruna API 비동기 성공
        AI->>AI: 결과 후처리
    else Pruna API 비동기 실패
        AI->>LOCAL: IDM-VTON fallback 실행
        LOCAL-->>AI: fallback 결과
    end

    AI->>AI: 완료 이미지 기반 OpenAI llm_title / llm_comment 생성
    AI->>BE: 최종 결과 전달
```

V3에서도 기본적으로 Pruna API 비동기 방식을 사용한다.

차이점은 Pruna API 비동기 처리 실패 시 Runware 플랫폼의 Pruna API를 다시 호출하지 않고,
AI Server 내부에서 운영하는 **IDM-VTON 로컬 가상피팅 모델**로 fallback한다는 점이다.

이를 통해 외부 가상피팅 서비스 장애 상황에서도 로컬 모델을 이용해 결과 생성을 계속 시도할 수 있다.

---

# 9. 인증 및 권한 관리

AI Server는 사용자가 직접 호출하지 않고 Backend를 통해 호출하는 내부 API 구조를 사용한다.

| 호출 방향 | 인증/보안 고려사항 |
|---|---|
| Frontend → Backend | 기존 서비스 사용자 인증 사용 |
| Backend → AI | 내부 API Key 또는 Bearer Token 적용 |
| Runware 플랫폼 → AI Webhook | Pruna API Webhook 요청의 출처 검증 |
| AI → Backend 결과 전달 / 가격 하락 알림 전송 | 내부 API Key 또는 서버 간 인증 적용 |

사용자의 로그인 상태와 `user_id`, `chat_id`, `fitting_id`에 대한
소유권 검증은 Backend에서 수행한다.

AI Server는 Request Body의 `user_id` 값만으로 사용자를 인증하지 않으며,
신뢰할 수 있는 Backend에서 전달된 요청만 처리하도록 구성한다.

---

# 10. API 호출 및 테스트

현재 AI Server 구현 전 단계이므로 실제 API 호출 테스트는 수행하지 않았다.

아래 Request/Response는 API 설계 명세를 기준으로 작성한 호출 예시이며,
실제 서버 구현 완료 후 동일한 요청으로 API 테스트를 수행하고 실제 결과로 갱신할 예정이다.

## 테스트 진행 상태

| API | 구현 상태 | 호출 테스트 | 비고 |
|---|---|---|---|
| 대화 및 상품 추천 스트리밍 | 구현 예정 | 미실행 | token/products/done SSE 이벤트 및 추천 분기 검증 예정 |
| 찜 목록 기반 상품 추천 | 구현 예정 | 미실행 | 최대 6개 추천, 상품 상세 정보 및 개인화 LLM comment 반환 검증 예정 |
| 가격 변동 알림 전송 | 구현 예정 | 미실행 | 전체 상품 가격 갱신 후 추천 이력 있는 가격 변동 상품 선별 및 최대 전송 개수 검증 예정 |
| 사용자 전신 이미지 검증 | 구현 예정 | 미실행 | 검증 및 배경 제거 PNG 반환 확인 예정 |
| 동기 가상피팅 | 구현 예정 | 미실행 | Pruna API 연동 후 테스트 예정 |
| V2 비동기 가상피팅 | 구현 예정 | 미실행 | Pruna API 비동기 + Pruna API 동기 fallback 테스트 예정 |
| V3 비동기 가상피팅 | 구현 예정 | 미실행 | Pruna API 비동기 + Local IDM-VTON fallback 테스트 예정 |

---

# 11. 설계 효과

본 AI API를 통해 기존 서비스 구조에 다음 기능이 추가되거나 강화된다.

| 기능 | AI API의 역할 |
|---|---|
| 대화형 패션 추천 | 모든 채팅 입력을 하나의 SSE Endpoint로 받고 LangGraph State를 기반으로 대화·조건 요약 확인·상품 추천을 판단 |
| 검색 정확도 향상 | LLM 조건 추출 + PostgreSQL `pgvector` 유사도 검색 + metadata 필터링 |
| 개인화 추천 | 최근 찜 상품의 색상/카테고리 성향을 추천에 반영하고 상품 상세 정보와 LLM Comment를 함께 반환 |
| 가격 하락 알림 | 전체 상품 가격을 갱신하고 추천 이력이 있는 가격 변동 상품만 Backend에 전달 |
| 가상피팅 입력 품질 향상 | 사용자 이미지 사전 검증 및 전처리 |
| 실시간 가상피팅 | V1 Pruna API 동기 방식으로 즉시 결과 제공 |
| 비동기 처리 안정성 | V2/V3에서 Pruna API 비동기 작업과 Webhook 구조 적용 |
| fallback 전략 | V2는 Pruna API 동기, V3는 Local IDM-VTON으로 실패 대응 |
| 서비스 상태 일관성 | Backend의 `fitting_id`를 기준으로 가상피팅 작업 상태 관리 |
| 외부 모델 추상화 | Runware 플랫폼의 Pruna API `taskUUID`와 fallback 전략을 AI Server에서 관리 |
| 사용자 경험 강화 | 가상피팅 완료 이미지를 기반으로 생성한 OpenAI 기반 코디 제목/설명을 함께 제공 |
