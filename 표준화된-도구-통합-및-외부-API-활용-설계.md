# 1. 설계 목적

본 서비스는 대화, 상품 추천, 이미지 검증, 가상피팅 기능을 제공하기 위해 여러 외부 API와 데이터 저장소를 사용한다.

현재 주요 외부 의존성은 다음과 같다.

- OpenAI LLM API
- OpenAI Embedding API
- OpenAI API / Pruna AI API (Runware 제공)
- PostgreSQL
- PostgreSQL pgvector
- Local IDM-VTON
- Runware Webhook
- Backend Callback API
- Backend 가격 변동 알림 API

본 단계에서는 이러한 외부 도구와 서비스를 어떤 방식으로 연결할지 정리하고, 각 서비스의 역할과 호출 목적, 비용·성능·제약 조건, 내부 모듈화 및 확장 계획을 설계한다.

현재 서비스는 OpenAI, Pruna AI, PostgreSQL, PostgreSQL pgvector 등의 외부 도구와 서비스를 REST API, SDK, DB Client 방식으로 연동하며, 가상피팅 관련 OpenAI API와 Pruna AI API는 Runware를 통해 사용한다. MCP는 외부 도구 통합 방식 중 하나로 검토하였으며, 현재 서비스 구조에서는 기존 인터페이스 방식으로 요구사항을 충족할 수 있다고 판단하였다.

---

# 2. 현재 외부 도구 및 서비스 사용 시나리오

AI Server에서 외부 도구와 서비스를 사용하는 주요 시나리오는 다음과 같다.

| 구분 | 외부 도구 / 서비스 | 사용 위치 | 호출 목적 |
|---|---|---|---|
| LLM | OpenAI API | Chat, Recommendation, Virtual Fitting, Webhook / Result | 대화 응답 생성, 사용자 취향 분석, 개인화 추천 이유 생성, 가상피팅 완료 이미지 기반 `llm_title`, `llm_comment` 생성 |
| Embedding | `text-embedding-3-small` | Recommendation | 검색 Query 및 상품 설명을 vector로 변환하여 Vector DB 유사도 검색에 사용 |
| Vector Search | PostgreSQL pgvector | Recommendation | 상품 설명 embedding 기반 유사 상품 검색 및 metadata filter 적용 |
| 관계형 DB | PostgreSQL | Recommendation, Image Processing, Virtual Fitting | Backend DB와 분리된 AI DB로 사용하며, 상품 설명, `description_summary`, 색상, 카테고리, 가격, 이미지 URL 등의 AI용 상품 데이터 조회 및 저장 |
| 이미지 생성 | OpenAI API / Pruna AI API (Runware 제공) | Virtual Fitting | 가상피팅 이미지 생성 |
| 로컬 모델 | Local IDM-VTON | Virtual Fitting v3 fallback | Runware 비동기 실패 시 대체 가상피팅 수행 |
| 비동기 결과 수신 | Runware Webhook | Webhook / Result | Runware 비동기 가상피팅 작업 완료 결과 수신 |
| 결과 전달 | Backend Callback API | Webhook / Result | 비동기 가상피팅 최종 결과를 Backend에 전달 |
| 가격 변동 알림 | Backend 가격 변동 알림 API | 상품 데이터 갱신 처리 | 전체 상품 가격을 다시 확인한 뒤, 추천 이력이 있는 상품 중 가격이 변경된 상품만 정해진 최대 개수까지 Backend에 전달 |

검색 기반 상품 추천, 찜 기반 추천, 가상피팅의 대표 흐름은 다음과 같다.

```mermaid
flowchart LR

    subgraph REC["검색 기반 상품 추천"]
        direction TB

        R1[LangGraph State + 현재 message]
        R2[검색 조건 생성]
        R3[Query Embedding 생성]
        R4[PostgreSQL pgvector Metadata Filter + 유사도 검색]
        R5[Top 3 상품 선정]
        R6[PostgreSQL에서 description_summary 조회]
        R7[product_id / product_name / image_url / detail_page_url / color / llm_comment 반환]

        R1 --> R2
        R2 --> R3
        R3 --> R4
        R4 --> R5
        R5 --> R6
        R6 --> R7
    end

    subgraph WISH["찜 기반 상품 추천"]
        direction TB

        W1[최근 찜 상품 10개]
        W2[최빈 색상 / 카테고리 계산]
        W3[기준별 찜 상품 선별]
        W4[PostgreSQL에서 선별 상품 설명 조회]
        W5[OpenAI LLM 공통 특징 추출]
        W6[검색 Query 생성]
        W7[Query Embedding 생성]
        W8[PostgreSQL pgvector 설명 기반 유사도 검색]
        W9[기존 찜 상품 / 중복 제거]
        W11[PostgreSQL 상세정보 조회]
        W12[OpenAI LLM 개인화 comment 생성]

        W1 --> W2
        W2 --> W3
        W3 --> W4
        W4 --> W5
        W5 --> W6
        W6 --> W7
        W7 --> W8
        W8 --> W9
        W9 --> W11
        W11 --> W12
    end

    subgraph FIT["가상피팅"]
        direction TB

        F1[상품 정보 조회]
        F2[OpenAI API / Pruna AI API 가상피팅 실행<br/>Runware 제공]
        F3[가상피팅 완료 이미지 생성]
        F4[완료 이미지 기반 OpenAI LLM 호출]
        F5[llm_title / llm_comment 생성]
        F6[최종 결과 구성]

        F1 --> F2
        F2 --> F3
        F3 --> F4
        F4 --> F5
        F5 --> F6
    end

    REC ~~~ WISH
    WISH ~~~ FIT
```

> **찜 기반 추천 방식**
1. Backend가 전달한 최근 찜 상품 10개의 `product_id`를 기준으로 최빈 색상과 최빈 카테고리를 계산하고, 각 기준에 해당하는 찜 상품을 선별한다.
2. 선별된 상품의 설명을 PostgreSQL에서 조회한 뒤 OpenAI LLM을 이용해 반복적으로 나타나는 스타일·분위기·실루엣 등의 공통 특징을 추출하고 검색 Query를 생성한다.
3. 생성한 Query를 embedding하여 PostgreSQL pgvector에서 상품 설명 기반 Vector 유사도 검색을 수행한다. 찜 기반 추천에서는 색상·카테고리를 추천 상품의 metadata filter로 사용하지 않는다.
4. 검색 후보를 통합한 뒤 기존 찜 상품과 동일 `product_id` 중복을 제거한다.
5. 최종 추천 상품의 상세정보를 PostgreSQL에서 조회하고, 사용자 찜 선호 정보와 추천 상품 설명을 OpenAI LLM에 전달하여 개인화된 `llm_comment`를 생성한다.

> 외부 서비스의 사용 여부와 호출 순서는 AI Server 내부의 서비스 로직에서 결정한다.

---

# 3. MCP 도입 검토

MCP(Model Context Protocol)는 AI 모델과 외부 도구 및 데이터 소스의 연결 방식을 표준화하기 위한 프로토콜이다.

현재 서비스에서는 Chat, Recommendation, Virtual Fitting 등 기능별로 사용할 외부 서비스와 호출 순서가 이미 정의되어 있다. 따라서 현재 단계에서는 별도의 MCP Client / Server 구조를 추가하지 않고 REST API, SDK, DB Client를 이용한 연동 방식을 사용한다.

향후 외부 Tool의 수가 크게 증가하거나 LLM이 여러 Tool 중 필요한 기능을 동적으로 선택하고 조합하는 Agent 구조가 필요해질 경우 MCP 도입을 다시 검토한다.

---

# 4. 선택한 통합 방식

현재 서비스는 **REST API / SDK / DB Client 기반 통합 방식**을 사용한다.

외부 서비스별 세부 API 형식을 Service Module의 비즈니스 로직에서 직접 사용하지 않고, Client 또는 Repository를 통해 접근하도록 구성한다.

```mermaid
flowchart LR

    CHAT[Chat Module]
    REC[Recommendation Module]
    IMG[Image Processing Module]
    FIT[Virtual Fitting Module]
    RESULT[Webhook / Result Module]

    OPENAI[OpenAI]
    PGV[(PostgreSQL + pgvector)]
    PG[(PostgreSQL AI DB)]
    RUNWARE[Runware<br/>OpenAI API / Pruna AI API 제공]
    LOCAL[Local IDM-VTON]
    BE[Backend]

    CHAT -->|LLM Client| OPENAI

    REC -->|LLM / Embedding Client| OPENAI
    REC -->|Vector DB Client| PGV
    REC -->|Product Repository| PG

    IMG -->|Product Repository| PG

    FIT -->|Product Repository| PG
    FIT -->|Fitting API Client| RUNWARE
    FIT -->|LLM Client| OPENAI
    FIT -. v3 fallback .-> LOCAL

    RUNWARE -->|Webhook| RESULT
    RESULT -->|LLM Client| OPENAI
    RESULT -->|Callback Client| BE
```

| 구분 | 구성 요소 | 역할 | 연결 대상 |
|---|---|---|---|
| **Service Module** | Chat Module | 사용자 대화 처리, `chat_id` 기반 문맥 유지, LLM 응답 생성, SSE 스트리밍 | LLM Client |
| **Service Module** | Recommendation Module | 검색 기반 추천, 찜 기반 개인화 추천, 사용자 취향 분석, Vector DB 기반 유사 상품 검색, 최종 추천 상품 선정 및 개인화 추천 이유 생성 | LLM Client, Embedding Client, Vector DB Client, Product Repository |
| **Service Module** | Image Processing Module | 상품 이미지 및 사용자 전신 이미지 검증·전처리 | Product Repository |
| **Service Module** | Virtual Fitting Module | 상품 정보 조회, 가상피팅 요청, Runware에서 제공하는 OpenAI API / Pruna AI API 실행, fallback 처리, 완료 이미지 기반 `llm_title`·`llm_comment` 생성 | Product Repository, Fitting API Client, LLM Client, Local IDM-VTON |
| **Service Module** | Webhook / Result Module | Runware Webhook 수신, `taskUUID` 기반 작업 조회, 최종 결과 구성, Backend Callback | LLM Client, Backend Callback Client |
| **Integration** | LLM Client | OpenAI LLM API 호출 | OpenAI |
| **Integration** | Embedding Client | 검색 Query 및 상품 설명 embedding 생성 | OpenAI Embedding API |
| **Integration** | Vector DB Client | 벡터 유사도 검색과 metadata filter 처리 | PostgreSQL pgvector |
| **Integration** | Product Repository | Backend DB와 분리된 AI용 상품 정보 조회 및 저장 | PostgreSQL |
| **Integration** | Fitting API Client | Runware에서 제공하는 OpenAI API / Pruna AI API 호출 | Runware |
| **Integration** | Backend Callback Client | 비동기 가상피팅 최종 결과 전달 | Backend |
| **Integration** | Backend Price Change Client | 전체 상품 가격 갱신 후 추천 이력이 있는 가격 변동 상품 전송 | Backend 가격 변동 알림 API |

Service Module은 외부 서비스의 실제 요청 형식이나 DB Query를 직접 처리하지 않고 필요한 Client 또는 Repository를 호출한다.

---

# 5. 상용 API 사용 및 자체 모델 비교

## 5.1 선택한 외부 API와 사용 이유

현재 서비스에서는 OpenAI LLM API, OpenAI Embedding API와 Runware에서 제공하는 OpenAI API / Pruna AI API를 외부 API로 사용하고, Local IDM-VTON을 자체 실행 가능한 가상피팅 fallback 모델로 사용한다.

각 API 및 모델은 단순히 기능 제공 여부만으로 선택한 것이 아니라, 현재 서비스의 처리 방식과 초기 운영 환경, 향후 확장 가능성을 함께 고려하여 선택하였다.

### 1) OpenAI LLM API

OpenAI LLM API는 Chat, Recommendation, Virtual Fitting, Webhook / Result Module에서 공통으로 사용한다.

> **주요 사용 목적**

- 사용자와의 일반 대화 및 추천 관련 자연어 응답 생성
- 대화 문맥에서 사용자의 추천 조건과 의도 분석
- 찜 기반 추천에서 사용자 취향 분석 및 개인화 추천 이유(`reason`) 생성
- 가상피팅 완료 이미지를 기반으로 `llm_title`, `llm_comment` 생성

> **선택한 이유**

- 하나의 LLM API를 통해 텍스트 이해 및 생성뿐 아니라 이미지 입력을 이용한 분석까지 함께 처리할 수 있기 때문이다. 현재 서비스에서는 Chat의 자연어 응답과 Recommendation의 사용자 취향 분석뿐 아니라, 가상피팅 완료 이미지를 보고 코디명과 코멘트를 생성하는 기능도 필요하다. 따라서 기능별로 서로 다른 모델 서비스를 별도로 운영하는 것보다 하나의 LLM Client를 통해 공통으로 호출할 수 있는 구조가 서비스 구현과 유지보수에 유리하다.

- Chat에서는 사용자가 응답 생성을 기다리는 체감 시간을 줄이기 위해 SSE 스트리밍을 사용한다. 외부 LLM API를 사용하면 자체적으로 LLM 추론 서버와 스트리밍 서빙 환경을 구축하지 않고도 생성 결과를 순차적으로 전달하는 구조를 구성할 수 있다.

- 자체 LLM을 운영할 경우 모델 선정, GPU 확보, 모델 서빙, 동시 요청 처리, 버전 관리 등의 추가 운영 부담이 발생한다. 현재 프로젝트는 LLM 자체 개발보다 추천·가상피팅 서비스 로직 구현이 핵심이므로, 초기 단계에서는 상용 LLM API를 활용하는 것이 개발 속도와 운영 복잡도 측면에서 적합하다고 판단하였다.

---

### 2) OpenAI Embedding API (`text-embedding-3-small`)

OpenAI Embedding API는 Recommendation Module에서 상품 설명과 사용자 검색 Query를 vector로 변환하는 데 사용한다.

> 주요 사용 목적

- 검색 기반 추천의 사용자 Query Embedding 생성
- 상품 설명 Embedding 생성
- 찜 기반 추천에서 공통 특징으로 생성한 검색 Query의 Embedding을 이용한 유사 상품 검색
- PostgreSQL pgvector에서 의미적으로 유사한 상품을 검색하기 위한 vector 생성

> **선택한 이유**

- `text-embedding-3-small`은 기본 1536차원의 embedding vector를 제공하며, embedding 결과를 PostgreSQL pgvector와 같은 Vector DB에 저장하여 유사도 검색에 사용할 수 있다. 현재 서비스의 검색 대상은 상품 설명과 비교적 짧은 사용자 Query가 중심이므로, 초기 단계에서는 더 큰 embedding 모델을 사용하는 것보다 비용과 성능의 균형이 좋은 `text-embedding-3-small`을 사용하는 방향으로 설계하였다.

- 상품 embedding은 매 추천 요청마다 다시 생성하지 않고 상품 데이터 수집 또는 갱신 시 미리 생성하여 PostgreSQL pgvector에 저장한다. 실제 추천 요청에서는 사용자 Query에 대해서만 embedding을 생성하고 기존 상품 vector와 비교하므로, 반복적인 API 호출과 비용을 줄일 수 있다.

---

### 3) OpenAI API / Pruna AI API (Runware 제공)

가상피팅에는 Runware에서 제공하는 OpenAI API와 Pruna AI API를 사용한다.

현재 서비스에서는 사용자의 전신 이미지와 상품 이미지를 입력으로 전달하고, 가상피팅이 완료된 결과 이미지를 반환받는 역할을 담당한다.

> **선택한 이유**
- 가상피팅 모델 실행에 필요한 GPU 추론 인프라를 AI Server에서 직접 구축하고 운영하지 않아도 되기 때문이다. 가상피팅 모델은 일반적인 API 호출보다 연산량이 크고 GPU 자원이 필요하기 때문에, 자체 운영 시 GPU 서버 구축뿐 아니라 모델 로딩, 동시 요청 처리, 메모리 관리, 장애 복구, Scale-out까지 직접 관리해야 한다.

- 서비스 초기 단계에서는 실제 가상피팅 요청량을 정확히 예측하기 어렵다. 이 상황에서 GPU 서버를 상시 운영하면 요청이 적은 시간에도 인프라 비용이 계속 발생할 수 있다. 반면 Runware를 통해 제공되는 OpenAI API와 Pruna AI API를 이용하면 필요한 시점에 API를 호출하는 구조로 시작할 수 있어 초기 인프라 구축 부담을 낮출 수 있다.

- Runware는 OpenAI API와 Pruna AI API를 사용할 수 있도록 제공하며, 비동기 작업 완료 결과를 Webhook으로 전달할 수 있다. 이는 v2~v3에서 설계한 `OpenAI API / Pruna AI API 비동기 요청(Runware 제공) → Webhook → 결과 후처리 → Backend Callback` 구조와 잘 맞는다. 장시간 가상피팅 추론 동안 Backend와 AI Server의 HTTP 연결을 계속 유지하지 않고, 작업 완료 후 결과를 전달받을 수 있기 때문이다.

- Runware에서 제공하는 OpenAI API와 Pruna AI API 사이에서 가상피팅에 사용할 모델을 선택할 수 있다. Virtual Fitting Module이 외부 API 형식에 직접 의존하지 않고 `Fitting API Client`를 통해 호출하도록 구성하면, 향후 모델 ID나 요청 파라미터가 바뀌더라도 변경 범위를 해당 Client 중심으로 제한할 수 있다.

---

### 4) Local IDM-VTON

Local IDM-VTON은 Virtual Fitting v3에서 Runware를 통해 호출한 OpenAI API / Pruna AI API 비동기 처리가 실패했을 때 사용하는 fallback 모델이다.

IDM-VTON은 사람 이미지와 의류 이미지를 입력으로 받아 가상 착용 결과를 생성하는 Virtual Try-On 모델로, 로컬 GPU 환경에서 직접 추론할 수 있다.\
따라서 Runware와 같은 외부 API를 사용할 수 없는 상황에서도 AI Server 측에서 별도의 가상피팅 실행 경로를 확보할 수 있다.

> **선택한 이유**
- 운영 비용과 인프라 관리 부담 때문이다. 로컬 모델을 상시 서비스하려면 GPU 서버를 확보하고 모델 및 관련 전처리 모델을 배포해야 하며, GPU 메모리 관리와 동시 요청 처리, 모델 서버 장애 대응까지 팀에서 직접 담당해야 한다. 반면 fallback 용도로 사용하면 평상시에는 Runware를 이용하여 자체 GPU 사용량을 최소화하고, Runware 처리 실패와 같은 특정 상황에서만 로컬 모델을 실행할 수 있다. 

- 코드와 추론 환경을 직접 관리할 수 있기 때문에 향후 서비스 요구사항에 따라 전처리 방식, 입력 이미지 규칙, 추론 파라미터 등을 자체적으로 조정할 수 있다는 장점이 있다. 이후 서비스 트래픽이 충분히 증가하여 Runware API 비용이 자체 GPU 운영 비용보다 커지는 시점이 온다면, Local 모델의 역할을 fallback에서 일부 기본 처리 경로로 확대하는 방안도 검토할 수 있다.

---

### 선택 기준 정리

| API / 모델 | 선택의 핵심 이유 |
|---|---|
| OpenAI LLM API | 텍스트·이미지 기반 분석과 자연어 생성을 하나의 API 계열로 처리할 수 있어 Chat, Recommendation, Virtual Fitting 후처리에 공통 활용하기 적합함 |
| OpenAI Embedding API | 상품 설명과 사용자 Query를 의미 기반 vector로 변환하여 PostgreSQL pgvector semantic search에 활용할 수 있고, `text-embedding-3-small`은 초기 서비스에서 비용과 검색 성능의 균형을 맞추기 적합함 |
| OpenAI API / Pruna AI API (Runware 제공) | 가상피팅 GPU 추론 인프라를 직접 운영하지 않고 API로 사용할 수 있으며, 비동기 작업과 Webhook 구조가 현재 v2~v3 가상피팅 파이프라인과 잘 맞음 |
| Local IDM-VTON | Runware 장애 시 외부 서비스와 독립적인 fallback 경로를 제공하고, 향후 트래픽 증가 시 자체 GPU 기반 처리 비중을 확대할 수 있는 확장 가능성을 제공함 |

---

## 5.2 비용·성능·제약 조건 비교

| 항목 | OpenAI | OpenAI API / Pruna AI API (Runware 제공) | Local IDM-VTON |
|---|---|---|---|
| **주요 사용 목적** | 대화, 추천 조건·취향 분석, 추천 이유, embedding, 가상피팅 결과 설명 | 가상피팅 이미지 생성 | v3 가상피팅 fallback |
| **비용 구조** | API 호출량과 입력·출력 사용량에 따라 비용 증가 | 가상피팅 요청량과 모델 사용량에 따라 API 비용 증가 | GPU 서버 구축·운영 비용 발생 |
| **초기 인프라 비용** | 낮음 | 낮음 | 높음 |
| **자체 GPU 필요 여부** | 없음 | 없음 | 필요 |
| **성능 측면 장점** | 별도 모델 서빙 없이 다양한 LLM·Embedding 기능을 바로 사용 가능 | 가상피팅 추론 인프라를 직접 운영하지 않아도 됨 | 자체 환경에서 모델 실행을 직접 제어 가능 |
| **성능 측면 제약** | 네트워크 및 외부 API 응답 지연의 영향을 받음 | 가상피팅 추론 시간과 외부 네트워크 지연의 영향을 받음 | GPU 성능과 서버 자원에 따라 추론 시간이 달라짐 |
| **운영 부담** | 낮음 | 낮음 | 높음 |
| **확장 방식** | 외부 API가 인프라 확장 대부분을 담당 | 외부 서비스가 추론 인프라 확장 담당 | 요청량 증가 시 직접 GPU Scale-out 필요 |
| **외부 서비스 의존성** | 있음 | 있음 | 없음 |
| **주요 제약 조건** | 호출량 증가에 따른 비용, Rate Limit, 외부 장애 영향 | 호출 비용, 외부 장애, API 및 모델 제약 | GPU 확보, 배포·운영 복잡도, 자원 관리 필요 |
| **현재 서비스에서의 판단** | 자체 LLM·Embedding 운영보다 초기 개발 및 운영에 적합 | 초기 가상피팅 기본 경로로 적합 | 기본 경로보다는 장애 대응용 fallback에 적합 |

현재 서비스 초기 단계에서는 자체 LLM이나 가상피팅 GPU 인프라를 직접 구축하는 것보다 OpenAI와 Runware에서 제공하는 OpenAI API / Pruna AI API를 사용하는 것이 개발 및 운영 부담 측면에서 유리하다.

특히 가상피팅은 요청량이 충분히 확보되지 않은 상태에서 GPU 서버를 상시 운영하면 유휴 비용이 발생할 수 있으므로 Runware에서 제공하는 OpenAI API / Pruna AI API를 기본 경로로 사용한다.

다만 외부 가상피팅 API의 비동기 처리 실패에 대비해 v3에서는 Local IDM-VTON을 fallback으로 사용한다.

```mermaid
flowchart LR
    RUN[OpenAI API / Pruna AI API Async<br/>Runware 제공] -->|성공| RESULT[가상피팅 완료 이미지]
    RUN -->|실패| LOCAL[Local IDM-VTON]
    LOCAL --> RESULT
    RESULT --> LLM[OpenAI LLM]
    LLM --> FINAL[llm_title / llm_comment + 최종 결과]
```

---

# 6. 현재 인터페이스 설계 및 확장 계획

## 6.1 현재 인터페이스 설계

외부 서비스 호출 코드를 각 Service Module에 직접 작성하지 않고 Client 또는 Repository 형태로 분리한다.

```mermaid
flowchart TB

CHAT[Chat Module]
REC[Recommendation Module]
IMG[Image Processing Module]
FIT[Virtual Fitting Module]
RESULT[Webhook / Result Module]

LLM[LLM Client]
EMB[Embedding Client]
VDB[Vector DB Client]
PRODUCT[Product Repository]
RUN[Fitting API Client]
CALLBACK[Backend Callback Client]
PRICE[Backend Price Change Client]

OPENAI[OpenAI]
PGV[(PostgreSQL + pgvector)]
PG[(PostgreSQL AI DB)]
RUNWARE[Runware<br/>OpenAI API / Pruna AI API 제공]
BE[Backend]

CHAT --> LLM

REC --> LLM
REC --> EMB
REC --> VDB
REC --> PRODUCT

IMG --> PRODUCT

FIT --> LLM
FIT --> PRODUCT
FIT --> RUN

RESULT --> LLM
RESULT --> CALLBACK
PRODUCT --> PRICE

LLM --> OPENAI
EMB --> OPENAI
VDB --> PGV
PRODUCT --> PG
RUN --> RUNWARE
CALLBACK --> BE
PRICE --> BE
```

각 연결의 역할은 다음과 같다.

- `LLM Client` → Chat, Recommendation, Virtual Fitting, Webhook / Result Module에서 공통으로 사용하며 OpenAI LLM 요청을 담당한다.
- `Embedding Client` → Recommendation Module에서 사용하며 OpenAI Embedding 요청을 담당한다.
- `Vector DB Client` → Recommendation Module에서 사용하며 PostgreSQL pgvector의 metadata filter 및 vector 유사도 검색을 담당한다.
- `Product Repository` → Recommendation, Image Processing, Virtual Fitting Module에서 공통으로 사용하며 Backend DB와 분리된 PostgreSQL AI DB의 상품 데이터 조회 및 저장을 담당한다.
- `Fitting API Client` → Virtual Fitting Module에서 사용하며 Runware에서 제공하는 OpenAI API / Pruna AI API 가상피팅 요청을 담당한다.
- `Backend Callback Client` → Webhook / Result Module에서 사용하며 비동기 가상피팅 최종 결과를 Backend에 전달한다.
- `Backend Price Change Client` → 전체 상품 가격 갱신 후 추천 이력이 있는 가격 변동 상품만 정해진 최대 개수까지 Backend의 가격 변동 알림 API로 전달한다.

이와 같이 Service Module은 외부 서비스의 세부 요청 형식이나 데이터 접근 방식을 직접 처리하지 않고, 필요한 Client 또는 Repository를 통해 외부 서비스에 접근한다.

이를 통해 OpenAI 요청 형식, PostgreSQL pgvector 검색 방식, PostgreSQL Query, 가상피팅 API Request Body 등의 세부 구현을 Service Module의 비즈니스 로직과 분리할 수 있다. 또한 동일한 외부 서비스를 여러 Service Module에서 사용하는 경우에도 공통 Client 또는 Repository를 재사용할 수 있다.

---

## 6.2 주요 서비스 호출 흐름

### 검색 기반 추천

```mermaid
flowchart LR
    A[검색 조건 구성]
    B[Embedding Client]
    C[OpenAI Embedding]
    D[Vector DB Client]
    E[PostgreSQL pgvector<br/>Metadata Filter + Similarity Search]
    F[Top-K product_id]
    G[Product Repository]
    H[PostgreSQL]
    I[최종 추천 결과]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

PostgreSQL의 pgvector는 유사한 상품을 찾는 역할을 담당하고, PostgreSQL의 관계형 데이터는 해당 상품의 실제 상세정보를 조회하는 역할을 담당한다.

### 찜 기반 추천

```mermaid
flowchart LR
    A[최근 찜 상품 10개]
    B[최빈 색상 / 카테고리 계산]
    C[기준별 찜 상품 선별]
    D[Product Repository]
    E[PostgreSQL에서 선별 상품 설명 조회]
    F[LLM Client]
    G[OpenAI 공통 특징 추출]
    H[검색 Query 생성]
    I[Embedding Client]
    J[OpenAI Query Embedding]
    K[Vector DB Client]
    L[PostgreSQL pgvector 설명 기반 유사도 검색]
    M[기존 찜 / product_id 중복 제거]
    O[Product Repository]
    P[PostgreSQL 상세정보 조회]
    Q[LLM Client]
    R[OpenAI 개인화 llm_comment 생성]
    S[product_id / product_name / image_url / detail_page_url / color / llm_comment 반환]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M --> O --> P --> Q --> R --> S
```

찜 기반 추천에서는 최근 찜 상품에서 최빈 색상과 최빈 카테고리를 계산한 뒤, 각 기준에 해당하는 찜 상품을 선별하고 해당 상품들의 설명을 비교하여 공통 특징을 추출한다.

추출한 공통 특징으로 검색 Query를 생성하고 이를 embedding하여 PostgreSQL pgvector에서 상품 설명 기반 Vector 유사도 검색을 수행한다. 이후 기존 찜 상품과 동일 `product_id` 중복을 제거한다.

남은 후보는 PostgreSQL에서 상세정보를 조회한다. 최종 추천 상품에 대해서는 사용자 찜 선호 정보와 추천 상품 설명을 OpenAI LLM에 전달하여 개인화된 `llm_comment`를 생성한다.

### 비동기 가상피팅

```mermaid
sequenceDiagram
    participant BE as Backend
    participant FIT as Virtual Fitting Module
    participant RW as Runware<br/>OpenAI API / Pruna AI API
    participant RESULT as Webhook / Result Module
    participant LOCAL as Local IDM-VTON
    participant LLM as OpenAI LLM

    BE->>FIT: 비동기 가상피팅 요청
    FIT->>RW: OpenAI API / Pruna AI API Async 요청
    FIT-->>BE: 202 Accepted

    RW-->>RESULT: 완료 Webhook

    alt 외부 가상피팅 API 성공
        RESULT->>RESULT: 완료 이미지 확인
    else 외부 가상피팅 API 실패 (v3)
        RESULT->>LOCAL: fallback 실행
        LOCAL-->>RESULT: 가상피팅 결과 이미지
    end

    RESULT->>LLM: 완료 이미지 전달
    LLM-->>RESULT: llm_title / llm_comment
    RESULT-->>BE: 최종 결과 Callback
```

---

## 6.3 확장 계획

외부 서비스 호출 코드를 Client / Repository 단위로 분리하여 향후 교체와 확장이 가능하도록 한다.

예를 들어 현재 OpenAI를 사용하다가 다른 LLM Provider가 추가되더라도 Chat이나 Recommendation Module의 전체 로직을 변경하지 않고 LLM Client의 구현을 변경하거나 확장할 수 있다.

```mermaid
flowchart LR
    MODULE[Chat / Recommendation Module]
    CLIENT[LLM Client]
    OPENAI[OpenAI]
    OTHER[Other LLM Provider]

    MODULE --> CLIENT
    CLIENT --> OPENAI
    CLIENT -. 향후 확장 .-> OTHER
```

Vector 검색은 현재 PostgreSQL의 pgvector를 사용하며, 향후 다른 Vector 검색 방식이 필요해지더라도 Recommendation Module의 검색 흐름은 유지하고 Vector DB Client 구현을 변경하는 방식으로 대응할 수 있다.

가상피팅도 Runware에서 제공하는 OpenAI API / Pruna AI API 외에 새로운 외부 API가 추가되면 Virtual Fitting Module 전체를 변경하기보다 Fitting API Client를 확장하는 방향으로 대응한다.

향후 외부 Tool 수가 크게 증가하거나 LLM이 여러 Tool 중 필요한 기능을 직접 선택하고 조합해야 하는 Agent 구조가 필요해지면 MCP 도입을 다시 검토한다.

---

# 7. 선택한 통합 방법이 서비스에 미치는 영향

| 항목 | 영향 |
|---|---|
| **확장성** | 외부 API와 DB 접근 코드를 Client / Repository로 분리하여 새로운 LLM, Vector DB, 가상피팅 API가 추가되어도 기존 Service Module의 변경 범위를 줄일 수 있다. |
| **유지보수성** | 외부 서비스별 요청 형식과 응답 처리를 해당 Client에 모아두므로 외부 API 변경 시 수정 범위를 제한할 수 있다. 예를 들어 Runware에서 제공하는 OpenAI API / Pruna AI API 요청 형식이 변경되어도 Fitting API Client를 중심으로 수정할 수 있다. |
| **비용 효율성** | 서비스 초기에는 OpenAI와 Runware에서 제공하는 OpenAI API / Pruna AI API를 사용하여 자체 LLM 및 GPU 인프라 구축 비용을 줄인다. 요청량이 증가하면 외부 API 비용과 자체 GPU 운영 비용을 비교하여 Local 모델 비중 확대 여부를 검토할 수 있다. |
| **서비스 안정성** | Runware에서 제공하는 OpenAI API / Pruna AI API를 기본 경로로 사용하면서 v3에서는 Local IDM-VTON을 fallback으로 두어 외부 가상피팅 서비스 장애 시에도 대체 실행 경로를 확보한다. |

---

# 8. 정리

현재 서비스는 OpenAI, Pruna AI, PostgreSQL, PostgreSQL pgvector, Local IDM-VTON 등의 외부 도구와 서비스를 REST API, SDK, DB Client 방식으로 연동하며, 가상피팅용 OpenAI API와 Pruna AI API는 Runware를 통해 사용한다.

각 외부 서비스의 역할은 다음과 같다.

| 외부 서비스 | 역할 |
|---|---|
| OpenAI | LLM 및 Embedding |
| PostgreSQL | Backend DB와 분리된 AI Product Data 저장 및 조회 |
| PostgreSQL pgvector | Vector Search 및 Metadata Filter |
| OpenAI API / Pruna AI API (Runware 제공) | 기본 가상피팅 |
| Local IDM-VTON | v3 가상피팅 fallback |
| Runware Webhook | 비동기 가상피팅 결과 수신 |
| Backend Callback | 비동기 최종 결과 전달 |
| Backend 가격 변동 알림 API | 추천 이력이 있는 가격 변동 상품 전달 |

외부 서비스 호출 코드는 Client 또는 Repository로 분리하여 Service Module이 각 외부 서비스의 세부 요청 형식과 데이터 접근 방식에 직접 의존하지 않도록 구성한다.

이를 통해 외부 API 변경이나 새로운 Provider 추가 시 기존 비즈니스 로직의 변경 범위를 줄이고, 서비스의 확장성·유지보수성·비용 효율성을 확보한다.