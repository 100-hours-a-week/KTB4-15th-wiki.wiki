# AI 설계 1단계 - 모델 API 설계

## [API 명세서](https://docs.google.com/spreadsheets/d/1YdbOJV-dArVgpkopkFan-Zb9h85m2N2_MvXofYRC5Wg/edit?gid=2042086698#gid=2042086698)

## 설계 과제

팀의 서비스 요구사항에 맞는 머신러닝 모델 API를 설계하고 구현한다.

RESTful API를 이용하여 모델 예측 기능을 호출하기 위한 엔드포인트를 정의하고, 각 API의 입력 데이터 형식과 출력 결과 구조를 명확히 문서화한다. 또한 잘못된 입력, 외부 모델 호출 실패, 비동기 처리 실패 등에 대한 오류 처리 방안을 정의하고, Backend와 AI Server 사이의 인증 및 접근 제어 방안도 고려한다.

AI Server 담당 기능 : 

- LLM 기반 대화 및 사용자 요구 조건 해석
- LangGraph State 기반 대화 문맥 유지
- Vector DB 기반 상품 유사도 검색
- AI 전용 상품 RDB 기반 상품 metadata 필터링
- 사용자 전신 이미지 검증 및 전처리
- Replicate `prunaai/p-image-try-on` 기반 가상피팅
- 동기/비동기 가상피팅 처리
- 비동기 결과 수신 후 Backend로 결과 전달
- 가상피팅 결과에 대한 LLM 제목 및 코멘트 생성

---

## AI Server의 서비스 내 역할

### 전체 서비스 연동 구조

```mermaid
flowchart LR
    FE[Frontend]
    BE[Backend]
    BDB[(Backend DB)]

    AI[AI Server]
    AIDB[(AI Product RDB)]
    VDB[(Vector DB)]
    LLM[LLM]

    REP[Replicate]

    FE -->|사용자 요청| BE
    BE -->|서비스 데이터 조회/저장| BDB
    BE -->|AI API 호출| AI

    AI -->|LLM 요청| LLM
    AI -->|상품 정보 조회| AIDB
    AI -->|유사도 검색| VDB

    AI -->|가상피팅 요청 V1 / V2| REP
    REP -->|V1 결과 또는 V2 Webhook| AI

    AI -->|V1 응답 또는 V2 Callback| BE
    BE -->|결과 저장| BDB

    BE -->|응답 / 상태 반환| FE
```

AI Server는 Frontend에서 직접 호출되지 않고 Backend를 통해 호출된다.

Backend는 사용자, 채팅방, 찜 목록, 가상피팅 작업 상태 등 서비스의 핵심 데이터를 관리하며,
AI Server는 Backend에서 전달받은 요청을 기반으로 AI 기능을 수행한다.

AI Server는 기능에 따라 LLM, AI Product RDB, Vector DB, Replicate를 사용한다.

- LLM : 사용자 요청 해석, 대화 응답 생성, 가상피팅 결과 코멘트 생성
- AI Product RDB : 상품 metadata 및 AI 처리에 필요한 상품 정보 조회
- Vector DB : 상품 설명 embedding 기반 유사도 검색
- Replicate : 가상피팅 모델 추론

가상피팅은 처리 방식에 따라 V1 동기 방식과 V2 비동기 방식으로 구분한다.

- V1에서는 AI Server가 Replicate의 가상피팅 결과를 기다린 후
  동일한 HTTP Response를 통해 Backend에 최종 결과를 반환한다.
- V2에서는 AI Server가 작업 접수 후 `202 Accepted`를 먼저 반환하고,
  Replicate Webhook을 통해 최종 결과를 수신한 뒤 Backend에 Callback으로 전달한다.

각 방식의 세부 처리 흐름은 아래의 `가상피팅 처리 흐름`에서 별도로 설명한다.

---

## 상품 데이터 분리 및 동기화 구조

```mermaid
sequenceDiagram
    participant AIDB as AI Product RDB
    participant AI as AI Server
    participant BE as Backend
    participant BDB as Backend DB

    Note over AIDB,AI: AI 검색/추천용 상품 정보 관리

    AIDB->>AI: 가격 / 품절 상태 등 상품 정보 변경 확인

    AI->>BE: 상품 동기화 API 호출
    Note over AI,BE: product_id + 변경된 상품 정보

    BE->>BDB: 해당 상품 정보 갱신
    BDB-->>BE: 저장 완료

    BE-->>AI: 동기화 처리 결과 반환
```

AI Server와 Backend는 각각 별도의 상품 DB를 사용한다.

두 서버는 담당하는 역할이 다르기 때문에 하나의 상품 DB 스키마를 공유하지 않고,
각 서버의 목적에 맞는 데이터 구조를 독립적으로 관리한다.

- AI Product RDB : 추천, 검색, 가상피팅 등 AI 기능에 필요한 상품 정보를 관리한다.
예를 들어 상품 설명, 설명 요약본, 색상, 카테고리, 이미지 URL,
가격, 품절 상태 등 AI 처리에 필요한 정보를 저장한다.

- Backend DB : Frontend에 실제로 제공되는 상품 정보와
서비스에서 사용하는 상품 데이터를 관리한다.

두 서버는 서로의 DB에 직접 접근하지 않는다.
이를 통해 AI Server가 Backend DB 스키마에 의존하거나,
Backend가 AI Product RDB 구조에 의존하는 문제를 줄인다.

가격이나 품절 상태처럼 양쪽에서 공통으로 사용하는 상품 정보가 변경되면,
AI Server는 Backend의 상품 동기화 API를 호출하여 변경 내용을 전달한다.

Backend는 전달받은 `product_id`를 기준으로 Backend DB의 상품 정보를 갱신한다.

---

## 주요 식별자 설계

| 필드 | 타입 | 의미 | 관리 주체 |
|---|---|---|---|
| `user_id` | Long | 서비스 사용자 식별자 | Backend |
| `chat_id` | Long | 하나의 채팅방/대화 세션 식별자 | Backend |
| `product_id` | String | 상품 식별자 | Backend / AI 상품 DB 동기화 |
| `fitting_id` | String | 서비스 내부 가상피팅 작업 식별자 | Backend |
| `prediction_id` | String | Replicate Prediction 식별자 | AI Server 내부 |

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

### `fitting_id` / `prediction_id`

비동기 가상피팅에서 Backend는 `fitting_id`를 생성하고 AI Server에 전달한다.

AI Server는 Replicate Prediction 생성 후 반환된 `prediction_id`와 `fitting_id`를 내부적으로 매핑한다.

```text
fitting_id = fit_12345
prediction_id = pred_abc123
```

Replicate Webhook에는 `prediction_id`가 전달되므로 AI Server는 이를 통해 `fitting_id`를 찾는다.

```text
Replicate prediction_id
        ↓
AI Server 내부 매핑 조회
        ↓
Backend fitting_id
```

---

## 엔드포인트 목록

| 구분 | Method | Endpoint | 호출 방향 | 기능 |
|---|---|---|---|---|
| LLM 응답 스트리밍 | POST | `/api/v1/chat/stream` | Backend → AI | 채팅 문맥 기반 LLM 응답을 SSE로 스트리밍 |
| 검색 기반 상품 추천 | POST | `/api/v1/chat/recommendation` | Backend → AI | 대화 조건을 기반으로 상품 최대 3개 추천 |
| 찜 목록 기반 상품 추천 | POST | `/api/v2/chat/wishlist-recommendation` | Backend → AI | 최근 찜 상품을 기반으로 최대 6개 추천 |
| 사용자 전신 이미지 검증 | POST | `/api/v1/validation/body-image` | Backend → AI | 전신 이미지 적합성 검증 및 전처리 |
| 동기 가상 피팅 | POST | `/api/v1/sync-fitting` | Backend → AI | 가상피팅 완료 후 결과를 즉시 반환 |
| 비동기 가상 피팅 | POST | `/api/v2/async-fitting` | Backend → AI | 작업 접수 후 202 반환, 결과는 Callback 처리 |
| Replicate Webhook 수신 | POST | `/api/v2/webhooks/replicate` | Replicate → AI | Replicate 비동기 Prediction 최종 결과 수신 |

---

## API 상세 명세

### 1. LLM 응답 스트리밍 제공

### Endpoint

```http
POST /api/v1/chat/stream
```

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

### 처리 과정

1. `chat_id` 기준으로 LangGraph State를 조회하거나 생성한다.
2. 기존 State가 존재하면 이전 대화와 누적된 사용자 조건을 함께 사용한다.
3. 현재 `message`를 LangGraph에 전달한다.
4. LLM 응답을 생성한다.
5. 생성된 토큰을 SSE 방식으로 Backend에 스트리밍한다.

### Response

```http
200 OK
Content-Type: text/event-stream
```

```text
event: token
data: {"chat_id":123,"content":"여름"}

event: token
data: {"chat_id":123,"content":" 소개팅에는"}

event: done
data: {"chat_id":123}
```

### 오류 응답 예시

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

### 2. 검색 기반 상품 추천

### Endpoint

```http
POST /api/v1/chat/recommendation
```

### Request Body

```json
{
  "chat_id": 123,
  "user_id": 10,
  "query": "응"
}
```

### Request Schema

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `chat_id` | Long | O | 추천 조건이 누적된 채팅방 ID |
| `user_id` | Long | O | 사용자 ID |
| `query` | String | O | 현재 사용자 입력 |

### 처리 과정

1. `chat_id`를 기준으로 LangGraph State에 누적된 대화 조건을 조회한다.
2. 기존 대화 State와 현재 `query`를 결합하여 사용자의 상품 검색 조건을 생성한다.
3. 생성된 검색 조건을 embedding하여 query vector를 생성한다.
4. Vector DB에 저장된 상품 설명 embedding과 유사도 검색을 수행한다.
5. AI 상품 RDB의 metadata를 이용하여 카테고리, 색상, 가격, 품절 여부 등의 조건을 필터링한다.
6. 검색 결과와 필터링 조건을 기반으로 최종 추천 상품을 최대 3개 선정한다.
7. 선정된 각 상품의 `product_id`를 기준으로 AI 상품 RDB에 미리 저장되어 있는 상품 설명 요약본(`description_summary`)을 조회한다.
8. 조회한 `description_summary`를 해당 상품의 추천 이유(`reason`)로 사용하여 Backend에 반환한다.

### 상품 설명 및 추천 이유 생성 방식

검색 기반 상품 추천의 `reason`은 추천 요청 시점에 LLM이 새롭게 생성하지 않는다.

상품 데이터 수집 및 전처리 단계에서 다음 과정을 통해 상품 설명과 요약본을 미리 생성하여 저장한다.

```mermaid
flowchart LR
    A[상품 이미지 수집] --> B[이미지 특징 추출]
    B --> C[상품 설명 생성]
    C --> D[상품 설명 요약본 생성]
    D --> E[(AI 상품 RDB 저장)]
    C --> F[Embedding 생성]
    F --> G[(Vector DB 저장)]
```

예를 들어 하나의 상품에 대해 다음과 같은 데이터가 사전에 생성될 수 있다.

```text
상품 설명:
블랙 컬러의 오버핏 셔츠로 드롭 숄더 디자인과 여유로운 실루엣이 특징이며,
전체적으로 미니멀하고 차분한 분위기를 연출할 수 있는 상품이다.

상품 설명 요약본:
차분한 블랙 컬러와 여유로운 실루엣이 특징인 미니멀 셔츠
```

추천 요청 시에는 해당 요약본을 다시 생성하지 않고 AI 상품 RDB에서 조회하여 `reason`으로 반환한다.

이를 통해 추천 결과마다 별도의 LLM 호출을 수행하지 않아도 되므로 응답 시간을 단축하고 LLM 호출 비용을 줄일 수 있다.

### Response

```json
{
  "code": 200,
  "message": "products_recommended",
  "data": {
    "products": [
      {
        "product_id": "0000001",
        "reason": "차분한 블랙 컬러와 여유로운 실루엣이 특징인 미니멀 셔츠입니다."
      },
      {
        "product_id": "0000002",
        "reason": "부드러운 아이보리 컬러와 깔끔한 실루엣이 특징인 니트입니다."
      },
      {
        "product_id": "0000003",
        "reason": "단정한 디자인과 자연스러운 핏이 특징인 데일리 팬츠입니다."
      }
    ]
  }
}
```

---

### 3. 찜 목록 기반 상품 추천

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

AI Server는 전달받은 `product_ids`를 기준으로 AI 상품 RDB 및 Vector DB에서 각 상품의 색상, 카테고리, 상품 설명, embedding 정보를 조회한다.

#### 1. 최빈 색상 기반 추천

- 최근 찜 상품 중 가장 많이 등장한 색상을 계산한다.
- 해당 색상과 관련된 찜 상품들의 embedding을 기반으로 대표 vector를 생성한다.
- Vector DB에서 유사도 검색을 수행하여 최대 3개의 후보 상품을 선정한다.

#### 2. 최빈 카테고리 기반 추천

- 최근 찜 상품의 카테고리 중 가장 많이 등장한 카테고리를 계산한다.
- 해당 카테고리와 관련된 찜 상품들의 embedding을 기반으로 대표 vector를 생성한다.
- Vector DB에서 유사도 검색을 수행하여 최대 3개의 후보 상품을 선정한다.

#### 3. 최종 추천 상품 선정

- 사용자가 이미 찜한 상품은 추천 결과에서 제외한다.
- 최빈 색상 기반 추천과 최빈 카테고리 기반 추천 결과 사이의 중복 상품을 제거한다.
- 최종적으로 최대 6개의 상품을 선정한다.
- 중복 제거 및 검색 결과에 따라 실제 추천 개수는 6개 미만일 수 있다.

#### 4. 상품별 개인화 추천 이유 생성

찜 목록 기반 추천에서는 검색 기반 추천과 달리,
사전에 저장된 상품 설명 요약본을 그대로 추천 이유로 사용하지 않는다.

최종 추천 상품이 선정된 후 각 상품에 대해 다음 정보를 LLM에 전달한다.

- 최근 찜 상품을 분석하여 파악한 사용자 선호 정보
- 추천 상품의 이미지 분석을 통해 사전에 생성해 둔 상품 설명

LLM은 사용자 정보와 추천 상품의 특징을 비교하여
해당 상품을 사용자에게 추천하는 이유를 자연어 문장으로 생성한다.

따라서 찜 목록 기반 추천의 `reason`은 요청 시점에
LLM이 생성하는 개인화된 추천 코멘트이다.

```mermaid
flowchart LR
    A[최근 찜 상품 10개] --> B[사용자 취향 분석]
    B --> C[최빈 색상 / 카테고리 계산]
    C --> D[Vector DB 유사도 검색]
    D --> E[최종 추천 상품 선정]

    E --> F[추천 상품 이미지 설명 조회]
    B --> G[사용자 취향 정보]

    F --> H[LLM]
    G --> H

    H --> I[개인화 추천 이유 reason 생성]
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

LLM은 이를 바탕으로 다음과 같은 추천 이유를 생성할 수 있다.

```text
최근 찜한 상품과 비슷한 여유로운 실루엣과 미니멀한 디자인을 가진 상품입니다.
```

따라서 찜 목록 기반 추천의 `reason`은 **각 사용자와 상품의 관계를 기반으로 요청 시점에 LLM이 생성하는 개인화된 추천 코멘트**이다.

### Response

```json
{
  "code": 200,
  "message": "wishlist_products_recommended",
  "data": {
    "products": [
      {
        "product_id": "0000011",
        "reason": "최근 찜한 상품과 비슷한 차분한 색감과 미니멀한 디자인을 가진 상품입니다."
      },
      {
        "product_id": "0000012",
        "reason": "최근 자주 선택한 여유로운 실루엣과 비슷해 편안한 스타일을 선호하는 취향에 잘 맞습니다."
      },
      {
        "product_id": "0000013",
        "reason": "최근 관심을 보인 카테고리와 유사하면서 깔끔한 디자인을 가진 상품입니다."
      },
      {
        "product_id": "0000014",
        "reason": "최근 찜한 무채색 계열 상품과 자연스럽게 어울리는 차분한 컬러의 상품입니다."
      },
      {
        "product_id": "0000015",
        "reason": "최근 선호한 미니멀한 분위기와 비슷하면서 활용도가 높은 상품입니다."
      },
      {
        "product_id": "0000016",
        "reason": "최근 찜한 상품에서 자주 나타난 스타일과 비슷한 특징을 가진 상품입니다."
      }
    ]
  }
}
```

### 두 추천 방식의 `reason` 생성 차이

| 구분 | 검색 기반 상품 추천 | 찜 목록 기반 상품 추천 |
|---|---|---|
| 추천 이유 생성 시점 | 상품 데이터 수집·전처리 단계 | 실제 추천 API 요청 처리 단계 |
| 추천 이유 생성 방식 | 이미지 특징 → 상품 설명 → 요약본 생성 | 사용자 취향 정보 + 추천 상품 설명 → LLM |
| LLM 호출 | 상품 데이터 구축 시 수행 | 추천 요청 시 수행 |
| 추천 시 추가 LLM 호출 | 없음 | 있음 |
| `reason`의 성격 | 상품 자체의 특징 설명 | 사용자에게 해당 상품을 추천하는 개인화된 이유 |
| 데이터 출처 | `description_summary` | LLM 생성 Comment |
| 최종 Response 필드 | `reason` | `reason` |
---

## 4. 사용자 전신 이미지 검증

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
| 4 | 이미지가 지나치게 어둡지 않은가 |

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

### 5. 동기 가상 피팅 요청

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

`main_category`는 AI Server 내부에서 상의/하의를 구분하기 위한 metadata이며, AI Server는 `product_id`로 AI 상품 DB에서 실제 상품 이미지 URL을 조회한다.

### 처리 과정

1. `product_id`를 기준으로 AI Product RDB에서 가상피팅 대상 상품의 이미지 URL을 조회한다.
2. `main_category`를 이용하여 상의와 하의를 구분한다.
3. 사용자 전신 이미지와 상품 이미지를 이용해 Replicate 가상피팅 모델을 호출한다.
4. 설정된 최대 대기시간 동안 추론 결과를 기다린다.
5. 성공 시 `llm_title`, `llm_comment`를 생성한다.
6. `result_image_url`, `llm_title`, `llm_comment`를 동일한 HTTP Response로 반환한다.

### Response

```json
{
  "code": 200,
  "message": "fitting_succeeded",
  "data": {
    "result_image_url": "https://replicate.delivery/.../result.jpg",
    "llm_title": "차분한 미니멀 데이트룩",
    "llm_comment": "깔끔한 실루엣과 차분한 색감이 자연스럽게 어우러지는 코디입니다."
  }
}
```

> 동기 요청의 최대 대기시간 정책은 구현 환경에 맞게 설정한다.  

---

### 6. 비동기 가상 피팅 요청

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
  ],
  "callback_url": "https://backend.example.com/api/v2/fittings/result"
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
| `callback_url` | String | O | 비동기 작업 완료 후 AI가 결과를 전달할 Backend URL |

### 처리 과정

1. `product_id`를 기준으로 AI Product RDB에서 가상피팅 대상 상품의 이미지 URL을 조회한다.
2. Replicate Prediction을 생성하고 AI Server의 Webhook URL을 등록한다.
3. Replicate가 반환한 `prediction_id`와 Backend에서 전달받은 `fitting_id`를 AI Server 내부에 매핑한다.
4. 최종 추론 결과를 기다리지 않고 `202 Accepted`를 Backend에 반환한다.
5. 이후 Replicate Webhook을 통해 최종 처리 상태를 수신한다.
6. 최종 결과는 요청 시 전달받은 `callback_url`을 통해 Backend에 전달한다.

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

### 7. Replicate 가상피팅 결과 Webhook 수신

### Endpoint

```http
POST /api/v2/webhooks/replicate
```

### 호출 주체

```text
Replicate → AI Server
```

### Webhook Body 예시

```json
{
  "id": "pred_abc123",
  "model": "prunaai/p-image-try-on",
  "status": "succeeded",
  "input": {
    "person_image": "https://example.com/person.png",
    "garment_images": [
      "https://example.com/top.png",
      "https://example.com/bottom.png"
    ]
  },
  "output": "https://replicate.delivery/.../result.jpg",
  "error": null,
  "completed_at": "2026-09-03T11:00:00Z"
}
```

### 주요 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | String | Replicate `prediction_id` |
| `status` | String | Prediction 최종 상태 |
| `output` | String / null | 성공 시 결과 이미지 URL |
| `error` | Any / null | 실패 시 오류 정보 |

### 성공 처리

1. `id(prediction_id)`로 내부 매핑 정보를 조회한다.
2. 연결된 `fitting_id`를 확인한다.
3. `output`에서 최종 이미지 URL을 가져온다.
4. `llm_title`, `llm_comment`를 생성한다.
5. `fitting_id`, `status`, `result_image_url`, `llm_title`, `llm_comment`를 Backend `callback_url`로 전달한다.

### 실패 또는 취소 처리

1. Replicate 오류 정보를 확인한다.
2. AI Server 내부 오류 체계의 `failure_code`, `failure_reason`으로 변환한다.
3. Backend에 `FAILED` 상태를 전달한다.

### 중복 Webhook 처리

동일한 `prediction_id`의 Webhook이 중복 수신될 가능성을 고려하여 **idempotent하게 처리**한다.

이미 완료 처리한 `prediction_id`라면 동일 작업을 다시 실행하거나 Backend에 중복 결과를 저장하지 않도록 한다.

### Response

```json
{
  "code": 200,
  "message": "webhook_received",
  "data": {
    "prediction_id": "pred_abc123"
  }
}
```

---

## 가상피팅 상세 흐름

가상피팅 API는 처리 방식에 따라 V1 동기 방식과 V2 비동기 방식으로 구분한다.
V1은 하나의 HTTP 요청 안에서 가상피팅 결과까지 반환하는 방식이며,
V2는 장시간 모델 추론에 대응하기 위해 요청 접수와 결과 전달을 분리한 방식이다.

| 구분 | V1 동기 가상피팅 | V2 비동기 가상피팅 |
|---|---|---|
| Endpoint | `/api/v1/sync-fitting` | `/api/v2/async-fitting` |
| 처리 방식 | 동기 | 비동기 |
| 최초 응답 | 가상피팅 최종 결과 | `202 Accepted` |
| `fitting_id` | 사용하지 않음 | Backend에서 생성 |
| `prediction_id` | 별도 작업 관리에 사용하지 않음 | AI Server 내부에서 관리 |
| Replicate Webhook | 사용하지 않음 | 사용 |
| Backend Callback | 사용하지 않음 | 사용 |
| 결과 전달 방식 | 최초 HTTP Response | 작업 완료 후 Callback |
| 특징 | 구조가 단순하지만 요청 연결을 유지해야 함 | 장시간 추론에 안정적으로 대응 가능 |

### V1 동기 가상피팅 흐름

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Server
    participant RP as Replicate

    FE->>BE: 가상피팅 요청

    BE->>AI: 동기 가상피팅 요청
    Note right of BE: POST /api/v1/sync-fitting

    AI->>AI: 상품 이미지 URL 조회
    AI->>RP: 가상피팅 요청

    RP-->>AI: 가상피팅 결과 반환

    AI->>AI: llm_title 및 llm_comment 생성
    AI-->>BE: 최종 가상피팅 결과 반환

    BE-->>FE: 가상피팅 결과 반환
```

V1은 하나의 HTTP 요청 안에서 가상피팅 결과까지 반환하는 동기 방식이다.

Backend가 `/api/v1/sync-fitting`을 호출하면 AI Server는 Replicate의 추론 결과가
완료될 때까지 요청을 유지한다.

추론이 완료되면 가상피팅 결과와 `llm_title`, `llm_comment`를 생성하여
동일한 HTTP Response로 Backend에 반환한다.

### V2 비동기 가상피팅 흐름

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Server
    participant RP as Replicate

    FE->>BE: 가상피팅 요청

    BE->>BE: fitting_id 생성
    BE->>BE: 상태 PROCESSING 저장

    BE->>AI: 비동기 가상피팅 요청
    Note right of BE: POST /api/v2/async-fitting

    AI->>AI: 상품 이미지 URL 조회
    AI->>RP: Prediction 생성
    RP-->>AI: prediction_id 반환

    AI->>AI: 작업 ID 매핑
    AI-->>BE: 202 Accepted

    RP->>AI: 결과 Webhook
    AI->>AI: fitting_id 조회

    alt 가상피팅 성공
        AI->>AI: LLM 결과 생성
        AI->>BE: 성공 결과 Callback
        BE->>BE: 상태 SUCCEEDED 저장
        BE-->>AI: 200 OK
    else 가상피팅 실패 또는 취소
        AI->>AI: 실패 정보 생성
        AI->>BE: 실패 결과 Callback
        BE->>BE: 상태 FAILED 저장
        BE-->>AI: 200 OK
    end

    FE->>BE: 가상피팅 결과 조회
    BE-->>FE: 저장된 결과 반환
```

V2는 요청 접수와 결과 전달을 분리한 비동기 방식이다.

Backend는 가상피팅 작업을 식별하기 위한 `fitting_id`를 생성한 뒤
`/api/v2/async-fitting`을 호출한다.

AI Server는 Replicate Prediction 생성 후 `prediction_id`와 `fitting_id`를
내부적으로 매핑하고, 최종 결과를 기다리지 않고 `202 Accepted`를 반환한다.

이후 Replicate Webhook으로 작업 완료 상태를 수신하면,
AI Server는 연결된 `fitting_id`를 기준으로 결과를 Backend에 Callback으로 전달한다.

성공 시 결과 이미지와 LLM 결과를 전달하고,실패 또는 취소 시 실패 정보를 전달한다.

### 동기 / 비동기 방식 분리 이유

가상피팅 모델의 추론 시간은 요청과 외부 모델 처리 상황에 따라 달라질 수 있다.

V1에서는 구현 구조를 단순화하고 하나의 HTTP 요청으로 결과를 제공하기 위해
동기 방식으로 가상피팅을 처리한다.

하지만 모델 추론 시간이 길어질 경우 Backend와 AI Server 사이의 HTTP 연결을
계속 유지해야 하며, 최대 대기시간을 초과할 경우 timeout이 발생할 수 있다.

이러한 문제를 보완하기 위해 V2에서는 비동기 처리 방식을 사용한다.

V2에서는 가상피팅 요청을 접수하면 `202 Accepted`를 먼저 반환하고,
실제 모델 추론 결과는 Replicate Webhook과 Backend Callback을 이용하여
별도로 전달한다.

이를 통해 모델 추론 시간이 길어지더라도 하나의 HTTP 요청을 장시간 유지할 필요가 없으며,
Backend는 `fitting_id`를 기준으로 가상피팅 작업의 진행 상태와 최종 결과를 관리할 수 있다.

---

## 오류 처리 정책

### 1. 공통 오류

| HTTP Status | message | 발생 예 |
|---:|---|---|
| `400 Bad Request` | `invalid_request` | 필수 필드 누락, 잘못된 enum, 잘못된 URL 형식 |
| `422 Unprocessable Entity` | `body_image_validation_failed` | 이미지 형식은 정상이나 가상피팅에 부적합 |
| `500 Internal Server Error` | `internal_server_error` | AI Server 내부 예외 |
| `504 Gateway Timeout` | 정책에 따라 정의 | 동기 가상피팅 외부 모델 응답 대기시간 초과 |

### 공통 오류 예시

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

### 2. 외부 AI 모델 오류 처리

Replicate 호출 실패 시 Replicate의 원본 오류를 그대로 Backend에 노출하지 않고 내부 오류 코드로 변환한다.

예시:

```json
{
  "fitting_id": "fit_12345",
  "status": "FAILED",
  "failure_code": "FITTING_MODEL_FAILED",
  "failure_reason": "Virtual fitting prediction failed."
}
```

---

## 인증 및 권한 관리

AI Server는 사용자가 직접 호출하지 않고 Backend를 통해 호출하는 내부 API 구조를 사용한다.

| 호출 방향 | 인증/보안 고려사항 |
|---|---|
| Frontend → Backend | 기존 서비스 사용자 인증 사용 |
| Backend → AI | 내부 API Key 또는 Bearer Token 적용 |
| Replicate → AI Webhook | Webhook 요청의 출처 검증 |
| AI → Backend Callback | 내부 API Key 또는 서버 간 인증 적용 |

사용자의 로그인 상태와 `user_id`, `chat_id`, `fitting_id`에 대한
소유권 검증은 Backend에서 수행한다.

AI Server는 Request Body의 `user_id` 값만으로 사용자를 인증하지 않으며,
신뢰할 수 있는 Backend에서 전달된 요청만 처리하도록 구성한다.

---

## API 호출 및 테스트

현재 AI Server 구현 전 단계이므로 실제 API 호출 테스트는 수행하지 않았다.

아래 Request/Response는 API 설계 명세를 기준으로 작성한 호출 예시이며,
실제 서버 구현 완료 후 동일한 요청으로 API 테스트를 수행하고 실제 결과로 갱신할 예정이다.

### 테스트 진행 상태

| API | 구현 상태 | 호출 테스트 | 비고 |
|---|---|---|---|
| LLM 응답 스트리밍 | 구현 예정 | 미실행 | 서버 구현 후 SSE 응답 확인 |
| 검색 기반 상품 추천 | 구현 예정 | 미실행 | 추천 상품 및 reason 검증 예정 |
| 찜 목록 기반 상품 추천 | 구현 예정 | 미실행 | 최대 6개 추천 및 LLM reason 검증 예정 |
| 사용자 전신 이미지 검증 | 구현 예정 | 미실행 | 검증 및 배경 제거 PNG 반환 확인 예정 |
| 동기 가상피팅 | 구현 예정 | 미실행 | Replicate 연동 후 테스트 예정 |
| 비동기 가상피팅 | 구현 예정 | 미실행 | Webhook / Callback 전체 흐름 테스트 예정 |

---

## 설계 효과

본 AI API를 통해 기존 서비스 구조에 다음 기능이 추가되거나 강화된다.

| 기능 | AI API의 역할 |
|---|---|
| 대화형 패션 추천 | 대화 문맥과 사용자 조건을 LangGraph State에 유지 |
| 검색 정확도 향상 | LLM 조건 추출 + Vector DB 유사도 검색 + metadata 필터링 |
| 개인화 추천 | 최근 찜 상품의 색상/카테고리 성향을 추천에 반영 |
| 가상피팅 입력 품질 향상 | 사용자 이미지 사전 검증 및 전처리 |
| 실시간 가상피팅 | 동기 API를 통해 즉시 결과 제공 |
| 장시간 작업 안정성 | 비동기 Prediction + Webhook + Callback 구조 적용 |
| 서비스 상태 일관성 | Backend의 `fitting_id`를 기준으로 가상피팅 작업 상태 관리 |
| 외부 모델 추상화 | Replicate `prediction_id`와 오류를 AI Server 내부에서 관리 |
| 사용자 경험 강화 | 결과 이미지와 함께 LLM 기반 코디 제목/설명 제공 |
