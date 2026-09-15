# 1. 설계 목적

기능에 따라 **대화 상태 조회, LLM 호출, 상품 데이터 조회, Vector 검색, 이미지 검증 및 전처리, 가상피팅 모델 실행, 비동기 결과 처리** 등의 여러 단계가 연결되어 있다.

따라서 각 AI 기능에서 실제로 필요한 처리 단계를 식별하고, 단계 간 입력과 출력을 명확하게 구분하여 멀티스텝 파이프라인으로 설계한다.

| 유형 | 적용 기능 |
|---|---|
| LLM 서비스 | Chat |
| LLM + 검색 서비스 | Recommendation | 
| 비전 / 이미지 처리 | Image Processing | 
| 이미지 생성 서비스 | Virtual Fitting | 
| 비동기 결과 처리 | Webhook / Result | 
 
---

# 2. 전체 멀티스텝 AI 파이프라인

AI Server 내부에서는 기능별로 독립된 모듈을 사용하지만, 각 기능 내부에서는 여러 처리 단계가 순차적으로 연결된다.
각 파이프라인은 동일한 AI Server 내부에 존재하지만 역할과 사용하는 데이터 및 외부 서비스가 다르므로 서로 분리하여 관리한다.

```mermaid
flowchart TB

    BE[Backend]
    API[AI Server API]

    BE -->|AI 요청| API

    subgraph AI["AI Server"]

        subgraph CHAT["Chat Pipeline"]
            C1[대화 요청 수신]
            C2[LangGraph State 조회]
            C3[이전 대화 + 현재 메시지 결합]
            C4[LLM 호출]
            C5[SSE 응답 스트리밍]

            C1 --> C2 --> C3 --> C4 --> C5
        end

        subgraph REC["Recommendation Pipeline"]
            R1[추천 요청 수신]
            R2[추천 조건 / 사용자 취향 분석]
            R3[Vector DB Metadata Filter / 유사도 검색]
            R4[최종 상품 선정]
            R5[AI Product RDB 상품 상세정보 조회]
            R6[추천 결과 구성]

            R1 --> R2 --> R3 --> R4 --> R5 --> R6
        end

        subgraph IMG["Image Processing Pipeline"]
            I1[이미지 입력]
            I2[이미지 검증]
            I3[이미지 전처리]
            I4[검증 / 전처리 결과 반환 또는 저장]

            I1 --> I2 --> I3 --> I4
        end

        subgraph FIT["Virtual Fitting Pipeline"]
            F1[가상피팅 요청]
            F2[상품 정보 조회]
            F3[상의 / 하의 구분]
            F4[가상피팅 모델 실행]
            F5[LLM 코디명 / 코멘트 생성]
            F6[결과 구성]

            F1 --> F2 --> F3 --> F4 --> F5 --> F6
        end

        subgraph RESULT["Async Result Pipeline"]
            W1[Pruna AI API Webhook 수신]
            W2[작업 식별자 조회]
            W3[성공 / 실패 처리]
            W4[피팅 결과 + LLM 결과 결합]
            W5[Backend Webhook]

            W1 --> W2 --> W3 --> W4 --> W5
        end
    end

    API --> C1
    API --> R1
    API --> I1
    API --> F1

    C5 --> BE
    R6 --> BE
    I4 --> BE
    F6 --> BE

    F4 -. v2~v3 비동기 .-> W1
    W5 --> BE
```

---

# 3. 유형별 멀티스텝 파이프라인

## 3.1 LLM 서비스 - Chat Pipeline

### 처리 흐름

Chat 기능은 `chat_id`를 기준으로 이전 대화 상태를 현재 메시지와 함께 사용하여 문맥을 유지해야 한다.

```mermaid
flowchart LR

    A[사용자 메시지 수신]
    B[chat_id 기준<br/>LangGraph State 조회]
    C[이전 대화 및<br/>현재 메시지 결합]
    D[LLM 입력 구성]
    E[LLM 호출]
    F[SSE 스트리밍]
    G[대화 상태 갱신]

    A --> B --> C --> D --> E --> F
    E --> G
```

### 단계별 역할

| 단계 | 역할 |
|---|---|
| 사용자 메시지 수신 | Backend에서 `user_id`, `chat_id`, 사용자 메시지를 전달받는다. |
| LangGraph State 조회 | `chat_id`를 기준으로 해당 채팅방의 기존 대화 상태를 조회한다. |
| 문맥 구성 | 이전 대화와 현재 사용자 메시지를 결합한다. |
| LLM 입력 구성 | 시스템 지시사항, 대화 문맥 및 현재 질문을 LLM이 처리할 수 있도록 구성한다. |
| LLM 호출 | 구성된 문맥을 바탕으로 사용자에게 제공할 응답을 생성한다. |
| SSE 스트리밍 | 생성 중인 LLM 결과를 순차적으로 Backend에 전달한다. |
| State 갱신 | 현재 대화 내용을 이후 요청에서 사용할 수 있도록 대화 상태에 반영한다. |

### 멀티스텝이 필요한 이유

패션 추천 대화에서는 사용자가 항상 모든 조건을 한 문장에 입력하지 않는다.

예를 들어 다음과 같은 대화가 가능하다.

```text
사용자: 소개팅에 입을 옷 추천해줘.
사용자: 검정색이 좋아.
사용자: 아까 말한 것 중에서는 두 번째가 괜찮아.
```

마지막 문장은 현재 입력만으로는 정확한 의미를 해석하기 어렵다.

따라서 이전 대화를 저장하고 현재 메시지와 연결하여 처리하는 단계가 필요하며, 이러한 상태 기반 대화 처리를 위해 LangGraph State를 사용한다.

---

## 3.2 LLM + 검색 서비스 - Recommendation Pipeline

추천 기능 : **대화 조건 기반 검색 추천** / **최근 찜 상품 기반 개인화 추천**

두 추천 방식 모두 최종 추천 상품을 선정한 뒤 AI Product RDB에서 Frontend에 필요한 상세정보를 조회하며, Backend에는 **상품명, 색상, 가격, 이미지 URL, LLM comment, 구매 링크**를 전달한다.

두 추천 방식은 세부적인 추천 기준은 다르지만 Vector DB와 AI Product RDB를 공통으로 사용하므로 별도의 모듈로 분리하지 않고 Recommendation Module 내부의 서로 다른 파이프라인으로 관리한다.

### A. 대화 조건 기반 검색 추천

사용자가 대화 과정에서 제시한 조건을 이용하여 관련 상품을 검색하는 흐름이다.

```mermaid
flowchart LR

    A[현재 사용자 입력]
    B[LangGraph State의<br/>누적 조건 조회]
    C[상품 검색 조건 구성]
    D[검색 Query 구성]
    E[Query Embedding 생성]
    F[Vector DB<br/>Metadata Filter 적용]
    G[Vector DB<br/>유사 상품 검색]
    H[최종 추천 상품 선정]
    I[AI Product RDB<br/>상품 상세정보 조회]
    J[추천 결과 반환]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

### 단계별 역할

| 단계 | 역할 |
|---|---|
| 대화 조건 조회 | 이전 대화에 누적된 색상, 카테고리, 가격 등의 조건을 확인한다. |
| 검색 조건 구성 | 이전 조건과 현재 사용자의 입력을 조합한다. |
| 검색 Query 구성 | 사용자 조건을 바탕으로 의미 기반 상품 검색에 사용할 검색 문장을 구성한다. |
| Query Embedding 생성 | 구성한 검색 문장을 embedding하여 Vector DB 유사도 검색에 사용할 query vector를 생성한다. |
| Metadata Filter 적용 | 색상, 카테고리, 가격, 품절 상태 등 명확한 조건을 Vector DB의 metadata filter로 적용한다. |
| Vector DB 검색 | query vector와 metadata filter를 함께 사용하여 조건에 맞는 유사 상품을 검색한다. |
| 최종 상품 선정 | Vector DB 검색 결과를 바탕으로 최종 추천 상품을 결정한다. |
| 상품 상세정보 조회 | 최종 선정된 상품의 `product_id`를 기준으로 AI Product RDB에서 상품명, 색상, 가격, 이미지 URL, 구매 링크 등 Frontend에 필요한 상세정보를 조회한다. |
| 결과 반환 | 상품명, 색상, 가격, 이미지 URL, LLM comment, 구매 링크를 Backend에 전달한다. |

> 구성한 검색 Query를 embedding하여 query vector를 생성하고,\
색상·카테고리·가격·품절 상태 등의 조건을 Vector DB의 metadata filter로 적용한다.\
이후 조건에 맞는 유사 상품을 검색하여 최종 추천 상품을 선정하고,\
선정된 상품의 `product_id`를 기준으로 AI Product RDB에서 상품명, 색상, 가격, 이미지 URL, 구매 링크 등의 상세정보를 조회하고, LLM comment와 함께 Backend에 반환한다.

### B. 최근 찜 상품 기반 개인화 추천

최근 찜 상품을 이용하여 사용자가 반복적으로 선택한 특징을 분석하고 유사한 상품을 추천하는 흐름이다.

```mermaid
flowchart TB

    A[최근 찜 상품 10개]
    B[AI Product RDB에서<br/>색상 / 카테고리 조회]

    A --> B

    B --> C1[최빈 색상 계산]
    B --> C2[최빈 카테고리 계산]

    C1 --> D1[해당 색상의<br/>찜 상품 선택]
    C2 --> D2[해당 카테고리의<br/>찜 상품 선택]

    D1 --> E1[선택 상품의<br/>설명 조회 / 비교]
    D2 --> E2[선택 상품의<br/>설명 조회 / 비교]

    E1 --> F1[공통 특징 추출 및<br/>검색 Query 생성]
    E2 --> F2[공통 특징 추출 및<br/>검색 Query 생성]

    F1 --> G1[Query Embedding 생성]
    F2 --> G2[Query Embedding 생성]

    G1 --> H1[Vector DB<br/>설명 기반 유사도 검색]
    G2 --> H2[Vector DB<br/>설명 기반 유사도 검색]

    H1 --> I[추천 후보 통합]
    H2 --> I

    I --> J[기존 찜 상품 제외]
    J --> K[중복 상품 제거]
    K --> L[최종 추천 상품 선정]

    L --> M[AI Product RDB<br/>상품 상세정보 조회]
    M --> N[LLM 개인화<br/>추천 이유 생성]
    N --> O[추천 결과 반환]
```

### 단계별 역할

| 단계 | 역할 |
|---|---|
| 찜 상품 정보 조회 | 최근 찜 상품에 대한 색상, 카테고리, 상품 설명 등의 정보를 조회한다. |
| 선호 기준 분석 | 최근 찜 상품에서 가장 많이 등장한 색상과 카테고리를 각각 계산한다. |
| 대상 상품 설명 분석 | 최빈 색상에 해당하는 찜 상품들과 최빈 카테고리에 해당하는 찜 상품들을 각각 선별하고, 각 그룹의 상품 설명을 비교하여 공통 특징을 추출한다. |
| 검색 Query 생성 | 각 그룹에서 추출한 공통 특징을 바탕으로 상품 설명과의 의미적 유사도 검색에 사용할 검색 Query를 생성한다. |
| Query Embedding 생성 | 생성한 검색 Query를 embedding하여 Vector DB 유사도 검색에 사용할 query vector를 생성한다. |
| Vector DB 검색 | 각 query vector를 이용해 상품 설명과 의미적으로 유사한 상품을 검색한다. |
| 후보 후처리 | 이미 찜한 상품과 중복 상품을 제외한다. |
| 최종 추천 상품 선정 | 사용자에게 제공할 추천 상품을 결정한다. |
| 상품 상세정보 조회 | 최종 선정된 상품의 `product_id`를 기준으로 AI Product RDB에서 상품명, 색상, 가격, 이미지 URL, 구매 링크 등 Frontend에 필요한 정보를 조회한다. |
| LLM 추천 이유 생성 | 사용자 취향과 추천 상품의 특징을 비교하여 개인화된 LLM comment를 생성한다. |
| 결과 반환 | 상품명, 색상, 가격, 이미지 URL, LLM comment, 구매 링크를 Backend에 전달한다. |

> 찜 상품의 색상과 카테고리는 Vector DB 검색 조건으로 다시 적용하지 않고, 사용자 취향을 분석할 찜 상품 그룹을 선별하는 기준으로 사용한다.\
선별된 각 그룹의 상품 설명에서 공통 특징을 추출하고 이를 검색 Query로 구성한 뒤, 상품 설명과의 의미적 유사도를 기준으로 Vector DB 검색을 수행한다.\
최종 선정된 상품의 상세정보는 AI Product RDB에서 조회하며, LLM은 사용자의 취향과 상품 간의 관계를 자연어로 설명하는 역할을 담당한다.\
이를 통해 LLM만으로 상품을 직접 선택하는 것보다 실제 서비스의 상품 데이터 범위 안에서 추천 결과를 제어할 수 있다.

---

## 3.3 비전 서비스 - Image Processing Pipeline

Image Processing Module에서는 **상품 이미지 처리**와 **사용자 전신 이미지 처리** 두 가지 흐름을 담당한다.

두 기능 모두 이미지 검증과 전처리라는 공통적인 책임을 가지므로 별도의 모듈로 나누지 않고 하나의 모듈 내부에서 관리한다.

### A. 사용자 전신 이미지 처리

사용자가 업로드한 전신 이미지를 가상피팅 모델에 바로 전달하지 않고, 가상피팅 수행에 적합한 이미지인지 먼저 확인한다.

```mermaid
flowchart LR

    A[사용자 이미지 업로드]
    B[Backend에서<br/>이미지 검증 요청]
    C[이미지 검증]
    D{검증 통과?}

    A --> B --> C --> D

    D -->|예| E[이미지 전처리]
    E --> F[배경 제거 등<br/>가상피팅 입력 준비]
    F --> G[전처리 이미지 반환]

    D -->|아니오| H[검증 실패 이유 반환]
    H --> I[Backend → Frontend<br/>실패 이유 전달]
    I --> J[사용자 이미지 재업로드]
    J --> B
```

> **이미지 검증 실패 및 재시도**

사용자 전신 이미지가 검증 기준을 충족하지 못하면 AI Server는 검증 실패 여부와 실패 이유를 Backend에 반환한다.\
Backend는 해당 결과를 Frontend에 전달하고, 사용자는 실패 사유를 확인한 뒤 새로운 이미지를 업로드할 수 있다.\
새로운 이미지가 업로드되면 Backend는 동일한 이미지 검증 API를 다시 호출하며, AI Server는 새로운 요청으로 이미지 검증 과정을 처음부터 수행한다.\
검증 실패의 원인이 전신 미포함, 다중 인물 등 입력 이미지 자체의 조건에 있기 때문에 사용자가 조건을 보완한 새로운 이미지를 제출하는 것이 필요하기 때문이다.

### 검증 대상

현재 설계에서는 다음과 같은 조건을 확인한다.

- 전신이 이미지에 충분히 포함되어 있는지
- 팔과 다리를 식별할 수 있는지
- 한 명의 인물만 존재하는지

검증이 성공하면 가상피팅 모델에서 사용하기 위한 이미지 전처리를 수행한다.

### B. 상품 이미지 처리

상품 이미지는 추천과 가상피팅에 공통으로 사용되므로 사전에 검증 및 처리한 후 AI Product RDB에 저장한다.

```mermaid
flowchart LR

    A[상품 이미지 입력]
    B[상품 이미지 검증]
    C[이미지 처리 / 전처리]
    D[검증 완료 / 데이터 구성]
    E[(AI Product RDB 저장)]

    A --> B --> C --> D --> E
```

저장된 상품 정보는 이후 다음 기능에서 재사용된다.

- Recommendation Module의 찜 상품 정보 조회 및 최종 추천 상품 상세정보 조회
- Virtual Fitting Module의 상품 이미지 조회

---

## 3.4 이미지 생성 서비스 - Virtual Fitting Pipeline

가상피팅은 단순히 이미지 생성 모델을 호출하는 것으로 끝나지 않고,

**상품 데이터 조회 → 입력 구성 → 가상피팅 모델 실행 → 결과 이미지 생성 → 결과 이미지 기반 LLM 코디명·코멘트 생성 → 최종 결과 구성** 단계가 필요하다.

또한 v2부터는 장시간 모델 실행에 대응하기 위해 비동기 처리 단계가 추가된다.

### 공통 가상피팅 처리

```mermaid
flowchart LR

    A[가상피팅 요청]
    B[product_id 기반<br/>상품 정보 조회]
    C[main_category 기반<br/>상의 / 하의 구분]
    D[모델 입력 구성]
    E[가상피팅 모델 실행]
    F[가상피팅 이미지 생성]
    G[결과 이미지 기반<br/>LLM 코디명 / 코멘트 생성]
    H[최종 결과 구성]

    A --> B --> C --> D --> E --> F --> G --> H
```

### 단계별 역할

| 단계 | 역할 |
|---|---|
| 가상피팅 요청 | Backend에서 사용자 이미지와 피팅할 상품 정보를 전달받는다. |
| 상품 정보 조회 | `product_id`를 기준으로 AI Product RDB에서 검증 완료된 상품 이미지와 정보를 조회한다. |
| 상의/하의 구분 | `main_category`를 이용해 상품을 TOP/BOTTOM으로 구분한다. |
| 입력 구성 | 사용자 전신 이미지와 상품 이미지를 가상피팅 모델의 입력 형식으로 구성한다. |
| 모델 실행 | Pruna AI API를 이용하여 가상피팅 이미지를 생성한다. |
| LLM 결과 생성 | 가상피팅 완료 이미지를 LLM 입력에 포함하여 결과 이미지에 어울리는 `llm_title`, `llm_comment`를 생성한다. |
| 결과 구성 | 생성 이미지와 LLM 결과를 하나의 서비스 결과로 구성한다. |

### 버전별 가상피팅 파이프라인

가상피팅 실행 방식은 서비스 버전에 따라 변경한다.

```mermaid
flowchart TB

    REQ[가상피팅 요청]

    REQ --> V1
    REQ --> V2
    REQ --> V3

    subgraph V1["v1"]
        V1A[Pruna AI API 동기 호출]
        V1B[가상피팅 결과 이미지 생성]
        V1C[결과 이미지 기반<br/>LLM 결과 생성]
        V1D[HTTP Response]

        V1A --> V1B --> V1C --> V1D
    end

    subgraph V2["v2"]
        V2A[Pruna AI API 비동기 호출]
        V2B{비동기 실행 성공?}
        V2C[Webhook 결과 수신]
        V2D[Pruna AI API 동기 fallback]
        V2E[결과 이미지 기반<br/>LLM 결과 생성]
        V2F[최종 결과 구성]

        V2A --> V2B
        V2B -->|성공| V2C --> V2E
        V2B -->|실패| V2D --> V2E
        V2E --> V2F
    end

    subgraph V3["v3"]
        V3A[Pruna AI API 비동기 호출]
        V3B{비동기 실행 성공?}
        V3C[Webhook 결과 수신]
        V3D[로컬 IDM-VTON fallback]
        V3E[결과 이미지 기반<br/>LLM 결과 생성]
        V3F[최종 결과 구성]

        V3A --> V3B
        V3B -->|성공| V3C --> V3E
        V3B -->|실패| V3D --> V3E
        V3E --> V3F
    end
```

> **v1**

- Pruna AI API를 동기 방식으로 호출한다.
- 구조가 단순하지만 이미지 생성이 완료될 때까지 Backend와 AI Server 사이의 HTTP 요청을 유지해야 한다.

> **v2**

- Pruna AI API 비동기 방식을 기본으로 사용 + 비동기 처리에 실패하면 Pruna AI API 동기 방식으로 fallback한다.
- 이미지 생성 작업을 요청한 후 최초 HTTP 요청을 종료하고, Pruna AI API가 작업을 완료하면 Webhook을 통해 결과를 전달받는다.

> **v3**

- Pruna AI API 비동기 방식을 기본 경로로 사용 + 비동기 처리에 실패하면 로컬에 배포된 IDM-VTON을 fallback한다.
- 외부 Pruna AI API 서비스 자체에 장애가 발생한 상황에서도 가상피팅 기능을 제공할 수 있는 구조를 구성한다.

---

## 3.5 비동기 결과 처리 - Webhook / Result Pipeline

v2와 v3의 가상피팅에서는 최초 요청과 결과 생성 시점이 서로 다르기 때문에 별도의 결과 처리 파이프라인이 필요하다.

```mermaid
sequenceDiagram
    participant BE as Backend
    participant AI as AI Server
    participant PRU as Pruna AI API
    participant LLM as LLM

    BE->>AI: 비동기 가상피팅 요청

    AI->>AI: 상품 정보 조회 / 입력 구성
    AI->>PRU: 가상피팅 요청
    PRU-->>AI: taskUUID

    AI->>AI: fitting_id ↔ taskUUID 매핑
    AI-->>BE: PROCESSING 상태 반환

    PRU-->>AI: 가상피팅 완료 Webhook
    AI->>AI: taskUUID로 fitting_id 조회

    AI->>LLM: 완료된 가상피팅 이미지 전달
    LLM-->>AI: llm_title / llm_comment

    AI->>AI: 최종 결과 구성

    AI-->>BE: 최종 결과 Webhook
```

비동기 가상피팅에서는 먼저 가상피팅 이미지 생성을 완료한 뒤, 완료된 결과 이미지를 기반으로 `llm_title`, `llm_comment`를 생성한다.

Pruna AI API의 완료 Webhook / Result Module이 taskUUID를 기준으로 해당 가상피팅 요청을 확인하고, 해당 이미지를 LLM에 전달하여 코디명과 코멘트를 생성한 뒤 최종 결과를 구성한다.

또한 Webhook이 중복 전달되거나 Backend Webhook에 일시적인 오류가 발생할 수 있으므로 다음 처리도 포함한다.

- 작업 식별자 매핑
- 성공/실패 상태 관리
- 중복 Webhook 방지
- Backend Webhook 재시도
- 최종 실패 상태 기록

---

# 4. 사용 모델 · 도구 · 프레임워크

| 구분 | 모델 / 도구 | 사용 위치 | 선택 이유 | 기대 효과 |
|---|---|---|---|---|
| 대화 상태 관리 | LangGraph | Chat Module | `chat_id`별 State를 유지하고 여러 단계의 대화 흐름을 관리하기 적합 | 이전 대화를 반영한 문맥 기반 응답 |
| LLM | LLM API | Chat, Recommendation, Virtual Fitting | 자연어 이해와 생성이 필요한 기능을 공통으로 처리 | 대화 생성, 취향 분석, 개인화 설명 및 가상피팅 결과 이미지 기반 코디 설명 생성 |
| Vector DB | Vector DB | Recommendation Module | 상품 설명의 의미적 유사도를 기반으로 검색 가능 | 단순 키워드 검색보다 유사 스타일 검색 강화 |
| 관계형 DB | AI Product RDB | Recommendation, Image Processing, Virtual Fitting | 색상, 카테고리, 가격, 이미지 URL 등 구조화된 상품 데이터를 관리하기 적합 | 모듈 간 상품 데이터 재사용 |
| 이미지 생성 | Pruna AI API | Virtual Fitting | 외부 가상피팅 모델 실행을 서비스 형태로 사용 가능 | 가상피팅 기능 제공 |
| 가상피팅 fallback | IDM-VTON | Virtual Fitting v3 | Pruna AI API 장애 시 사용할 수 있는 로컬 대체 실행 경로 | 외부 서비스 장애 상황에서 가용성 향상 |
| 비동기 처리 | Pruna AI API Webhook | Webhook / Result | 장시간 이미지 생성 결과를 별도 요청으로 수신 가능 | HTTP 연결 장시간 유지 문제 감소 |
| 응답 전송 | SSE | Chat Module | 생성되는 LLM 응답을 순차적으로 전달 가능 | 사용자가 전체 생성 완료 전에 응답을 확인 가능 |

### 별도의 통합 Framework 사용 여부

현재 구조에서는 모든 AI 기능을 하나의 거대한 LangChain Chain으로 구성하지 않는다.

Chat 기능은 이전 대화 상태를 유지하면서 여러 단계의 대화 흐름을 관리해야 하므로 LangGraph를 사용한다.\
반면 Recommendation, Image Processing, Virtual Fitting은 처리 순서가 비교적 명확하므로 LangGraph나 LangChain과 같은 별도의 파이프라인 프레임워크를 추가로 사용하지 않고, 각 모듈 내부의 함수들을 필요한 순서대로 호출하여 구현한다.

모든 기능을 하나의 AI 파이프라인 프레임워크로 구성할 경우 단순한 DB 조회, 이미지 전처리, 외부 API 호출까지 불필요하게 복잡해질 수 있다.\
따라서 대화 상태 관리가 필요한 Chat에는 LangGraph를 사용하고, 나머지 기능은 각 모듈의 처리 흐름에 맞게 일반적인 함수 호출 구조로 구현한다.

---

# 5. 구현 코드 및 의사코드

현재 구현 전 설계 단계이므로 실제 코드 대신 각 파이프라인이 어떤 형태로 구현될지 핵심적인 의사코드를 작성한다.

## 5.1 Chat Pipeline

```python
async def handle_chat(user_id, chat_id, message):
    # 1. 채팅방별 대화 상태 조회
    state = await chat_state.get(chat_id)

    # 2. 현재 메시지를 기존 문맥에 추가
    context = build_chat_context(
        state=state,
        user_message=message
    )

    # 3. LLM 요청
    async for token in llm.stream(context):
        yield token

    # 4. 변경된 대화 상태 저장
    await chat_state.save(
        chat_id=chat_id,
        state=context
    )
```

LLM에 전달할 Prompt는 시스템 역할, 이전 대화 및 현재 메시지를 조합하여 구성한다.

```python
def build_chat_prompt(history, message):
    return {
        "system": """
        사용자의 패션 관련 요청을 이해하고,
        이전 대화의 조건을 고려하여 응답한다.
        """,
        "history": history,
        "user_message": message
    }
```

## 5.2 검색 기반 Recommendation Pipeline

```python
async def recommend_from_query(chat_id, query):

    # 1. 이전 대화 조건 조회
    state = await chat_state.get(chat_id)

    # 2. 누적 조건과 현재 입력을 바탕으로 검색 조건 구성
    search_condition = build_search_condition(
        state=state,
        query=query
    )

    # 3. 검색 Query 및 Query Embedding 생성
    search_query = build_search_query(search_condition)
    query_vector = await embedding_model.embed(search_query)

    # 4. Vector DB metadata filter 구성
    metadata_filter = {
        "color": search_condition.color,
        "category": search_condition.category,
        "price": search_condition.price,
        "in_stock": True
    }

    # 5. Metadata Filter + 유사도 검색
    candidates = await vector_db.search(
        vector=query_vector,
        metadata_filter=metadata_filter
    )

    # 6. 최종 추천 상품 선정
    selected = select_top_products(candidates)

    # 8. AI Product RDB에서 Frontend용 상세정보 조회
    products = await product_repository.get_recommendation_details(
        product_ids=[product.id for product in selected]
    )

    # 8. Backend에 전달할 결과 구성
    return build_recommendation_response(
        products=products
    )
```

## 5.3 찜 기반 Recommendation Pipeline

```python
async def recommend_from_wishlist(product_ids):

    # 1. 최근 찜 상품 정보 조회
    wishlist_products = await product_repository.get_many(product_ids)

    # 2. 최빈 색상 / 최빈 카테고리 계산
    favorite_color = find_most_common_color(wishlist_products)
    favorite_category = find_most_common_category(wishlist_products)

    # 3. 각 기준에 해당하는 찜 상품만 선별
    color_products = filter_by_color(wishlist_products, favorite_color)
    category_products = filter_by_category(wishlist_products, favorite_category)

    # 4. 각 그룹의 상품 설명을 비교해 공통 특징 및 검색 Query 생성
    color_query = await build_common_feature_query(color_products)
    category_query = await build_common_feature_query(category_products)

    # 5. 검색 Query Embedding 생성
    color_vector = await embedding_model.embed(color_query)
    category_vector = await embedding_model.embed(category_query)

    # 6. 상품 설명 기반 Vector 유사도 검색
    color_candidates = await vector_db.search(
        vector=color_vector
    )
    category_candidates = await vector_db.search(
        vector=category_vector
    )

    # 7. 후보 통합 후 기존 찜 상품 / 중복 상품 제거
    selected = select_wishlist_recommendations(
        color_candidates=color_candidates,
        category_candidates=category_candidates,
        exclude_ids=product_ids
    )

    # 8. AI Product RDB에서 Frontend용 상세정보 조회
    products = await product_repository.get_recommendation_details(
        product_ids=[product.id for product in selected]
    )

    # 9. 개인화 LLM comment 생성
    for product in products:
        product.llm_comment = await generate_recommendation_reason(
            wishlist_products=wishlist_products,
            product=product
        )

    # 10. 상품명, 색상, 가격, 이미지 URL, LLM comment, 구매 링크 반환
    return build_recommendation_response(products)
```

개인화 추천 이유 생성을 위한 Prompt 예시는 다음과 같다.

```python
def build_recommendation_prompt(preference, product):

    return f"""
    사용자의 최근 찜 상품을 분석한 취향:
    {preference}

    추천 후보 상품의 특징:
    {product.description}

    위 상품이 사용자의 취향과 어떤 점에서 관련되어 있는지
    간결한 개인화 LLM comment를 작성한다.
    """
```

## 5.4 Image Processing Pipeline

```python
async def process_body_image(image):

    # 1. 이미지 검증
    validation = await validate_body_image(image)

    if not validation.pass_:
        return {
            "pass": False,
            "reason": validation.reason
        }

    # 2. 가상피팅용 전처리
    processed_image = await preprocess_image(image)

    # 3. 전처리 완료 이미지 반환
    return processed_image
```

검증과 전처리를 Virtual Fitting Module 내부에서 수행하지 않고 별도의 Image Processing 단계로 분리함으로써 가상피팅 모델은 검증된 입력을 받는다는 전제를 가질 수 있다.


## 5.5 Virtual Fitting Pipeline

```python
async def create_fitting(request):

    # 1. 상품 정보 조회
    products = await product_repository.get_many(
        request.product_ids
    )

    # 2. 상의 / 하의 구분
    fitting_input = build_fitting_input(
        user_image=request.user_image,
        products=products
    )

    # 3. 가상피팅 모델 실행
    result = await fitting_model.generate(
        fitting_input
    )

    # 4. 완료된 가상피팅 이미지를 기반으로 LLM 결과 생성
    llm_result = await generate_fitting_comment(
        result_image_url=result.image_url,
        products=products
    )

    # 5. 최종 결과 구성
    return {
        "result_image_url": result.image_url,
        "llm_title": llm_result.title,
        "llm_comment": llm_result.comment
    }
```

## 5.6 v2~v3 비동기 Virtual Fitting

```python
async def create_async_fitting(request):

    products = await product_repository.get_many(
        request.product_ids
    )

    fitting_input = build_fitting_input(
        request.user_image_url,
        products
    )

    # Pruna AI API 비동기 작업 생성
    task = await runware.create_async_task(
        fitting_input
    )

    # Backend fitting_id와 Pruna AI API taskUUID 연결
    await task_repository.save(
        fitting_id=request.fitting_id,
        task_uuid=task.task_uuid,
        callback_url=request.callback_url
    )

    # 가상피팅 완료 이미지는 Webhook 수신 후 LLM 입력으로 사용한다.
    return {
        "fitting_id": request.fitting_id,
        "status": "PROCESSING"
    }
```

Webhook 결과는 별도의 Webhook / Result Module에서 처리한다.

```python
async def handle_runware_webhook(webhook):

    # 1. 중복 Webhook 확인
    if await task_repository.is_processed(webhook.task_uuid):
        return

    # 2. 기존 작업 조회
    task = await task_repository.get_by_task_uuid(
        webhook.task_uuid
    )

    # 3. 결과 상태 처리
    if webhook.succeeded:
        fitting_result = webhook.output
    else:
        fitting_result = await execute_fallback(task)

    # 4. 완료된 가상피팅 이미지를 기반으로 LLM 결과 생성
    llm_result = await generate_fitting_comment(
        result_image_url=fitting_result.image_url
    )

    # 5. 최종 결과 구성
    result = combine_result(
        fitting_result,
        llm_result
    )

    # 6. Backend Webhook
    await backend_webhook.send(
        url=task.callback_url,
        fitting_id=task.fitting_id,
        result=result
    )

    # 7. 완료 처리
    await task_repository.mark_processed(
        webhook.task_uuid
    )
```

v2와 v3의 fallback 부분은 다음과 같이 분리할 수 있다.

```python
async def execute_fallback(task):

    if SERVICE_VERSION == "v2":
        return await runware.generate_sync(
            task.fitting_input
        )

    if SERVICE_VERSION == "v3":
        return await idm_vton.generate(
            task.fitting_input
        )
```

---

# 6. 예상 병목 및 고려사항

멀티스텝 구조에서는 여러 모델과 데이터 저장소를 순차적으로 호출하므로 일부 단계가 전체 응답 시간을 증가시키는 병목이 될 수 있다. \
또한 외부 서비스 호출과 비동기 처리 과정에서는 실패 상황과 상태 관리에 대한 별도의 고려가 필요하다.

## 6.1 예상 병목

### LLM 응답 지연

Chat, 찜 기반 추천 이유 생성, 가상피팅 코멘트 생성 과정에서 LLM을 호출하므로 응답 생성 시간이 전체 처리 시간에 영향을 줄 수 있다.\
특히 Chat에서는 이전 대화 문맥이 길어질수록 LLM 입력 크기가 증가하여 응답 지연이 커질 수 있다.

> 대응 방안
- Chat 응답은 SSE 스트리밍으로 전달하여 체감 대기시간을 줄인다.
- 불필요하게 긴 대화 문맥이 전달되지 않도록 LangGraph State와 Prompt 구성을 관리한다.

### Vector DB 검색

검색 기반 추천에서는 색상, 카테고리, 가격, 품절 상태 등의 명시 조건을 metadata filter로 적용한 뒤 Vector 유사도 검색을 수행한다.\
찜 기반 추천에서는 색상과 카테고리를 기준으로 분석 대상 찜 상품을 먼저 선별하고, 선별된 상품 설명의 공통 특징을 기반으로 Vector 유사도 검색을 수행한다.\
검색 후보가 많아지면 추천 응답 시간이 길어질 수 있다.

> 대응 방안
- 검색 기반 추천에서는 필요한 metadata filter를 검색 단계에서 적용한다.
- Vector 검색 결과의 Top-K 개수를 적절히 제한한다.

### 가상피팅 모델 추론 시간

가상피팅 이미지 생성은 Chat이나 추천보다 처리 시간이 길기 때문에 전체 파이프라인에서 가장 큰 병목이 될 가능성이 높다.\
v1의 동기 방식에서는 이미지 생성이 완료될 때까지 Backend와 AI Server의 HTTP 연결을 유지해야 하므로 timeout과 서버 리소스 점유 문제가 발생할 수 있다.

> 대응 방안
- v2부터 Pruna AI API 비동기 방식과 Webhook 구조를 사용하여 요청 접수와 결과 전달을 분리한다.
- 가상피팅 이미지 생성과 LLM 코멘트 생성 사이의 선후관계를 명확히 하여, 가상피팅 완료 이미지를 기반으로 llm_title, llm_comment를 생성한다.

## 6.2 운영 및 안정성 고려사항

### 외부 서비스 실패 대응

Pruna AI API와 같은 외부 서비스의 오류가 발생하면 가상피팅 결과를 생성하지 못할 수 있다.

> 이를 대비하여
- v2에서는 Pruna AI API 비동기 실패 시 Pruna AI API 동기 방식으로 fallback한다.
- v3에서는 Pruna AI API 비동기 실패 시 로컬 IDM-VTON으로 fallback한다.
즉, 이 항목은 처리 속도의 병목보다는 외부 서비스 장애에 대한 안정성 고려사항에 해당한다.

### 비동기 작업 상태 관리

v2~v3에서는 최초 가상피팅 요청과 최종 결과 수신 시점이 다르므로 작업 상태를 별도로 관리해야 한다.

> 이를 위해 
- Backend의 fitting_id와 Pruna AI API의 taskUUID를 연결하여 저장한다.
- Webhook 수신 시 해당 작업을 조회하여 올바른 가상피팅 요청과 연결한다.
- 동일한 Webhook이 여러 번 전달될 가능성을 고려하여 중복 처리를 방지한다.
- Backend Webhook 전달 실패 시 재시도 정책을 적용한다.

---

# 7. 멀티스텝 구조 도입의 기대 효과

## 7.1 각 단계의 책임 명확화

대화 상태 관리, 검색, DB 조회, 이미지 검증, 모델 추론, 결과 전달을 각각 독립된 단계로 구분함으로써 하나의 함수나 모델에 지나치게 많은 책임이 집중되는 것을 방지할 수 있다.

## 7.2 모델 및 외부 서비스 교체 용이

각 모델을 독립된 단계로 호출하므로 특정 기술을 변경하더라도 전체 파이프라인을 다시 구현할 필요가 없다.

예를 들어 Pruna AI API를 다른 가상피팅 모델로 변경하거나 Vector DB 검색 방식을 변경해도 해당 단계를 중심으로 수정할 수 있다.

## 7.3 오류 위치 식별 용이

멀티스텝 구조에서는 다음과 같이 오류가 어느 단계에서 발생했는지 구분하기 쉽다.

| 기능 | 오류가 발생할 수 있는 단계 |
|---|---|
| 검색 기반 추천 | 사용자 조건 분석 → 검색 Query 구성 → Query Embedding 생성 → Vector DB Metadata Filter 적용 → Vector DB 유사도 검색 → 최종 상품 선정 → AI Product RDB 상품 상세정보 조회 → LLM comment 구성 |
| 찜 기반 추천 | 최빈 색상/카테고리 계산 → 대상 찜 상품 선별 → 상품 설명 비교 → 공통 특징 추출 → 검색 Query 구성 → Query Embedding 생성 → 설명 기반 Vector 유사도 검색 → 최종 상품 선정 → AI Product RDB 상품 상세정보 조회 → LLM comment 구성 |
| 가상피팅 | 상품 정보 조회 → Pruna AI API 요청 → Webhook 결과 처리 → Backend Webhook |

따라서 오류가 발생한 지점을 빠르게 파악할 수 있으며, 특정 단계만 수정하거나 재처리할 수 있어 장애 원인 분석과 유지보수가 용이해진다.

## 7.4 처리 방식 최적화

가상피팅 결과 이미지가 생성되어야 해당 이미지를 기반으로 `llm_title`, `llm_comment`를 생성할 수 있으므로, 가상피팅 이미지 생성과 LLM 결과 생성은 순차적으로 처리한다.

다만 v2~v3에서는 Pruna AI API의 이미지 생성 자체를 비동기 방식으로 처리하여 Backend와 AI Server가 장시간 HTTP 연결을 유지하지 않도록 한다.

이를 통해 단계 간 선후관계는 유지하면서도 장시간 실행되는 이미지 생성 작업을 비동기 처리하여 서비스 자원 점유와 timeout 위험을 줄일 수 있다.

## 7.5 서비스 요구사항과의 관련성

본 서비스는 다음과 같은 요구사항을 가진다.

- 이전 대화를 고려한 대화 제공
- 사용자 조건에 맞는 상품 검색
- 최근 찜 상품을 활용한 개인화 추천
- 가상피팅에 적합한 이미지 입력 보장
- 사용자 이미지와 상품 이미지를 활용한 가상피팅
- 장시간 이미지 생성 작업에 대한 안정적인 처리
- 가상피팅 결과와 자연어 코디 설명 제공

이러한 기능은 하나의 AI 모델 호출만으로 처리하기 어렵고, 각 기능에 특화된 모델, DB 및 외부 서비스를 조합해야 한다.

따라서 멀티스텝 AI 파이프라인 구조를 도입하는 것이 적절하다고 판단한다.

다만 모든 기능에 불필요하게 복잡한 체인을 적용하지 않는다.

Chat은 대화 상태 관리가 필요해서 LangGraph를 사용하지만, Recommendation / Image Processing / Virtual Fitting은 LangGraph나 LangChain 같은 오케스트레이션 프레임워크를 쓰지 않고 일반 함수 호출로 처리한다.

---

# 8. 정리

AI 기능의 특성에 따라 서로 다른 멀티스텝 파이프라인을 구성한다.

- **Chat**: LangGraph State 조회 → 문맥 구성 → LLM → SSE 스트리밍
- **검색 기반 추천**: 사용자 조건 분석 → 검색 Query 구성 → Query Embedding 생성 → Vector DB Metadata Filter 적용 → Vector DB 유사도 검색 → 최종 상품 선정 → AI Product RDB 상품 상세정보 조회 → 추천 결과 반환
- **찜 기반 추천**: 최빈 색상/카테고리 계산 → 해당 기준의 찜 상품 선별 → 상품 설명 비교 → 공통 특징 추출 → 검색 Query 구성 → Query Embedding 생성 → 설명 기반 Vector 유사도 검색 → 최종 상품 선정 → AI Product RDB 상품 상세정보 조회 → LLM comment 생성 → 추천 결과 반환
- **Image Processing**: 이미지 입력 → 검증 → 전처리 → 검증된 이미지 제공
- **Virtual Fitting**: 상품 정보 조회 → 입력 구성 → Pruna AI API 실행 → 가상피팅 이미지 생성 → 결과 이미지 기반 LLM 코디 정보 생성 → 결과 구성
- **v2~v3 비동기 가상피팅**: Pruna AI API 비동기 요청 → 작업 상태 관리 → Webhook → 결과 결합 → Backend Webhook
- **v3 fallback**: Pruna AI API 비동기 실패 → 로컬 IDM-VTON 실행

이처럼 각 기능을 목적에 맞는 여러 처리 단계로 분리함으로써 모델 및 외부 서비스 변경에 유연하게 대응하고, 오류 처리와 유지보수를 용이하게 하며, 장시간 실행되는 가상피팅 작업을 안정적으로 처리할 수 있다.
