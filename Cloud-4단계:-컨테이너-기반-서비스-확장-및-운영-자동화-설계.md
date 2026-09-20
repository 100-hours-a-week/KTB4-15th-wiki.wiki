> # 컨테이너 기반 서비스 확장 및 운영 자동화 설계

<details><summary><h2>1. 서비스 성장 상황 및 예상 Traffic 정의</h2></summary>
<h3>1-1. 성장 상황 가정</h3>
<p>2026년 4월 기준 국내 패션 전문몰 앱 MAU</p>

앱 | MAU
-- | --
에이블리 | 960~980만
올리브영 | 880만
무신사 | 740만
지그재그 | 411만
퀸잇 | 321만
29CM | 189만
화해·아이디어스·W컨셉 등 | 100만+

LookDDak → 대화형 쇼핑 에이전트 및 2030 남성 타겟팅한 서비스

- **비슷한 포지셔닝 서비스 — 퀸잇**
    
    https://asan-aer.org/%ed%8c%ac%eb%8d%b0%eb%af%b9-%ec%8b%9c%eb%8c%80%ec%97%90-%eb%b8%8c%eb%9e%9c%eb%93%9c%ec%9d%98-%ec%9e%90%eb%a6%ac%eb%a5%bc-%ec%b0%be%eb%8b%a4-%ed%80%b8%eb%93%a4%ec%9d%b4-%ec%a3%bc%ec%9d%b8%ea%b3%b5/
    
    https://www.kakao.vc/blog/3040-male-fashion-platform-athler
    
    - 4050 여성 대상 패션앱 → 코로나 시절 출시해 현재 MAU 321만 달성
    - 출시 18개월 만인 2022년에 MAU 100만 달성
    - 좁은 타겟층을 노린다는 점에서 유사 → **Niche Vertical: 특정 산업이나 소규모 집단(니치)의 세부적인 수요를 정밀하게 겨냥하는 특화된 사업 전략**

현재 LookDDak 서비스는 v2 배포 시 랭킹 기능을 도입해 다른 사람이 뭘 찜했는지 보여줌으로써 서비스에 더 오래 체류하게 만들며, 찜 알림 및 찜 목록 기반 추천으로 서비스에 고착화되는 유저가 많아져 100만 MAU에 도달한다는 가정을 세웠다.
    

### 1-2. 100만 MAU의 DAU 계산

**찜 목록 기반 추천 기능 추가 → “찜 기능이 재방문을 끌어올린다”**

- 쇼핑은 스낵 콘텐츠처럼 소비된다 — 출근길, 자기전에 습관적으로 열어보다 바쁜 일 생기면 미련 없이 나가고, **찜 목록은 그 사람을 다시 불러들이는 장치 느낌**
    
    → 현재 우리 페르소나가 출퇴근길에 필요한 옷을 사기 위해 패션앱을 키지만, 지쳐서 닫아버림
    
    → 앱을 여는 트리거 자체(출퇴근길 습관)는 유지되고, 다만 예전엔 "필요할 때만" 열었다면 이제는 찜 목록 추천이 "필요 없어도 열어볼 이유"를 하나 더 만들어준다
    
    https://brunch.co.kr/@meme-gwanguh/3https://brunch.co.kr/@meme-gwanguh/3
    

**보통 이커머스의 DAU/MAU 비율은 15~30%정도**
    
    https://contents.fairytech.ai/2026/05/01/dau-mau-ratio-monetization-potential/
    
- 현재 페르소나는 "앱을 여는 행위" 자체에 거부감이 있는 사람이 아니라 **"비교하고 고민하는 과정"에 거부감**이 있는 사람
- 찜 목록 효과
    - 찜 목록 기반 추천 기능에 따른 상승 효과는 우리 앱을 일정 기간 이상 쓴 유저 집단에서만 작동할 것이라는 예상

따라서 MAU의 15~30%의 정도 비율중, 찜 목록 기반 추천 + 패션에 어느정도 관심있는 페르소나라는 가정에 기반하며, 2030 직장인 타깃층의 출퇴근길 탐색성 사용을 가정해 MAU 중 DAU가 차지하는 비율을 20%(신규+기존 유저가 섞인 평균)로 가정했다.

**MAU 100만+ DAU 20만+**

### 1-3. 성장 방향 예측

**애슬러**라는 유사한 방향의 서비스를 살펴보면,

https://www.kakao.vc/blog/3040-male-fashion-platform-athler

> ”커머스 비즈니스는 고객을 효율적으로 확보하고, 반복 구매를 통해 수익을 극대화하는 구조인데요. 이 관점에서 40대 남성은 매우 매력적인 특성을 가진 집단입니다. **경제적 여력은 충분하고, 돈보다 시간을 더 소중히 여기죠**. 한 번 고객으로 유입되면 이탈률이 낮고, 객단가와 재구매 빈도가 모두 높아 LTV가 가장 높은 집단으로 성장할 가능성이 큽니다. 이런 이유로 40대 남성을 핵심 소비자층으로 삼게 되었습니다.”

→ 핵심 타깃층의 연령대가 비슷

→ 퀸잇의 남성판

- 18개월만에 MAU 100만 달성 — 남성 대상 패션 서비스 또한 여성 대상 패션 앱과 동일하게 비슷한 기간 내에 100만 MAU에 도달했다.

https://v.daum.net/v/yKpajxMVZd

https://www.sedaily.com/article/20009155

https://demoday.co.kr/funding/insights/79

- 보수적 시나리오(퀸잇 패턴): 100만 이후 1년 정도에 MAU +85%, 이후 성숙기엔 연 20~40%대로 완만해짐
- 공격적 시나리오(애슬러 패턴): 100만 이후 1년 정도에 MAU +200%대 — 아직 투자유치(시리즈B)와 맞물린 고성장기
    
    → 연에 30%의 성장을 한다고 가정
    
    → 두 사례 다 투자유치·마케팅 자금 투입과 성장이 맞물려 있는 상황
    
    → 타깃층이 애슬러 보다 어린 2030 ‘남성’이라는 특성 — 동일하게 한번 정착하면 고착화되는 경향
    

단순히 MAU 100만에서 끝나는 구조가 아닌, 확장성을 고려한 설계가 필요할 것이라는 예상

### 1-4. RPS  / QPS 계산

#### 1. RPS

- 신규 유저의 평균 API 요청 횟수 = 56.25회 (대다수 70%)
- 재방문 유저(30%)
    - 세션의 길이가 신규 유저보다 짧다. (2배)
    - 목적 지향적이다. 따라서 서비스에서 원하는 기능을 이용하고 빠르게 나간다.
    - 이중 찜 목록 기능을 사용하는 유저의 비율
    - = 28.125회
- 56.25 × 70% + 28.125 × 30% = 41.8125회 = 기존 대비 **74.3%**
- `41.8125 × 200,000 = 8,362,500`  하루 전체 API 호출 횟수
- `8,362,500 / 86,400 = 96`  - 하루 평균 RPS
- Peak RPS (Peak 시간대, 계절형 traffic spike)
    - `96 × 5 × 1.4 = 480` = **672 RPS**

#### 2. QPS

- 기존 RPS = 3.9 → 672 (172배)
- 이에 따른 QPS 계산 시 → `9.5 × 172 = 1634` = **1634 QPS**

재방문자는 세션의 길이가 짧다.

https://www.peasy.nu/blog/session-duration-whats-good-for-ecommerce

전자상거래 재방문 비율 30% 근거

https://www.opensend.com/post/new-vs-returning-visitors-statistics-ecommerce

</details>


<details><summary><h2>2. 기존 인프라의 한계</h2></summary>
<p>기존 인프라는 t3.medium 인스턴스를 사용하여 백엔드를 서빙하고 있다. 또한 최대 병목지점인 DB의 경우 db.t3.micro 를 사용하고 있다.</p>

종류 | 인스턴스 | vCPU | RAM
-- | -- | -- | --
BE, AI BE | t3.medium | 2 | 4GB
DB | t3.micro | 2 | 1GB

<details><summary><h2>2.1. 기존 DB 한계</h2></summary>

## V1 DB(RDS) 한계지점 파악

현재 v1 기준 RDS db.t3.micro를 사용중이며, 이 스펙에서의 한계지점 분석은 다음과 같다.

*사양 — 2vCPU, RAM 1GB

*현재 ERD(추후 변경 가능)


### 1-1.  데이터 크기 추정

- Buffer pool(InnoDB가 자주 쓰는 데이터와 인덱스를 RAM에 올려두는 공간)에 얼만큼의 데이터가 들어가는가?
    
    > **“자주 쓰는 데이터와 인덱스가 버퍼 풀 안에 들어가는가?”**
    
1. **Buffer Pool 크기**
    
    MySQL 8.4에서 버퍼풀 계산 방식:
    
    | 감지된 서버 메모리 | 버퍼 풀 크기 |
    | --- | --- |
    | 1GB 미만 | 128MB |
    | 1GB ~ 4GB | 감지된 서버 메모리 × 0.5 |
    | 4GB 초과 | 감지된 서버 메모리 × 0.75 |
    
    https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html
    
    | 인스턴스 | RAM | MySQL 8.4 기준 버퍼 풀 | 비고 |
    | --- | --- | --- | --- |
    | `db.t3.micro` | 1GB | 약 128MB ~ 512MB | 1GB 경계에 있어 실측 필요 |
    | `db.t3.medium` | 4GB | 약 1.8 ~ 2.0GB | 기존 2.5~3GB에서 정정 |
    | `db.t3.large` | 8GB | 약 6.0GB | 워킹셋 여유 큼 |
    | `db.m5.large` | 8GB | 약 6.0GB | 워킹셋 여유 큼 |
    
    `db.t3.micro`는 1GB 경계에 걸려 있다. RDS/OS 예약 메모리 때문에 MySQL이 감지하는 메모리가 1GB 미만으로 잡히면 버퍼 풀이 128MB가 될 수 있고, 1~4GB 구간으로 잡히면 약 512MB가 될 수 있다.
    

1. **Row 크기 근거 분류**
    
    
    | 분류 | 예시 | 근거 수준 |
    | --- | --- | --- |
    | MySQL 명세 | `BIGINT`, `INT`, `DATETIME`, `ENUM`, `VARCHAR` 길이 바이트 | 높음 |
    | 형식으로 결정 | `password_hash` bcrypt 60자, URL 형식 | 높음 |
    | 실측 기반 | 29CM 상품명, 카테고리, URL, 이미지 URL | 중간 |
    | 서비스 구조 기반 | 채팅 메시지 수, 메시지 종류별 길이 | 높음 |
    | 제약으로 확정 | `recommendation_reason` 최대 60자 | 높음 |
    | 순수 가정 | `notification.payload`, 일부 평균 문자열 길이 | 낮음 |
    
    숫자 타입의 저장 크기는 MySQL 공식 문서를 기준으로 한다.
    
    https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html
    
    보조 인덱스 크기는 InnoDB 구조를 기준으로 계산한다.
    
    https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html
    
2. **LLM 벤치마크 데이터 검토**
    
    https://arxiv.org/html/2309.11998
    
    https://arxiv.org/pdf/2405.01470
    
    실제 사람들이 LLM/챗봇을 어떻게 쓰는지 모은 대규모 대화 로그 데이터셋 논문”
    
    | 구분 | LMSYS-Chat-1M | WildChat |
    | --- | --- | --- |
    | 데이터 출처 | Vicuna demo, Chatbot Arena | Hugging Face Spaces의 ChatGPT/GPT-4 챗봇 |
    | 모델 범위 | 25개 LLM, 여러 오픈/상용 모델 | GPT-3.5/GPT-4 API 계열 중심 |
    | 규모 | 100만 대화 | 100만+ 대화, 250만+ turn |
    | 강조점 | multi-model 비교, safety benchmark, Arena-Hard 생성 | ChatGPT 사용 로그, 언어/지역/시간 분석, toxicity/jailbreak |
    | 관련 분야 | LLM 데이터셋, 평가, safety, instruction tuning | LLM 데이터셋, 사용자 행동, safety, instruction tuning |
    
    다만 현재 LookDDak 서비스는 범용 챗봇이 아니라 “조건 수집 → 확인 → 추천 결과”로 흐름이 고정된 서비스다.
    
    따라서 LMSYS, WildChat의 평균 메시지 길이를 그대로 적용하면 과대추정될 수 있다. 이 문서에서는 범용 LLM 벤치마크는 참고 자료로만 사용하고, 실제 계산은 서비스 대화 구조를 기준으로 한다.
    

1. **서비스 대화 구조 기반 `chat_message` 크기 산정**
    
    우리 서비스의 대화 흐름은 범용 챗봇이 아니라 **목적형 추천 대화**에 가깝다.
    
    따라서 메시지 종류가 제한되어 있고, 종류별 길이를 설계로부터 유도할 수 있다.
    
    *Happy Path(사용자가 수정을 요청하지 않고 1회에 추천이 끝나는 경우)
    
    | # | 발신 | 메시지 성격 | 길이 특성 |
    | --- | --- | --- | --- |
    | 1 | 사용자 | 첫 조건 입력 | 자유 서술 |
    | 2 | AI | 조건 요약 및 확인 | 템플릿 + 조건 슬롯 |
    | 3 | 사용자 | 확인 응답 | 초단문 |
    | 4 | AI | 추천 결과 안내 | 짧은 안내 또는 NULL 가능 |
    - 수정 경로가 1회 발생하면 메시지는 약 8행까지 증가할 수 있음
        
        
        | 경로 | 메시지 수 | content 총합 | 메시지당 평균 |
        | --- | --- | --- | --- |
        | Happy path | 4행 | 약 483B | 약 121B |
        | 수정 1회 | 8행 | 약 864B | 약 108B |
        | 가중평균, 수정률 40% | 약 5.6행 | 약 636B | 약 114B |
        
        수정률 40%는 WildChat의 멀티턴 비율을 참고한 가정이며, 우리 서비스와 직접적으로 동일한 조건은 아니다.
        
    
    - `chat_message` 1행 크기 계산
        
        
        | 구성 | 바이트 | 근거 |
        | --- | --- | --- |
        | `id` + `chat_room_id` | 16B | `BIGINT` 2개 |
        | `sender_type` | 1B | `ENUM` |
        | `message_type` | 약 12B | 평균 문자열 추정 |
        | `created_at` | 5B | `DATETIME` |
        | InnoDB 행 오버헤드 | 약 25B | 행 헤더, NULL 비트맵 등 |
        | `content` | 약 114B | 서비스 대화 구조 기반 산출 |
        | `chat_message` 행 데이터 | 약 173B | 합산 |
        
        `chat_message`에는 `(chat_room_id, created_at)` 보조 인덱스를 가정한다(최소 인덱스 가정)
        
        ```
        보조 인덱스 크기
        = 인덱스 컬럼 바이트 합 + PK 바이트 + 레코드 오버헤드
        = (8 + 5 + 8 + 10) × 1.3
        = 약 40B
        
        173B + 40B
        = 약 213B
        ```
        

1. **`recommendation_product` 크기 산정**
    
    `recommendation_product`는 추천 결과에 노출된 상품 5개를 저장한다.
    
    이 테이블은 30일 데이터 크기에서 가장 큰 비중을 차지할 수 있다.
    
    이번 계산에서는 `recommendation_reason` 길이를 **최대 60자**로 제한한다.
    
    ```
    recommendation_reason 최대 60자
    한글 UTF-8 기준 1자 3B
    60자 × 3B = 180B
    ```
    
    `recommendation_reason`은 AI가 생성하지만, 클라우드 설계에서는 AI 서버 자체의 처리량과 GPU Serving 확장성은 제외한다.
    
    다만 AI가 생성한 결과가 DB에 저장되므로, **저장되는 텍스트 길이 제약은 클라우드 DB 용량 산정에 포함한다.**
    
    | 구성 | 바이트 | 근거 |
    | --- | --- | --- |
    | 기본 숫자 컬럼 | 약 24B | `id`, `product_id`, `recommendation_id` |
    | 상품 스냅샷 정보 | 약 79B | `product.name` 실측값과 표시 정보 반영 |
    | 가격/상태 스냅샷 | 약 20B | 가격, 상태값 등 |
    | `recommendation_reason` | 최대 180B | 60자 제한 |
    | InnoDB 행 오버헤드 | 약 20B | 행 헤더 등 |
    | 행 데이터 | 약 323B | 합산 |
    | `(recommendation_id)` 인덱스 | 약 34B | 보조 인덱스 |
    | 데이터 + 인덱스 | 약 357B | 합산 |
    
    따라서 `recommendation_reason`을 60자로 제한하면, `recommendation_product`는 1행당 약 **357B**로 본다.
    

#### i. row 크기 추정

| 테이블 | 데이터 크기 | 인덱스 크기 | 합계 | 근거 |
| --- | --- | --- | --- | --- |
| `product` | 약 420B | 약 33B | 약 453B | 29CM 실측 샘플 + InnoDB 페이지 여유 반영 |
| `chat_message` | 약 173B | 약 40B | 약 213B | 대화 구조 기반 `content` 평균 114B + 인덱스 |
| `recommendation_product` | 약 323B | 약 34B | 약 357B | `recommendation_reason` 최대 60자 제한 + 인덱스 |
| `fitting_result` | 약 400B | 약 34B | 약 434B | 이미지 URL + `ai_comment` |
| `fitting_temp_result` | 약 400B | 약 34B | 약 434B | 이미지 URL + `ai_comment` |
| `notification` | 약 300B | 약 40B | 약 340B | payload JSON 추정 + 조회 인덱스 |
| `fitting_job_product` | 약 200B | 약 34B | 약 234B | 상품명/이미지 스냅샷 + FK 인덱스 |
| `member_profile` | 약 180B | 약 34B | 약 214B | 신체 정보 + 이미지 URL + `member_id` 인덱스 |
| `member` | 약 140B | 약 62B | 약 202B | email + password_hash + email 인덱스 |
| `chat_room` | 약 70B | 약 40B | 약 110B | `(member_id, updated_at)` 인덱스 |
| `recommendation` | 약 55~70B | 약 34B | 약 90~104B | `member_id`, `message_id` 조회 가정 |
| `fitting_job` | 약 55~70B | 약 34B | 약 90~104B | `member_id` 조회 가정 |
| `wishlist` | 약 65B | 약 84B | 약 149B | `(member_id, product_id)` UNIQUE 인덱스 가정 |

Product 행 크기

https://apify.com/kdatafactory/29cm-scraper

| 컬럼 | 바이트 | 근거 |
| --- | --- | --- |
| `id` BIGINT | 8B | 고정 |
| `product_code` | 7B | 29CM 상품 ID 샘플 |
| `name` | 79B | 실측 78B + 길이 바이트 |
| `category` | 47B | 실측 46B + 길이 바이트 |
| `image_url` | 73B | 실측 71B + 길이 바이트 |
| `purchase_url` | 41B | 실측 39B + 길이 바이트 |
| `previous_price` / `current_price` | 8B | INT 2개 |
| `color` | 약 10B | 추정 |
| `sale_status` | 1B | ENUM |
| `wish_count` / `click_count` | 16B | BIGINT 2개 |
| `created_at` / `updated_at` | 10B | DATETIME 2개 |
| InnoDB 행 헤더 + 트랜잭션 ID + NULL 비트맵 | 약 20B | InnoDB 오버헤드 |
| 논리적 행 크기 | 약 320B | 합산 |

InnoDB는 16KB 페이지를 항상 꽉 채워 쓰지 않기 때문에, 삽입/수정으로 인한 페이지 여유를 약 1.3배 반영한다.

논리적 행 크기 320B × 1.3
= 약 420B

또한 InnoDB 페이지 여유 1.3배는 모든 테이블에 동일하게 적용하지 않는다. product는 가격 갱신 UPDATE가 반복되는 테이블이므로 페이지 단편화 가능성을 고려해 1.3배를 반영한다. 반면 chat_message와 recommendation_product는 대부분 INSERT 후 수정이 거의 없는 append-only 성격의 테이블이므로, 동일한 1.3배를 적용하면 과대추정될 수 있다.

따라서 이 문서에서는 다음 기준을 사용한다.

- `product`: 페이지 여유 1.3배 반영
- `chat_message`: 실제 행 크기 + 필요한 보조 인덱스만 반영
- `recommendation_product`: 실제 행 크기 + 필요한 보조 인덱스만 반영
- 나머지 테이블: 데이터 크기와 주요 인덱스 크기를 분리해서 계산

#### ii. Row가 쌓이는 개수: 하루 증가량

테이블은 두 종류로 나눠서 본다.

**A. 사용자 수만큼만 늘어나는 테이블**

- 회원 1명당 1행 수준으로 증가한다.
- `member`, `member_profile`이 해당

**B. 사용할 때마다 계속 쌓이는 테이블**

- 채팅, 추천, 피팅처럼 사용 행동이 발생할 때마다 계속 증가한다.
- `chat_message`, `recommendation_product`, `chat_room`, `fitting_job` 등이 해당

DAU 200K 기준 하루 증가량은 다음과 같이 가정한다.

| 테이블 | 버전 | 하루 증가 | 근거 |
| --- | --- | --- | --- |
| `chat_message` | V1 | 약 1,120,000행 | DAU 200K × 세션당 메시지 5.6행 |
| `recommendation_product` | V1 | 약 1,000,000행 | DAU 200K × 추천 상품 5개 |
| `recommendation` | V1 | 약 200,000행 | DAU 200K × 추천 1회 |
| `chat_room` | V1 | 약 200,000행 | 세션당 방 1개 |
| `fitting_job_product` | V1 | 약 90,000행 | 피팅 이용률 30% × 상품 1.5개 |
| `fitting_job` | V1 | 약 60,000행 | 피팅 이용률 30% |
| `fitting_temp_result` | V1 | 약 60,000행 | 만료 삭제, 장기 누적 제외 |
| `wishlist` | V1 | 약 60,000행 | 찜 이용률 20~30% |
| `notification` | V2 | 약 50,000행 | 가격 알림 |
| `fitting_result` | V2 | 약 18,000행 | 피팅 결과 저장 |
| `member` / `member_profile` | V1 | 총 100만행 | MAU 100만 가정 |
| `product` | V1 | 100만 사전 적재 + 자연 증가 | 29CM 상품 캐싱 정책 |

#### iii. 30일 후 데이터 크기 추정

| 테이블 | 계산 기준 | 30일 후 크기 |
| --- | --- | --- |
| `recommendation_product` | 30M행 × 357B | 약 10.7GB |
| `chat_message` | 33.6M행 × 213B | 약 7.2GB |
| `chat_room` | 6M행 × 110B | 약 0.66GB |
| `fitting_job_product` | 2.7M행 × 234B | 약 0.63GB |
| `recommendation` | 6M행 × 90~104B | 약 0.54~0.62GB |
| `product` | 100만행 × 453B | 약 0.45GB |
| `wishlist` | 1.8M행 × 149B | 약 0.27GB |
| `fitting_job` | 1.8M행 × 90~104B | 약 0.16~0.19GB |
| `fitting_temp_result` | 24시간 TTL 기준 | 약 0.03GB |
| `member` + `member_profile` | 100만명 × 약 416B | 약 0.41GB |
| 합계 | 일반 인덱스 기준 | 약 20~21GB |

단, V2에서 대화 검색용 `FULLTEXT(chat_message.content)` 인덱스를 추가하면 별도 계산이 필요하다. FULLTEXT 인덱스는 일반 보조 인덱스와 다르게 문장을 토큰 단위로 쪼개 저장하므로 원문 대비 추가 공간이 크게 붙을 수 있다.

즉, 위 20~21GB는 다음을 포함한다.

- 일반 데이터
- PK
- 주요 조회용 보조 인덱스

하지만 다음은 포함하지 않는다.

- 대화 검색용 FULLTEXT 인덱스
- 장기 보관 데이터
- 백업 스토리지
- binlog/redo log 등 운영 로그
- S3에 저장되는 이미지 원본

#### iv. Working Set 계산

Working set은 전체 데이터가 아니라 **실제 서비스가 반복적으로 접근하는 데이터와 인덱스의 크기**다.

예를 들어 `chat_message`가 30일에 약 7.2GB 쌓여도, 사용자가 주로 조회하는 것은 최근 대화다. 따라서 30일 전체 메시지가 전부 Buffer pool에 들어갈 필요는 없다.

Working set은 다음 3단계로 계산한다.

```
1. 테이블별 데이터 + 인덱스 크기를 계산한다.
2. 테이블별로 실제로 자주 접근되는 hot 범위를 정한다.
3. 데이터 + 인덱스 크기 × hot 비율을 합산한다.
```

테이블별 hot 범위 가정은 다음과 같다.

| 테이블 | Hot 범위 | 근거 |
| --- | --- | --- |
| `chat_message` | 최근 1~2일치 | 채팅방 조회는 보통 최근 메시지를 조회 |
| `recommendation_product` | 최근 1~2일치 | 추천 결과는 생성 직후 조회가 많고 과거 재조회는 적음 |
| `wishlist` | 전체 | 찜 목록, 중복 체크, 가격 알림 배치에서 사용 |
| `product` | 현실 20~40%, 최악 100% | 인기 상품 접근 편중 가정 |
| `member` / `member_profile` | email 인덱스 전체 + DAU 데이터 | 로그인은 email 인덱스 사용, 데이터 접근은 DAU 중심 |
| 기타 테이블 | 당일분 | 피팅, 채팅방, 추천 이력은 생성 직후 접근이 많음 |

계산 예시:

```
chat_message:
30일 전체 크기 약 7.2GB
최근 1일치 hot
= 7.2GB / 30일
= 약 0.24GB

recommendation_product:
30일 전체 크기 약 9.7GB
최근 1일치 hot
= 9.7GB / 30일
= 약 0.32GB

product:
100만 행 기준 약 0.45GB
상위 20~40% 상품만 hot하다고 가정
= 0.45GB × 20~40%
= 약 0.09~0.18GB

기준값은 약 0.12GB로 둔다.
```

이를 기준으로 현실 시나리오와 최악 시나리오를 나누면 다음과 같다.

| 테이블 | 현실 시나리오 | 최악 시나리오 | 최악 가정 |
| --- | --- | --- | --- |
| `recommendation_product` | 약 0.36GB | 약 0.72GB | 최근 2일치 hot |
| `chat_message` | 약 0.24GB | 약 0.48GB | 최근 2일치 hot |
| `wishlist` | 약 0.27GB | 약 0.27GB | 전체 hot |
| `product` | 약 0.12GB | 약 0.45GB | 100만 행 전체 hot |
| `member` + `member_profile` | 약 0.13GB | 약 0.41GB | 전체 hot |
| 기타 | 약 0.13GB | 약 0.20GB | 2일치 hot |
| 합계 | **약 1.25GB** | **약 2.53GB** | - |

`wishlist`는 전체 hot으로 보는 것이 타당하다. 찜 목록 조회, 중복 찜 체크, 가격 알림 배치에서 계속 사용될 수 있기 때문이다.

#### V. Buffer pool과 Working set 비교

| 인스턴스 | RAM | MySQL 8.4 기준 Buffer pool | 비고 |
| --- | --- | --- | --- |
| `db.t3.micro` | 1GB | 약 128MB~512MB | 1GB 경계라 실측 필요 |
| `db.t3.medium` | 4GB | 약 1.8~2.0GB | 현실 시나리오 수용 가능 |
| `db.t3.large` | 8GB | 약 6.0GB | 최악 시나리오도 수용 가능 |

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.MySQL.CommonDBATasks.Config.Size.8.4.html

| 인스턴스 | Buffer pool | 현실 시나리오 1.21GB | 최악 시나리오 2.49GB |
| --- | --- | --- | --- |
| `db.t3.micro` | 0.13~0.5GB | 수용 불가 | 수용 불가 |
| `db.t3.medium` | 1.8~2.0GB | 수용 가능 | 초과 가능 |
| `db.t3.large` | 약 6.0GB | 수용 가능 | 수용 가능 |

db.t3.micro는 현실 시나리오에서도 working set의 약 10~41%만 Buffer pool에 올릴 수 있다. 만약 V1에서 트래픽이 증가해 메모리 병목이 생긴다면, 그 원인은 세션 메모리보다 **Buffer pool 부족으로 인한 디스크 I/O 증가**일 가능성이 더 크다.

db.t3.medium은 “충분히 여유 있음”이 아니라, **현실 시나리오 기준 조건부 가능**으로 판단한다.

#### 행 크기 분석 근거 수준

| 항목 | 근거 수준 | 설명 |
| --- | --- | --- |
| `BIGINT = 8B` | 공식 명세 | MySQL 데이터 타입 저장 크기 |
| `INT = 4B` | 공식 명세 | MySQL 데이터 타입 저장 크기 |
| `DATETIME = 5B` | 공식 명세 | MySQL 5.6.4 이후 temporal type 저장 크기 |
| `ENUM = 1B` | 공식 명세 | 값 개수가 255개 이하일 때 1B |
| `VARCHAR` 길이 바이트 | 공식 명세 | 255B 이하면 1B, 초과 가능하면 2B |
| `TEXT` 길이 바이트 | 공식 명세 | 실제 데이터 + 길이 prefix |
| NULL 비트맵/행 헤더 | InnoDB 구조 기반 | 정확한 값은 row format에 따라 달라질 수 있어 근사 |
| 보조 인덱스에 PK 포함 | InnoDB 구조 기반 | InnoDB secondary index는 PK 값을 함께 저장 |
| 29CM `name/category/url/image_url` 길이 | 실측 1건 | Apify 29CM scraper 샘플 1건 기준 |
| `product.color ~10B` | 가정 | 샘플에 별도 color 필드 없음 |
| `message_type ~12B` | 가정 | 실제 enum/string 값 확정 필요 |
| `chat_message.content 114B` | 서비스 구조 기반 산출 | 우리 대화 플로우의 메시지 종류별 길이 계산 |
| `수정률 40%` | 가정 + 참고 | WildChat 멀티턴 비율 참고, 직접 근거는 아님 |
| `recommendation_reason 최대 60자` | 설계 제약 | 가정이 아니라 팀이 제한하기로 한 값 |
| `notification.payload ~300B` | 가정 | 실제 JSON 구조 필요 |
| `ai_comment` 길이 | 가정 또는 제약 필요 | 최대 글자 수 정하면 확정 가능 |

### 1-2. SQL 매핑

- **가벼움**: PK나 유니크 인덱스로 1건 조회/삽입
- **보통**: 인덱스 범위 조회 + LIMIT, 조인 1개
- **주의**: 쿼리 자체는 단순하지만 특정 행에 쓰기가 몰릴 수 있음
- **무거움**: 정렬·집계, 조인 2개 이상, 또는 인덱스를 못 타는 쿼리
- **심각**: 일반 인덱스를 사용할 수 없어 전체 스캔 가능성이 높은 쿼리

#### v1

| # | 화면 / 동작 | SQL | R/W | 동작 1회당 SQL | 세션당 발생 횟수 | 세션당 SQL 수 | 무게 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 로그인 | `SELECT member WHERE email=? AND deleted_at IS NULL` | R1 | 1 | 1 | 1 | 가벼움 |
| 2 | 회원가입 | 중복체크 → `INSERT member` → `INSERT member_profile` | R1 W2 | 3 | 가입 시 1 | 3 | 가벼움 |
| 3 | 채팅방 생성 | `INSERT chat_room` | W1 | 1 | 1 | 1 | 가벼움 |
| 4 | 채팅방 목록 | `SELECT chat_room WHERE member_id ORDER BY updated_at DESC` | R1 | 1 | 1 | 1 | 보통 |
| 5 | 채팅방 열기 | `SELECT chat_message WHERE chat_room_id ORDER BY created_at LIMIT n` | R1 | 1 | 1 | 1 | 보통 |
| 6 | 메시지 전송 | `INSERT chat_message` | W1 | 1 | 5.6 | 5.6 | 가벼움 |
| 7 | 채팅방 최근 메시지 갱신 | `UPDATE chat_room SET last_message_at=?` | W1 | 1 | 2.8 | 2.8 | 가벼움 |
| **7.5** | **상품 upsert** | `INSERT product ... ON DUPLICATE KEY UPDATE` × 5 | W5 | 5 | 1 | 5 | 보통 |
| 8 | 추천 저장 | `INSERT recommendation` + `INSERT recommendation_product` × 5 | W6 | 6 | 1 | 6 | 가벼움 |
| 9 | 추천 결과 조회 | `recommendation_product JOIN product` + 찜 여부 | R2 | 2 | 1 | 2 | 보통 |
| 10 | 상품 링크 클릭 | `UPDATE product SET click_count = click_count + 1` | W1 | 1 | 2 | 2 | 주의 |
| 11 | 찜 추가/삭제 | `INSERT/DELETE wishlist` + `UPDATE product SET wish_count = wish_count ± 1` | W2 | 2 | 1 | 2 | 주의 |
| 12 | 찜 목록 | `wishlist JOIN product WHERE member_id ORDER BY created_at DESC` | R1 | 1 | 1 | 1 | 보통 |
| 13 | 피팅 후보 저장 | `INSERT fitting_candidate` | W1~2 | 1~2 | 1 | 1~2 | 보통 |
| 14 | 피팅 요청 | `SELECT fitting_candidate` + `INSERT fitting_job` + `INSERT fitting_job_product` | R1 W2 | 3 | 1 | 3 | 보통 |
| 15 | VTON 처리 대기 후 결과 저장 | `UPDATE fitting_job` + `INSERT fitting_temp_result` | W2 | 2 | 1 | 2 | 주의 |
| 16 | 마이페이지 | `member JOIN member_profile` | R1 | 1 | 1 | 1 | 가벼움 |
| 17 | 회원 프로필 이미지 수정 | `UPDATE member_profile SET full_body_image=?` | W1 | 1 | 필요 시 1 | 1 | 가벼움 |

위 표는 “추천 대화 1회 + 피팅 요청 1회”를 포함한 목적형 세션 기준이다.
이를 기준으로 세션당 SQL 수를 계산하면 다음과 같다.

| 구분 | 세션당 SQL 수 |
| --- | --- |
| Read SQL | 약 7 |
| Write SQL | 약 27~31 |
| 합계 | 약 34~38 |

다만 하루 전체 평균을 계산할 때는 **피팅 이용률 30%**를 반영해야 한다. 즉, 모든 사용자가 피팅을 요청한다고 보면 피팅 관련 SQL이 과대계산된다.

```
목적형 세션 기준:
추천 1회 + 피팅 1회 포함

DAU 평균 기준:
피팅 관련 SQL × 피팅 이용률 30%
```

#### v2

| # | 동작 | SQL | R/W | 동작 1회당 SQL | 세션당 발생 횟수 | 세션당 SQL 수 | 무게 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 18 | 대화 검색 | `SELECT chat_message WHERE content LIKE '%?%'` | R1 | 1 | 선택 기능 | 별도 산정 | 심각 |
| 19 | 랭킹 | `SELECT product ORDER BY wish_count DESC LIMIT 20` | R1 | 1 | 선택 기능 | 별도 산정 | 보통~무거움 |
| 20 | 알림 목록 | `SELECT notification WHERE member_id AND is_read=false` | R1 | 1 | 1 | 1 | 보통 |
| 21 | VTON webhook 수신 | `UPDATE fitting_job` + `INSERT fitting_temp_result` | W2 | 2 | 피팅 요청 1회당 1 | 2 | 가벼움 |
| 22 | webhook → 클라이언트 전달 | 설계 미정 | ? | ? | ? | ? | 미정 |
| 23 | 피팅 결과 저장 | `INSERT fitting_result` | W1 | 1 | 피팅 결과 저장 시 1 | 1 | 가벼움 |
| 24 | 가격 알림 배치 | `wishlist JOIN product WHERE wished_price >= current_price` + `INSERT notification × N` | R1 W×N | 대상자 수에 따라 증가 | 배치 | 별도 산정 | 무거움 |
| **25** | **29CM 가격 갱신 배치** | `UPDATE product SET current_price, previous_price` × 갱신 대상 | **W×N** | 갱신 상품 수만큼 | 배치 | 별도 산정 | 보통~무거움 |
| 26 | temp 결과 만료 삭제 | `DELETE FROM fitting_temp_result WHERE expires_at < NOW()` | W×N | 만료 행 수만큼 | 배치 | 별도 산정 | 보통 |
| 27 | 알림 만료 삭제 | `DELETE FROM notification WHERE expires_at < NOW()` | W×N | 만료 행 수만큼 | 배치 | 별도 산정 | 보통 |

#### i. 세션당 SQL 수

현재 SQL 매핑표는 “사용자가 추천 대화를 진행하고, 주요 기능을 한 번씩 사용하는 세션”을 기준으로 한다.

다만 실제 DAU 전체 평균에서는 모든 사용자가 피팅, 찜 목록, 마이페이지, 회원가입을 매번 수행하지 않는다. 따라서 세션당 SQL 수는 두 가지 기준으로 나누어 본다.

| 동작 | R | W | 세션 발생률 | R 기여 | W 기여 |
| --- | --- | --- | --- | --- | --- |
| 로그인 | 1 | - | 1.0 | 1.0 | - |
| 채팅방 생성 | - | 1 | 1.0 | - | 1.0 |
| 채팅방 목록 | 1 | - | 1.0 | 1.0 | - |
| 채팅방 열기 | 1 | - | 1.0 | 1.0 | - |
| 메시지 전송 | - | 5.6 | 1.0 | - | 5.6 |
| 채팅방 최근 메시지 갱신 | - | 2.8 | 1.0 | - | 2.8 |
| 상품 upsert | - | 5 | 1.0 | - | 5.0 |
| 추천 저장 | - | 6 | 1.0 | - | 6.0 |
| 추천 결과 조회 | 2 | - | 1.0 | 2.0 | - |
| 상품 링크 클릭 | - | 1 | 2.0 | - | 2.0 |
| 찜 추가/삭제 | - | 2 | 1.0 | - | 2.0 |
| 찜 목록 | 1 | - | 0.5 | 0.5 | - |
| 피팅 후보 저장 | - | 1.5 | 0.3 | - | 0.45 |
| 피팅 요청 | 1 | 2 | 0.3 | 0.3 | 0.6 |
| VTON 결과 저장 | - | 2 | 0.3 | - | 0.6 |
| 마이페이지 | 1 | - | 0.2 | 0.2 | - |
| 회원가입 | 1 | 2 | 0.05 | 0.05 | 0.1 |
| 프로필 이미지 수정 | - | 1 | 0.05 | - | 0.05 |
| **합계** |  |  |  | **6.05** | **26.2** |

| 기준 | Read | Write | 합계 | 쓰기 비율 |
| --- | --- | --- | --- | --- |
| 목적형 세션 | 약 8 | 약 30 | 약 38 | 약 79% |
| DAU 평균 | 약 6.1 | 약 26.2 | 약 32 | 약 81% |

목적형 세션은 사용자가 추천 대화, 상품 클릭, 찜, 피팅까지 한 번에 수행하는 경우다. 반면 DAU 평균은 기능별 이용률을 반영한 값이다.

피팅 이용률 30%는 기존 가정이고, 이외에 찜 목록 50%, 마이페이지 20%, 회원가입 5%, 프로필 이미지 수정 5%로 가정했다. 

#### ii. DB 부하가 집중되는 경로

세션당 SQL 수를 보면 DB 부하가 여러 기능에 고르게 분산되어 있지 않다. 대부분의 부하는 **“채팅 → 추천 저장” 경로**에서 발생한다.

| 순위 | 동작 | 세션당 SQL | 비중 | R/W |
| --- | --- | --- | --- | --- |
| 1 | 추천 저장 | 6.0 | 약 18.6% | W |
| 2 | 메시지 전송 | 5.6 | 약 17.3% | W |
| 3 | 상품 upsert | 5.0 | 약 15.5% | W |
| 4 | 채팅방 최근 메시지 갱신 | 2.8 | 약 8.7% | W |
|  | **상위 4개 합계** | **19.4** | **약 60%** | **전부 Write** |

LookDDak의 DB 부하는 여러 기능에 분산되어 있지 않다. 세션당 SQL의 약 60%가 **“대화 → 추천 저장”이라는 단일 경로**에서 발생하며, 이 경로의 SQL은 전부 쓰기 작업이다.

따라서 **V2 DB 설계에서 가장 중요한 최적화 대상은 읽기 분산이 아니라, 추천 경로의 쓰기 횟수를 줄이는 것**이다.

Read Replica는 읽기 트래픽을 분산할 수 있지만, 위 상위 4개 작업은 모두 Write이므로 Read Replica만으로는 핵심 병목을 해결하기 어렵다.

#### iii. 쿼리 무게 분포

V1에서는 개별 쿼리 자체가 복잡한 경우는 많지 않다. 대부분 PK 조회, FK 기반 조회, 단순 INSERT/UPDATE에 가깝다.

| 등급 | V1 | V2 |
| --- | --- | --- |
| 가벼움 | 8개 | - |
| 보통 | 7개 | 2개 |
| 주의 | 3개 | 1개 |
| 무거움 | 0개 | 2개 |
| 심각 | 0개 | 1개 |

V1의 모든 쿼리는 PK 또는 보조 인덱스를 사용하는 단건·소량 조회에 가깝다. 따라서 V1의 병목은 쿼리 복잡도보다는 **쿼리 개수, 쓰기 비율, Buffer pool 부족**에서 발생할 가능성이 높다.

무거운 쿼리는 V2에서 처음 본격적으로 등장한다.

| V2 위험 쿼리 | 이유 |
| --- | --- |
| 대화 검색 | `LIKE '%keyword%'`는 일반 인덱스를 사용할 수 없어 전체 스캔 가능 |
| 가격 알림 배치 | `wishlist JOIN product` 후 대상자만큼 알림 INSERT 발생 |
| 29CM 가격 갱신 배치 | 갱신 대상 상품 수만큼 대량 UPDATE 발생 |
| 랭킹 조회 | 실시간 `ORDER BY wish_count`는 읽기는 가능하지만 쓰기 비용 증가 |

따라서 V2에서는 단순히 RDS 스펙을 올리는 것뿐 아니라, 대화 검색 방식, 가격 알림 배치 방식, 랭킹 계산 방식을 함께 설계해야 한다.

#### iv. 위험 항목

| # | 항목 | 내용 | 대응 |
| --- | --- | --- | --- |
| 1 | hot row 경쟁 | `product.wish_count`, `product.click_count`가 인기 상품 단일 행에 집중될 수 있음 | 로그 테이블 + 배치 집계 또는 랭킹 스냅샷 |
| 2 | VTON webhook 처리 안정성 | VTON 결과를 비동기 webhook으로 받기 때문에, webhook 중복 수신·실패·순서 꼬임이 발생할 수 있음 | `fitting_job.status` 상태 전이 검증, idempotency key, 중복 처리 방지 |
| 3 | V2 배치 부하 | 가격 갱신, 가격 알림, 만료 삭제가 특정 시간대에 몰리면 피크 부하 발생 | 새벽 시간대 실행, chunk 처리, 백업 윈도우 회피 |
| 4 | 대화 검색 | `LIKE '%keyword%'` 방식은 데이터가 쌓일수록 급격히 느려짐 | FULLTEXT, ngram, 검색 범위 제한 검토 |
| 5 | 추천 저장 쓰기 집중 | 세션당 SQL의 큰 비중이 추천 저장 경로에 몰림 | bulk INSERT, upsert 최소화 |
| 6 | VTON 결과 전달 방식 | webhook으로 서버는 결과를 받지만, 클라이언트가 완료 여부를 어떻게 알지는 별도 설계가 필요함 | polling, SSE, WebSocket 중 선택 |

V2에서는 VTON 완료 여부를 **비동기 webhook 방식**으로 처리한다. 따라서 사용자가 피팅을 요청한 뒤 백엔드가 AI 서버 응답을 동기적으로 계속 기다리지 않는다.

```
1. Client가 피팅 요청
2. Backend가 fitting_job 생성
3. Backend가 AI 서버 또는 외부 VTON API에 요청 전송
4. Client에는 "처리 중" 상태 응답
5. VTON 처리가 끝나면 AI 서버가 Backend webhook URL로 결과 전송
6. Backend가 fitting_job 상태를 COMPLETED 또는 FAILED로 갱신
7. Backend가 fitting_temp_result 또는 fitting_result에 결과 저장
8. Client는 polling / SSE / WebSocket 중 하나로 완료 여부 확인
```

이 구조에서는 기존의 “VTON 응답 대기 중 DB 커넥션 점유” 위험은 크게 줄어든다. 다만 webhook 방식에서는 클라이언트가 어떤 방식으로 완료 여부를 확인할지 결정하여야 한다.

### 1-3. QPS 계산

#### 1. 세션당 SQL

```
Read  6.05회
Write 26.2회
합계  32.25회
```

- write에서 5.0 빼기 → 상품을 추천 시점에 가져오는 게 아니라, 미리 배치로 수집해둠
- V2에서 새로 생긴 항목 더하기
    
    ```
    피팅 한도 확인      Read +0.3
    알림 목록 조회      Read +1.0
    피팅 결과 저장      Write +0.09
    ```
    

```
Read  = 6.05 + 0.3 + 1.0
      = 7.35

Write = 26.2 - 5.0 + 0.09
      = 21.29 ≈ 21.3

합계 = 7.35 + 21.3
     = 28.65
```

결론은, 사용자 1명당 하루 평균 SQL 28.65회

#### 2. 하루 전체 쿼리 수

- DAU 20만
    
    ```
    DAU 200,000명 × 사용자당 SQL 28.65회
    = 5,730,000 쿼리/일
    
    //보수안
    DAU 200,000명 × 사용자당 SQL 33.65회
    = 6,730,000 쿼리/일
    ```
    

#### 3.  평균 QPS

```
5,730,000 ÷ 86,400
= 66.3 QPS

//보수안
6,730,000 ÷ 86,400
= 77.9 QPS
```

#### 4. Peak QPS

```
평균 66.3 QPS × 피크 5
= 331.5
≈ 332 QPS

평균 77.9 QPS × 피크 5
= 389.5
≈ 390 QPS
```

- 계절 spike 반영

```
피크 332 QPS × 계절 1.4
= 464.8
**≈ 464 QPS**

// 보수안
77.9 × 5 × 1.4
= 545.3 QPS
≈ 545 QPS
```

- R/W 비율
    
    ```
    7.35 ÷ 28.65
    = 25.7%
    
    21.3 ÷ 28.65
    = 74.3%
    
    Read  = 464 × 25.7% ≈ 119 QPS
    Write = 464 × 74.3% ≈ 345 QPS
    ```
    

### 결론

- v1의 db.t3.micro는 DAU 20만 규모에서는 working set이 buffer pool보다 커질 가능성이 높아, 메모리 부족으로 인한 병목이 발생할 가능성이 크다.
- DAU 20만 기준 30일 동안 약 20~21GB의 데이터가 누적되고, 이 중 자주 접근되는 working set은 현실 시나리오 기준 약 1.25GB로 추정된다.
- 이를 기준으로 보면 v2에서는 최소 db.t3.medium이 필요하며, 최악 시나리오까지 고려하면 db.t3.large가 더 안정적이다.
- 서비스 부하는 DAU 평균 세션 기준 write 비중이 약 74~80%로 높기 때문에, read replica만으로는 핵심 병목을 해결하기 어렵다. 따라서 추천 저장, 메시지 저장, 상품 갱신 등 write 경로의 쿼리 수를 줄이는 전략이 필요하다.

</details>

<details><summary><h2>2.2. 기존 Postgres(VectorDB) 한계</h2></summary>

## 2. PostgreSQL(pgvector) 한계 지점 분석

### 2-1. 분석 전제

| 입력값 | 값 | 근거 등급 |
| --- | --- | --- |
| 컨테이너 메모리 | `limits 1G` / `reservations 512M` | **확정** (컴포즈) |
| PostgreSQL 파라미터 | `shared_buffers=256MB`, `effective_cache_size=768MB`, `work_mem=8MB`, `maintenance_work_mem=64MB` | **확정** (컴포즈) |
| CPU | `limits.cpus: 1.0` | **확정** |
| 상품 수 | **50,000개 초기 수집** | **확정** |
| 상품 행 크기 | 벡터 제외 약 320B | 실측 1건 기반 근사 |
| 임베딩 차원 | `vector(1536)` | **확정** |
| HNSW 인덱스 | 약 500MB | 팀 추정값, 생성 후 실측 필요 |
| V1 DAU | 870명 | 설계 전제 |
| V2 DAU | 200,000명 | 설계 전제 |
| 벡터 검색 횟수 | 사용자 1명당 하루 1회 | 가정 |
| 피크 배수 | `×5 × 계절성 1.4` | 기존 분석과 동일 |
| gp3 기본 성능 | 3,000 IOPS / 125MiB/s | AWS 공식 사양 |

V2 DAU 20만 기준 Postgres의 peak QPS 예상치는 다음과 같다. V2의 경우, V1의 해당 서비스의 기능에 분명한 목적성을 가진 사용자와 다르게 단순 호기심이나 입소문을 통한 사용자가 유입된다는 가정 하에, 사용자 한 명이 하루에 벡터 검색을 한 번만 실행한다고 가정했다.

```
하루 검색 횟수
= DAU 200,000명 × 1회
= 200,000회

평균 QPS
= 200,000 ÷ 86,400
≈ 2.31 QPS

피크 QPS
= 2.31 × 5 × 1.4
≈ 16.2 QPS
```

### 2-2. 데이터 크기 추정

pgvector의 `vector` 타입은 vector 크기 = 4 × 차원 수 + 8바이트로 계산되며, 따라서 1536차원 벡터 하나의 크기는 다음과 같다.

```
4 × 1,536 + 8
= 6,152B

상품 한 건
= 벡터 6,152B + 일반 컬럼 320B
= 6,472B
```

https://github.com/pgvector/pgvector#storing

상품 5만 건의 원본 데이터량

```
6,472B × 50,000
= 323,600,000B
≈ 323.6MB
```

확정된 HNSW 인덱스 추정값까지 더하면 대략 800MB 정도의 데이터가 초기에 저장될 것으로 추측된다.

| 항목 | 예상 크기 | 의미 |
| --- | --- | --- |
| 상품 테이블 | 약 323.6MB | 벡터와 일반 컬럼의 원본 크기 |
| HNSW 인덱스 | 약 500MB | 별도로 저장되는 그래프형 인덱스 |
| 합계 | 약 823.6MB 이상 | 디스크에 저장되는 총데이터 추정치 |

### 2-3. 메모리 한계

Postgres(mem_limit 1GB)의 메모리 구성은 다음과 같다.

```yaml
PostgreSQL 컨테이너 1GB
├─ shared_buffers 256MB
├─ PostgreSQL 백엔드 프로세스
├─ 쿼리 실행 메모리(work_mem)
├─ 유지보수 메모리(maintenance_work_mem)
├─ OS 페이지 캐시
└─ 기타 공유·커널 메모리
```

- shared_buffers: 디스크의 데이터 페이지(테이블 및 인덱스 블록)를 메모리에 캐싱하여 읽기/쓰기 성능을 높이기 위해 할당하는 가장 핵심적인 공유 메모리 영역

https://www.postgresql.org/docs/16/runtime-config-resource.html#GUC-SHARED-BUFFERS

이처럼 postgres는 **이중 버퍼링(Double Buffering)** 구조를 가진다. 현재 v1 shared_buffers는 256MB/1GB(25%)로 설정되어 있다.

Docker-Compose의 메모리 limit 합계는 nginx 256M + nextjs 512M + spring 1G + fastapi 512M + postgres 1G = **3.25GiB**

`t3.medium`은 4GiB이므로 모든 컨테이너가 최대치에 접근하면 OS와 Docker가 사용할 여유가 작다. AWS T3 사양

다만 3.25GiB는 현재 실제 사용량이 아니라 **설정된 최대 허용량의 합**이다. PostgreSQL limit을 2GB로 높이는 것이 기술적으로 불가능한 것은 아니지만, 다른 컨테이너와 OS의 최대 사용량을 보장할 수 없는 위험한 구성이 된다.

따라서 현재 1GB에서 먼저 실측하고, 부족할 경우 다른 컨테이너의 실제 메모리 사용량을 확인한 뒤 EC2 상향 또는 DB 분리를 결정한다.

### 2-4. 부하 측면의 한계

초기 데이터 50,000개를 수집 후 별도의 수집용 크롤러는 돌지 않는다. 따라서 누적된 50,000개 상품에 대한 갱신 작업의 부하를 예측한다. 검색 부하의 핵심은 다음 두 가지로 본다.

- 1코어 CPU가 피크 16 QPS의 거리 계산을 처리할 수 있는가
- 자주 사용하는 HNSW 인덱스 페이지가 1GB 메모리 안에서 충분히 캐시되는가

현재 조건은 다음과 같다.

```
상품 수: 50,000개
벡터 차원: 1536
HNSW 인덱스: 약 500MB
피크 검색량: 약 16 QPS
PostgreSQL: 메모리 1GB / CPU 1코어
```

컨테이너의 1GB는 다음 용도로 함께 사용된다.

```
PostgreSQL 컨테이너 1GB
├─ shared_buffers 256MB
├─ PostgreSQL 백엔드 프로세스
├─ work_mem 등 쿼리 실행 메모리
├─ HNSW 및 테이블 페이지 캐시
└─ OS 페이지 캐시
```

HNSW 검색만 놓고 보면 현재 사양에서도 피크 16 QPS를 처리할 가능성이 없지는 않지만, 계산만으로 확정할 수는 없다. 실제 HNSW 쿼리의 `p95 응답시간`, CPU 사용률, 디스크 읽기량을 측정해야 한다.

#### i. 전체 상품 갱신 부하

크롤러가 상품 50,000개의 가격과 품절 여부를 갱신한다면, 한 번 실행할 때 최대 50,000번의 UPDATE가 발생한다.

| 50,000건 갱신 시간 | 평균 UPDATE |
| --- | --- |
| 6시간 | 약 2.3건/초 |
| 1시간 | 약 13.9건/초 |
| 10분 | 약 83.3건/초 |

숫자만 보면 1시간 분산 처리는 아주 높은 TPS가 아니다. 

다만 Postgres의 `UPDATE`는 기존 행을 덮어쓰는 방식으로 UPDATE 작업이 일어나지 않는다. 새로운 행 버전을 만들고, WAL(Write-Ahead Logging) 작업을 하고, 기존의 이전 버전의 행은 추후 VACUUM 작업이 정리하는 방식으로 UPDATE가 이루어진다.

https://www.postgresql.org/docs/16/sql-vacuum.html

https://www.postgresql.org/docs/16/storage-hot.html

```
새 행 버전 50,000개 생성
+ 이전 행 버전 50,000개 발생
+ WAL 기록
+ 필요한 인덱스 갱신
+ 이후 VACUUM 정리
```

검색 peak와 크롤링이 겹치면 다음 자원을 함께 사용할 수 있다.

```
HNSW 검색  → CPU + HNSW 캐시 + 디스크 읽기
크롤러     → 행 쓰기 + WAL + 인덱스 갱신
VACUUM     → 오래된 행과 인덱스 정리 + 디스크 I/O
```

각 작업을 따로 보면 반드시 감당할 수 없는 수준은 아닐 것으로 보인다.

- HNSW를 사용하므로 검색마다 전체 벡터를 읽지는 않는다.
- 피크 검색량도 약 16 QPS — 크롤러를 1시간에 분산하면 평균 UPDATE는 약 13.9건/초

따라서 **현재 1GB·1코어 PostgreSQL이 V2 초기 부하를 처리할 가능성은 있다.**

하지만 **검색, 갱신, VACUUM이 모두 하나의 CPU와 메모리, 디스크를 공유하기 때문에 여유가 크다고 보기는 어렵다. 특히 크롤링과 VACUUM이 검색 피크에 겹치면 검색 응답시간이 증가할 수 있다.**

따라서 현재 v1 postgres 구성의 한계는 “V2의 트래픽을 처리하지 못한다”가 아닌, V2의 초기 트래픽은 처리할 수 있지만, **“PostgreSQL 부하가 증가해도 DB 자원만 독립적으로 늘릴 수 없고, 앱 컨테이너와 자원을 계속 경쟁해야 한다.”**가 주요 한계이다.

### 2-5. MySQL 한계 분석과 비교

| 비교 항목 | MySQL | PostgreSQL(pgvector) |
| --- | --- | --- |
| 현재 실행 위치 | 별도 RDS 인스턴스 | 메인 EC2 내부 컨테이너 |
| 주요 역할 | 사용자, 채팅, 추천 이력 등 일반 서비스 데이터 | 상품 벡터 저장 및 유사도 검색 |
| 예상 피크 | 약 464 QPS | 약 16 QPS |
| 일반적인 조회 방식 | PK·B-tree 인덱스로 소수 행 조회 | HNSW 그래프를 탐색하며 다수 벡터 비교 |
| 쿼리 1회 비용 | 비교적 작음 | 일반 조회보다 CPU·메모리 사용량이 큼 |
| 데이터 증가 요인 | DAU 증가에 따른 채팅·추천 이력 누적 | 상품 50,000개는 고정, 가격·품절 UPDATE 반복 |
| 주요 캐시 | InnoDB Buffer Pool | shared_buffers + OS 페이지 캐시 |
| 쓰기 특성 | INSERT 중심 | 크롤러의 대량 UPDATE 중심 |
| 이전 버전 정리 | Undo log와 purge | 이전 행 버전과 VACUUM |
| 주요 한계 | 높은 QPS, 커넥션 수, 데이터 누적 | HNSW 검색과 UPDATE·VACUUM의 자원 경쟁 |
| 자원 확장 | RDS 인스턴스만 독립적으로 변경 가능 | 현재는 메인 EC2 전체 사양과 함께 변경해야 함 |
| 앱 장애와의 관계 | 앱 EC2 장애와 DB가 분리됨 | 앱 EC2 장애·재배포·자원 부족의 영향을 함께 받을 수 있음 |

따라서 PostgreSQL의 문제는 MySQL보다 반드시 부하가 크다는 것이 아니라, **애플리케이션과 같은 서버에 있어 자원과 장애 범위를 공유한다는 점**이다.

### 2-6. 결론

Postgres DB를 분리한다. 단순히 1GB의 메모리로 16 QPS를 처리한다는 점이 분리의 유는 아니다. HNSW를 적용하면 V2 초기 검색량을 처리할 가능성이 있다고 판단된다.

크롤러 부하가 분리의 유일한 이유는 아니고, 더 근본적인 이유는 **ECS 애플리케이션과 PostgreSQL의 확장 방식이 다르다.**

- ECS의 애플리케이션 컨테이너는 트래픽에 따라 여러 개로 늘렸다가 줄일 수 있다. AWS도 ECS Service Auto Scaling을 통해 작업 수를 자동으로 증감시키는 구조를 제공
- Postgres — 상태를 가진 DB로, 단순히 컨테이너 개수를 늘린다고 쓰기 성능이 수평 확장되는 구조가 아니며, **EC2에 컨테이너로 종속되어 있을 경우 EC2 종료·교체 시 데이터와 DB 가용성을 별도로 보호해야 한다**

따라서 분리의 이유를 정리하면 다음과 같다.

1. **독립적인 자원 확장**
    
    PostgreSQL CPU나 메모리만 부족해도 현재 구조에서는 메인 EC2 전체를 변경해야 한다. DB를 분리하면 애플리케이션과 무관하게 DB 자원만 조정 가능하다.
    
2. **자원 경쟁 제거**
    
    현재는 Spring, FastAPI, Next.js와 PostgreSQL이 같은 EC2의 CPU·메모리를 공유한다. HNSW 검색이나 VACUUM 부하가 증가하면 앱 응답 처리에도 영향을 줄 수 있다.
    
3. **ECS 수평 확장의 병목 방지**
    
    앱 Task를 늘려도 PostgreSQL이 그대로라면 전체 처리량은 DB에서 제한된다. DB를 분리해야 애플리케이션 확장과 DB 확장을 각각 관리할 수 있다.
    
4. **상태 데이터 보호**
    
    ECS 애플리케이션 컨테이너는 교체하거나 수를 줄이기 쉬운 구조지만, PostgreSQL은 데이터를 지속적으로 보존해야 한다. 앱 실행 환경의 배포·교체·축소 주기와 DB 생명주기를 분리할 필요가 있다.
    
5. **장애 범위 분리**
    
    메인 EC2에서 메모리 부족이나 장애가 발생했을 때 앱과 PostgreSQL이 함께 중단되는 구조를 피할 수 있다.

</details>

<details><summary><h2>2.3. 기존 Backend 한계</h2></summary>
<h4>1. 사양</h4>
<ol>
<li>2vCPU</li>
<li>RAM</li>
</ol>

항목 | 예상 메모리
-- | --
OS(Amazon Linux) + Docker 데몬 | 400MB
Spring Boot(JVM) — 힙+메타스페이스+스레드스택+코드캐시 | 1.2GB
FastAPI(Python/uvicorn) | 500MB
유휴 자원 | 1.9GB
합계 | 4GB


<h4><strong>2. 가용성 측정</strong></h4>
<p>현재 요청의 80%는 채팅, 10%는 기타 API, 10%는 가상 피팅으로 이미지 생성이라고 가정했을 때</p>
<!-- notionvc: e455b2c1-e5e7-490c-b57b-11ef4d943388 -->

<details><summary>산출 방법</summary>
    
#### 1. 쇼핑 채팅 에이전트+기타 API (90%)
    
- **요청당 자원 소모:**
    - CPU: JSON 파싱 및 비동기 HTTP I/O로 매우 적음 (요청당 CPU Time **~10ms**)
        - 중간중간 이미지 데이터도 섞여있으므로 + **5ms = 15ms**
    - RAM: 대화 맥락 텍스트 데이터 (요청당 인메모리 버퍼 **~200KB 미만**)
- **자원 한계 계산:**
    - **RAM:**
        - 최대 : 스프링부트 메모리 + 여유 메모리 = 3.3GB, 요청당 100KB 소모 시 **동시 처리량 33,000건** 대기 가능
        - 최소 : 스프링부트 메모리 = 1.2GB, 요청당 100KB 소모 시  **동시 처리량 12,000건**
    - **CPU:**
        - 최대 : vCPU 2개 2(200%) / 0.015(15ms) = **133RPS**
        - 최소 : vCPU 2개(지속 CPU 사용 임계치 20%) 기준 0.4(40%) / 0.015(15ms) =  **26RPS**

#### 2. 가상 피팅 기능(10%)

- **요청당 자원 소모:**
    - CPU: Base64 인코딩/디코딩 및 Multipart 데이터 처리 (요청당 CPU Time **~30ms**)
    - RAM: 5MB 원본 이미지 2장 업로드 → Multipart/Form-data 및 파싱 버퍼 포함 요청당 **약 30MB~50MB** 순간 점유
- **자원 한계 계산:**
    - **RAM:**
        - 최대 : 스프링부트 메모리 + 여유 메모리 = 3.3GB, 요청당 50MB 소모 시 33,000MB/50MB = **동시 처리량 660건**
        - 최소 : 스프링부트 메모리 = 1.2GB, 12,000/50MB = **동시 처리량 210건**
    - **CPU:**
        - 최대 : vCPU 2개 기준 2(200%) / 0.03(30ms) = 66**RPS**
        - 최소 : vCPU 2개(지속 CPU 사용 임계치 20%) 기준 0.4(40%) / 0.03(30ms) =  **13** **RPS**

#### 3. 서비스 전체 혼합 트래픽 종합 한계 (90% : 10% 비 적용)

- 두 기능이 **9:1 비율**로 유입될 때 서비스 전체가 버티는 가중평균 한계 수치
    
    #### 1. 평균 CPU Time
    
    = ( 15ms × 0.9 ) + (30ms × 0.1 ) = 13.5ms + 3.0ms = 16.5ms
    
    #### 2. 평균 CPU RPS 한계
    
    - 최대 처리량 : 2,000(2vCPU) / 16.5ms = **121 RPS**
    - 최소 처리량 : 400(0.4vCPU) / 16.5ms = **24 RPS**
    
   #### 3. 평균 RAM 처리량
    
    = ( 0.1MB × 0.9 ) + ( 50MB × 0.1 ) = 5.09 MB/요청
    
    - 최대 동시 처리량 = 3,300MB / 5.09MB = **648건**
    - 최소 동시 처리량 = 1,200MB / 5.09MB = **239건**
   
    1건당 0.1s 소요 가정 시 RPS로 환산
   
    - **최대 RPS 6480, 최소 RPS 2390**

</details>


지표 구분 | 최소 한계 (지속 가능) | 최대 한계 (순간 피크) | 비고
-- | -- | -- | --
평균 CPU Time | 16.5 ms / 요청 | 16.5 ms / 요청 | -
평균 RAM 소모량 | 5.09 MB / 요청 | 5.09 MB / 요청 | 가상 피팅 메모리가 지배적


<h4>따라서 트래픽이 현재의 6.1배 증가시 한계에 도달한다. <strong>(DAU : 5,307명)</strong></h4>
<h3>2.3. 그외의 한계점</h3>
<h4>다운타임의 증가</h4>
<ul>
<li>
<p>현재 배포설계(중단배포 + 저트래픽 시간대 배포)에 부적합 — 다운타임 피해 규모 증가</p>
<pre><code>다운타임 60초 발생 가정
3.92 RPS(v1 peak RPS 추정치) × 60초 = 약 235개 요청 영향

다운타임 60초 발생
672 RPS(v2, 서비스 성장 가정 시 RPS 추정치) × 60초 = 약 40,320개 요청 영향
</code></pre>
<ul>
<li>배포 시간이 동일하더라도 Peak RPS가 증가하면 해당 시간 동안 실패하거나 지연되는 요청 수가 선형적으로 증가</li>
<li>추후 아키텍처 정립 후 CI/CD 재설계의 근거</li>
</ul>
</li>
</ul>
    
</details>

</details>

<details><summary><h2>3. 인프라 확장 방향</h2></summary>

<details><summary><h2>3.1. BE 인프라 확장 방향</h2></summary>

<h2>3. 서비스 성장에 따른 인프라 구조 변경</h2>
<h3><strong>3.1.1. Scale-Out VS Scale-Up</strong></h3>


#### 현재 서비스에서 중시해야할 점

**1. 고가용성**

DAU 20만 명인 현재 서비스에서 Peak Time 기준 초당 이용자 16.2명, 구매율 2%로 가정하면([참고](https://brunch.co.kr/@mobiinside/3526)), 서비스가 1분간 멈출 경우 **약** 20건의 상품 판매 기회가 즉시 손실됩니다.

16.2명×0.02×60s ≈ 19.4→약 20건/분 

즉, 장애 1분 = 매출 20건 손실이라는 직접적 비용이 발생하므로, 서비스의 고가용성이 핵심 요구사항이 됩니다.

**2. 확장성**

서비스가 성장하면서 DAU가 늘어날수록 평상시 RPS와 Peak RPS의 격차가 점점 커지고 있습니다. 고정된 자원의 인스턴스로 이 격차에 대응하려면 Peak RPS를 기준으로 설계해야 하는데, 이 경우 평상시에는 대부분의 자원이 유휴 상태로 남아 불필요한 비용 낭비로 이어집니다.

**384 vCPU × 12 RPS=4,608 RPS**

현재 서비스의 MAU 20만 명 기준 Peak RPS가 672임을 고려하면, 이 비율을 그대로 적용했을 때 최고 사양 인스턴스 1대로 감당 가능한 MAU는 다음과 같이 추산됩니다.

**4,608 / 672 × 200,000 ≈ 약 137만 명**

에이블리, 무신사 등 대형 패션 쇼핑몰의 DAU가 이미 200만 명 수준임을 감안하면, Scale-Up의 물리적 최대치(384vCPU)로도 대형 쇼핑몰 규모의 트래픽을 감당할 수 없습니다.

더 큰 문제는 이 한계에 도달하기 전 과정입니다. 서비스는 처음부터 최고 사양(384vCPU)으로 시작할 수 없으므로, 성장 단계마다 인스턴스를 순차적으로 교체해야 하며, Scale-Up 방식에서는 이 교체마다 데이터 마이그레이션(데이터 이전, 다운타임 리스크)이 반복적으로 발생합니다.

우리 서비스는 지속적으로 성장 중이므로, DAU 증가에 맞춰 이러한 서버 증설, 마이그레이션 작업이 계속 반복될 수밖에 없는 구조입니다.

#### **결론: Scale-Up의 한계**

Scale-Up(단일 인스턴스 사양 증대) 방식은 위 세 가지 요구사항과 구조적으로 충돌합니다.

| **요구사항** | **Scale-Up의 한계** |
| --- | --- |
| 고가용성 | 인스턴스가 1대이므로, 장애 발생 시 서비스 전체가 다운 - 이중화 불가능 |
| 탄력적 확장성 | 인스턴스 사양은 실시간으로 유연하게 늘렸다 줄였다 할 수 없어 Peak/평시 RPS 격차에 대응 못 함 - 유휴 비용 낭비 지속 |
| 지속적 증설 | 인스턴스 사양 증대는 물리적 상한에 도달하면 더 이상 확장 불가하며 이전 시마다 반복적으로 데이터 마이그레이션을 진행해야 함 |

**→ 따라서 Scale-Out 방식을 채택합니다.**

Scale-Out은 인스턴스를 여러 대로 분산시켜 일부 장애 시에도 나머지가 트래픽을 흡수해 가용성을 확보하고, 오토스케일링으로 Peak/평시 트래픽 변화에 맞춰 인스턴스 수를 유동적으로 조절해 비용을 최적화하며, 수평 확장이 가능해 향후 지속적인 DAU 성장에도 대응할 수 있습니다.

## 3.1.2 컨테이너 관리 방법

<h3>1. 필요성</h3>
<ul>
<li>현재 트래픽이 기하급수적으로 증가하고 있으나, 운영 인력이 적은 상황입니다. 최우선 목표는 최소한의 운영 공수로 트래픽을 안정적으로 수용하는 것입니다.</li>
<li>Scale-Out 시 관리해야 할 인스턴스가 많아집니다.</li>
<li>인스턴스의 관리 포인트(관리 도구가 없다면 수동으로 해야할 것)
<ul>
<li>OS 패치/보안 업데이트</li>
<li>인스턴스 헬스 체크</li>
<li>새 버전 배포</li>
<li>스케일링</li>
</ul>
</li>
</ul>
<h3>2. 컨테이너 관리 서비스 비교</h3>

비교 항목 | EC2 ASG | AWS ECS | Kubernetes (K8s / AWS EKS)
-- | -- | -- | --
운영 주체 및 관리 영역 | 사용자가 관리 (인스턴스, 배포 스크립트, 헬스체크, 장애 복구 로직 구성) | AWS 완전 관리형 | 컨트롤 플레인 운영 및 CNI, Ingress, 직접 관리 필요
컨트롤 플레인 비용 | 0원 (오케스트레이션 레이어 없음) | 0원 | 월 약 $73
AWS 서비스 연동성 | 높음 (EC2/ALB/CloudWatch) | 매우 높음 (IAM, ALB, CloudWatch, ECR 네이티브 통합) | AWS 전용 플러그인 별도 설치 및 관리 필요
생태계 및 오픈소스 | 없음 | AWS 생태계 중심으로 제한적 | Helm, Istio, ArgoCD, Prometheus 등 다양
배포 | AMI 재빌드(Packer) + Instance Refresh, User Data 재실행, 또는 CodeDeploy 직접 구성 | Task Definition 새 리비전 등록 → Service Update로 롤링 배포 자동화 | Deployment 리소스 기반 롤링 업데이트, Helm/ArgoCD로 GitOps 배포 파이프라인 구성 가능
스케일링 단위 | 인스턴스 전체 (예: c8g.medium 1대 = 2vCPU/4GB 단위로만 증감) | 태스크(컨테이너) 단위 | Pod 단위


<p>트래픽 시간대가 어느 정도 예측 가능하므로, Scheduled Scaling으로 피크 직전 Desired/Min.Max Capacity를 선제적으로 올려두는 방식을 검토하였다.</p>
<p><strong>한계점</strong></p>
<ul>
<li>Scheduled Scaling의 타이밍과 캡핑 값이 실제 트래픽과 정확히 맞아떨어져야만 효과가 있다. 피크 진입 시점이나 증가 속도가 예상과 조금만 어긋나도, EC2 프로비저닝 소요 시간(약 3~7분) 동안 CPU/메모리 임계치 초과로 서버 다운 위험이 그대로 재현된다.</li>
<li>특히 점심처럼 짧고 급격한 스파이크는 예측 오차가 상대적으로 크게 작용해, 대응이 실패할 경우 장애로 직결될 가능성이 높다.</li>
</ul>
<h4><strong>→ 평상시 고정 baseline은 EC2로, 트래픽 증가에 따른 Scale-Out은 Fargate로 처리하는 구조로 운영한다.</strong></h4>
<ul>
<li>인스턴스 부팅 과정이 없어 프로비저닝 시간이 EC2 대비 압도적으로 짧다 (수십 초~1분대).</li>
<li>트래픽 진입 시점의 예측 오차와 무관하게, 항상 일관되게 빠르게 반응할 수 있어 점심/저녁 피크 모두에서 안전하다.</li>
</ul>

#### Scale-Out 기준

#### 1. spring

#### 2. FastAPI

#### 평상시 인스턴스 종류 및 개수 선택

## 3.1.3. 메세지 큐 도입

#### 1. 필요성

1. **Connection/Thread 점유로 인한 동시 처리량 저하**

우리 서비스는 가상 피팅 기능을 제공하는 쇼핑 채팅 에이전트입니다. 가상 피팅을 위한 이미지 합성, 추론 작업 과정에서 개별 요청당 수 초 이상의 높은 연산 시간이 소요됩니다.

기존의 동기 처리 방식에서는 다음과 같은 한계와 서버 리소스 낭비가 발생했습니다.

- Connection 점유로 인한 서버 리소스 낭비: 가상 피팅 및 LLM 작업이 완료될 때까지 웹 서버(Spring Boot)의 Worker Thread와 HTTP Connection을 계속 유지하게 되면서, 실제 CPU 연산 없이 대기 상태로 소모되는 리소스 비용이 급증했습니다.
- 동시 처리량 저하: 소수의 동시 요청만으로도 서버의 Thread Pool이 쉽게 고갈되어, 후속 사용자의 대화 및 단순 조회 요청까지 대기하거나 타임아웃 오류가 발생하는 병목 현상이 발생했습니다.
    
    ```java
    File file = ...;
    fastApiClient.send(file);// 동기 호출
    // FastAPI 응답을 기다림
    return response;
    ```
    
    이 경우 `image`에 대한 참조가 살아 있는 동안에는 50MB 객체가 GC 대상이 되지 않기 때문에, FastAPI가 10초 동안 처리하는 동안에도 메모리에 남아 있다.
    
    - 요청당 메모리: **`50MB`**
    - 가용 메모리: **`1,200MB`**
    - 동시에 처리 가능한 요청: **`1,200 ÷ 50 = 24건`**
    
    → **24개의 요청이 동시에 메모리를 점유하는 순간 OOM 발생됨**
    
    **개선(S3 URL을 전달하는 방식)**
    
    ```java
    byte[] image = ...; 
    
    s3.putObject(image);
    
    fastApiClient.send(s3Url);
    ```
    
    → Connection을 유지하는 동안 해당 쓰레드는 사용할 수 없음
    
1. **스케일 인(scale-in) 시 처리 중 요청 유실 방지**

트래픽이 줄어 FastAPI를 종료할 때, 동기/ThreadPool 구조에서는 해당 인스턴스가 처리 중이던 요청이 그대로 종료되며 유실될 위험이 있습니다.

큐 기반 구조에서는 메시지가 처리 완료되기 전까지 큐에 남아 있으므로, Task가 스케일 인으로 종료되어도 처리하지 못한 메시지는 다시 visibility timeout 이후 다른 FastAPI가 가져가 처리합니다.

1. **인스턴스 간 작업 분배(Load Balancing)**

FastAPI가 여러 인스턴스로 떠 있을 때, 어떤 인스턴스가 어떤 요청을 처리할지 **결정**해야 합니다.

- 큐가 없는 구조(Spring Boot → FastAPI 직접 호출)에서는 이 역할을 ALB나 로드밸런서가 담당합니다. 이 방식은 요청을 어느 인스턴스로 보낼지만 결정할 뿐, 각 인스턴스가 지금 얼마나 바쁜지(처리 중인 작업 수, 예상 완료 시간)는 고려하지 못합니다. 라운드로빈이나 최소 커넥션 방식으로는, 오래 걸리는 VTON 작업이 몰린 인스턴스에 계속 새 요청이 배정되는 불균형이 생길 수 있습니다.
- 큐를 두면 여러 인스턴스가 각자 자기 처리 속도에 맞춰 큐에서 메시지를 꺼내가는 구조가 됩니다. 별도의 로드밸런싱 로직 없이 자연스러운 부하 분산이 이루어집니다.

#### 결론

**메시지 큐 도입**

#### 2. 기술 선택

**1. Redis Streams**

- 가상 피팅이나 LLM 작업은 수 초~수십 초가 걸리는 긴 작업 입니다. AI 서버 장애나 요청 폭주로 큐에 메시지가 오랫동안 대기할 경우, 메모리를 점유하여 OOM으로 인한 Redis 다운 위험이 큽니다.
- Redis는 인메모리 구조 특성상 서버가 재부팅되면 데이터가 손실될 위험이 있습니다.
- 가상 피팅의 수 초 이상 걸리는 Task 분배에는 Redis의 초저지연 연산이 필요하지 않습니다.
- 직접 운영해야 하는 미들웨어

1. **RabbitMQ**
- 지연 시간이 짧습니다.
- 우선순위 대기열을 지원합니다.
- Disk/RAM 기반으로 혼용하여 사용하기 때문에 Redis Stream 보다 안정성, 내구성이 좋습니다.
- 직접 운영해야 하는 미들웨어

1. **Kafka**
- 파티션 기반 고처리량, 디스크에 로그를 영속 저장하므로 메시지 유실 위험이 가장 낮습니다.
- Kafka는 초당 수만 건 이상의 처리량에서 이점이 극대화되는 구조라, 현재 규모에서는 어울리지 않습니다.
    - 현재는 Peak 기준, VTON 최대 사용량 초당 67건
- 직접 운영해야 하는 미들웨어

1. **AWS SQS**
- 완전관리형이라 운영 부담이 없음
- Standard Queue는 메시지가 처리될 때까지 최대 14일 보관 가능
- 디스크가 아니라 AWS가 관리하는 내구성 있는 스토리지에 저장되므로, 재부팅 시 유실 위험이 없음
- 비용을 내고 사용하는 서비스
    - 비용 산정
        - DAU 20만 중 50%가 가상 피팅을 사용한다고 가정했을 때, 하루 평균 10만개의 요청이 발생하고 한달에 300만건의 요청이 발생한다.
        
        |  | 표준 대기열(요청 1백만 개당) | FIFO 대기열(요청 1백만 개당) |
        | --- | --- | --- |
        | 처음 1백만 개 요청/월 | 무료 | 무료 |
        | 1백만~1천억 개 요청/월 | USD 0.40 | USD 0.50 |
        - 한달 평균 **1.5$** 비용 발생

#### 결론

**AWS SQS를 사용합니다.**

1. **처리량 규모가 Kafka를 요구하는 수준이 아니다.**
    - Peak 기준 VTON 사용량은 초당 67건 수준으로, Kafka가 이점을 갖는 대용량 트래픽 처리와는 워크로드 특성이 다릅니다.
2. **운영 리소스** 
    - Redis Streams, RabbitMQ는 모두 직접 운영해야 하는 미들웨어인 반면, SQS는 완전관리형이라 별도 인스턴스 프로비저닝, 장애 대응, 스케일링 튜닝이 필요 없습니다.
3. **가상 피팅 워크로드 특성**
    - 가상 피팅은 수 초~수십 초가 걸리는 긴 작업이라, Redis Streams처럼 인메모리 특성상 재부팅 시 유실 위험이 있는 구조는 부적합합니다.
    - SQS 표준 대기열은 AWS가 관리하는 내구성 있는 스토리지에 최대 14일 보관되므로, AI 서버 장애나 요청 폭주 시에도 메시지 유실 없이 안전하게 버퍼링됩니다.
4. **저렴한 비용**
    - DAU 20만 기준 가상 피팅 요청 월 300만 건을 가정해도 월 평균 **$1.5**로, RabbitMQ/Kafka를 직접 운영할 때 드는 인스턴스 비용·인건비 대비 압도적으로 저렴합니다.


</details>


<details><summary><h2>3.2. DB 인프라 확장 방향</h2></summary>

# DB(RDS) 설계 검토

## 1. V1 DB(RDS) 한계 지점 요약

| 항목 | 한계 수치 | 근거 |
| --- | --- | --- |
| CPU QPS 최소치 | 280 QPS | 쿼리 실행 속도 1ms, Baseline CPU Performance 10.4% |
| RAM QPS 최소치 | 200 QPS | 현재 RAM 용량으로는 최악의 상황 계산 결과 최소 커넥션 풀 13개이며, 200 QPS 초과 시 대기 지연 폭증으로 사용자 이탈률 증가 |
| 주요 병목 원인 | 메모리 1GB | 세션 가용 메모리 250MB 제약으로 최대 커넥션이 13개로 제한됨 |

따라서 트래픽이 늘어나 DB가 먼저 다운되는 이유는 **세션 메모리 제약**일 가능성이 크다. 계산했던 V2 예상 QPS 1,634에 비해 약 12% 정도에 해당하는 수치이다.

## 2. 해결 방안 검토

### 2-1. Primary + Standby, Multi-AZ

LookDDak은 쓰기 비중이 높다. 쓰기 비중이 67%이므로 Read Replica만으로 병목 해결이 어려운 구조다.

#### 2-1-1. 가용성

DAU 20만 명인 현재 서비스에서 Peak Time 기준 초당 이용자 16.2명, 구매율 2%로 가정하면([참고](https://brunch.co.kr/@mobiinside/3526)), 서비스가 1분간 멈출 경우 약 20건의 상품 판매 기회가 즉시 손실된다.

16.2명×0.02×60s ≈ 19.4→약 20건/분 

즉, 장애 1분 = 매출 20건 손실이라는 직접적 비용이 발생하므로, 서비스의 고가용성이 핵심 요구사항이 

따라서 장애 대응 및 유지보수 리스크 감지를 목적으로 Multi-AZ 도입 필요성이 있다. 이 구조에서는 Standby가 필요하다.

- Single-AZ DB는 장애가 났을 때 넘겨받을 대상 자체가 존재하지 않는다.
- 트래픽 대응을 Scale-up만으로 한다면 다운타임이 발생한다.

커머스 서비스이므로 가장 중요시하는 부분을 **가용성**으로 둔다.

#### 2-1-2. 확장성

Multi-AZ에서는 다음과 같은 구조가 가능하다.

```text
Primary DB: 실제 읽기/쓰기 처리
Standby DB: Primary 데이터를 동기 복제받으며 대기
```

변경 시 흐름은 다음과 같다.

1. Standby 쪽에 먼저 변경 또는 패치를 적용한다.
2. Standby가 준비된다.
3. AWS가 failover를 수행한다.
4. 기존 Standby가 새 Primary가 된다.
5. 기존 Primary는 이후 Standby 역할로 재구성된다.

DB 증설 시 인스턴스 스케일링 및 OS 패치를 Standby에 먼저 적용한 뒤 자동 failover하므로, 영향은 failover 시간으로 한정된다.

#### 2-1-3. 단점

- **Primary DB 성능 scale-up이 필요하다.** *v1 기준 db.t3.micro
  - Standby는 쓰기 트래픽을 나눠 받을 수 없다. 쓰기 성능은 Primary 한 대의 성능이 중요하다.
- 비용은 2배에 가까워지지만 성능은 그대로다. 즉, 가용성을 위한 비용이다.
- 동기 복제 때문에 쓰기가 Single-AZ보다 약간 느릴 수 있으므로, 개발 시 실측이 필요하다.
  - Primary에서 Standby로 내용을 복제하는 시간이 필요하다.
- Failover에 60~120초 정도 소요된다.

참고 자료: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html>

### 2-1-i. Primary DB Spec: Memory

V1 기준 DB의 **세션 메모리 제약**이 가장 우선적으로 해결해야 하는 병목 지점이다.

- V2 목표 DB QPS는 1,634 QPS다.
- 평균 쿼리 처리 시간은 50ms다.

```text
1초 / 50ms = 20 QPS

1,692 QPS / 20 QPS
= 약 84.6개
```

따라서 대략 85개 정도의 커넥션 수가 필요하다.

Multi-AZ 도입 시 동기 복제로 인한 쓰기 지연이 발생할 수 있다. 평균 쿼리 처리 시간이 50ms에서 60ms로 증가한다면 필요한 커넥션 수는 다음과 같이 증가한다.

```text
1,692 * 0.06
= 약 102개
```

`db.t3.medium`으로 scale-up할 경우, 다음과 같이 메모리를 분배한다고 가정한다.

```text
전체 메모리: 4,096MB
고정 오버헤드: 250MB
버퍼 풀, 즉 RAM caching 공간: 2,048MB
기타 글로벌 메모리 및 안전 여유: 200MB

4,096 - 250 - 2,048 - 200
= 1,598MB
```

참고 자료: <https://dev.mysql.com/doc/refman/8.4/en/innodb-dedicated-server.html>

1~4GiB RAM 구간에서는 공식 권장 버퍼 풀이 50%다.

#### 세션 1개 최악 메모리 가정

기존의 18MB 계산은 `MySQL 5.x/MEMORY` 임시 테이블식 계산에 가깝다.

`MySQL 8.4` 기준의 계산은 전역 RAM 한도 1GB를 먼저 잡고, 세션별로는 thread-local block, sort/join/base 메모리만 잡는 방식으로 계산한다.

참고 자료:

- <https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html>
- <https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html>

공식 문서 기준 `TempTable` 엔진은 `temptable_max_ram`이라는 **전역 메모리 한도**를 가진다. MySQL 8.4에서는 서버 메모리의 3%, 최소 1GiB, 최대 4GiB를 기준으로 하므로 1GiB로 잡는다.

```text
기존 단순 CRUD: 1.39MB
  - thread_stack
  - 네트워크 버퍼
  - 읽기 버퍼

sort_buffer_size, 정렬: 0.25MB
join_buffer_size * 2, 조인 2개: 0.50MB
TempTable 스레드 블록: 1.00MB

합계: 약 3.14MB
```

```text
1,598 - 1,024, 공용 임시 테이블
= 574MB

574 / 3.14MB
= 약 182개
```

필요량 85개 대비 약 2.1배이므로, `db.t3.medium`을 여유를 가지는 **이론적 최소 하한 스펙**으로 잡는다.

### 2-1-ii. Primary DB Spec: CPU

`db.t3.medium`은 vCPU 2개를 가진다. 따라서 1초에 사용할 수 있는 CPU 시간은 최대 2,000ms다.

1,692 QPS를 버티기 위한 쿼리 1개당 평균 CPU 시간 계산은 다음과 같다.

| 쿼리당 평균 CPU 시간 | 1초에 필요한 CPU | vCPU 2개 중 사용률 | 판정 |
| --- | --- | --- | --- |
| 0.25ms | 423ms | 약 21% | 기준선 수준 |
| 0.5ms | 846ms | 약 42% | 여유 있음 |
| 1.0ms | 1,692ms | 약 85% | 한계 근처, 대기 급증 위험 |
| 1.2ms | 2,030ms | 100% 초과 | 불가능 |

쿼리당 평균 CPU 시간이 1.0ms라고 해도 85%의 위험한 사용률을 보인다. 이 구간부터는 CPU가 문제가 되는 상황이다.

다만 T 계열 인스턴스는 기준선을 넘어도 즉시 느려지는 것이 아니라, **24시간 평균**이 기준선을 넘을 때 초과분이 과금되는 형식이다. 초과 요금은 vCPU-hour당 `$0.075`다.

피크 4시간은 85%, 나머지 20시간은 10%라고 가정하면 24시간 평균은 22.5%다. 기준선을 2.5%p 넘으므로 하루 약 1.2 vCPU-hour, 월 약 `$2.7` 수준으로 예상한다.

```text
피크 QPS: 1,692
피크는 평소의 5배

1,692 / 5
= 338 QPS

db.t3.medium = vCPU 2개
baseline CPU = vCPU당 20%

피크:
1,692 QPS * 1ms
= 1,692ms CPU/sec

vCPU 2개 총량 2,000ms 중 1,692ms 사용
= 약 85%

비피크:
338 QPS * 1ms
= 338ms CPU/sec

vCPU 2개 총량 2,000ms 중 338ms 사용
= 약 17%

피크 4시간: 85%
비피크 20시간: 17%

(85 * 4 + 17 * 20) / 24
= 약 28%
```

T3 CPU credit 초과 비용 자체는 크지 않을 것으로 예상한다. 다만 peak 시간 CPU가 80% 이상 올라가면 **응답 시간이 급격히 튈 수 있다.**

#### CPU 개수를 올려야 하는가

예산 안에서 Multi-AZ를 유지한다면, 살 수 있는 최대 vCPU는 2개급이 한계다. 따라서 다음 두 가지 방향을 검토한다.

##### 1. 같은 돈으로 더 실속 있는 CPU를 고른다: Graviton

`db.t3.medium`에서 `db.t4g.medium`으로 변경하는 방안을 검토한다.

더 실속 있는 CPU 후보는 **`db.t4g.medium`**이다.

```text
db.t3.medium
- Core Count: 1
- vCPU: 2
- Memory: 4GiB
- Processor: Intel Xeon

db.t4g.medium
- vCPU: 2
- Memory: 4GiB
- Processor: AWS Graviton2, Arm Neoverse cores
```

- `db.t3.medium`은 물리 코어 1개를 하이퍼스레딩으로 2 vCPU, 즉 논리 스레드 2개처럼 쓰는 구조에 가깝다.
- `db.t4g.medium`은 멀티스레딩을 사용하지 않으므로 병렬 처리 측면에서 더 안정적인 처리 성능을 기대할 수 있다. 이 경우 물리 코어 2개로 볼 수 있다.

참고 자료: <https://aws.amazon.com/ko/ec2/instance-types/t4/>
AWS는 T4g가 T3보다 최대 40% 더 좋은 성능을 낸다고 설명한다.

Graviton은 AWS가 직접 설계한 서버용 CPU다.
```text
Intel / AMD CPU: x86 계열
AWS Graviton CPU: ARM 계열

db.t3.medium:
Intel x86 CPU 기반

db.t4g.medium:
AWS Graviton2 ARM CPU 기반
```

RDS MySQL 접속 시 애플리케이션은 네트워크로 MySQL에 접속하므로, 별도로 애플리케이션 코드에 영향은 없을 것으로 본다.

##### 2. DB가 해야 할 일 자체를 줄인다

쿼리 수 자체를 줄이는 방향을 검토한다.

- 쿼리 왕복 줄이기
- 찜 개수 및 조회수 배치 처리
- 자주 읽는 데이터는 앱, 즉 EC2 메모리 캐시에 저장

### 2-1-iii. 비용 구조 분석

| 구성 | 월 추정 | 예산 30만원 대비 |
| --- | --- | --- |
| `db.t3.medium` Single-AZ | 약 10.2만원 | 34% |
| `db.t3.medium` Multi-AZ | 약 20.3만원 | 68% |
| `db.m5.large` Single-AZ | 약 23.1만원 | 77% |
| `db.m5.large` Multi-AZ | 약 46.2만원 | 예산 초과 |
| RDS Proxy, vCPU 2개 | 약 2.9만원 추가 | +10% |

비용이 꽤 큰 편이므로 감당 가능한지 검토해야 한다.

- ECS 비용도 함께 고려해야 한다.
- 2차 배포가 10월 중순에서 말 정도라면 한 달 정도만 켜놓는 것으로 볼 수 있으므로 감당 가능할 수 있다.
  - 9월부터 11월 17일까지 총 90만원이라고 가정한다.
  - V2 배포일이 10월 23일이라면 실제 사용 기간은 한 달이 되지 않는다.
  - V1에서 비용을 아낀다면 월 10만원 예상 기준으로 총 90만원 중 약 70~80만원을 사용할 수 있다.

| 인스턴스 | 배포 방식 | 시간당 | 월 컴퓨트 |
| --- | --- | --- | --- |
| `db.t3.medium` | Single-AZ | `$0.104/h` | `$75.92/mo` |
| `db.t4g.medium` | Single-AZ | `$0.102/h` | `$74.46/mo` |
| `db.t3.medium` | Multi-AZ, Primary + Standby | `$0.208/h` | `$151.84/mo` |
| `db.t4g.medium` | Multi-AZ, Primary + Standby | `$0.203/h` | `$148.19/mo` |

### 2-2. Multi-AZ DB Cluster

Multi-AZ DB Cluster는 다음과 같은 구조다.

```text
AZ-1: Writer DB
- 쓰기 처리
- 읽기도 가능

AZ-2: Reader DB
- 읽기 처리 가능
- 장애 시 Writer 후보

AZ-3: Reader DB
- 읽기 처리 가능
- 장애 시 Writer 후보
```

평소에도 read traffic을 받는 Reader 2대가 더 있다.

장애 시 흐름은 다음과 같다.

1. Writer 장애가 발생한다.
2. Reader 2대 중 더 적절한 1대가 새 Writer로 승격된다.
3. Writer endpoint가 새 Writer를 가리킨다.
4. 나머지 Reader는 계속 읽기 처리를 수행한다.

참고 자료: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html>

#### 장점

- Failover가 보통 35초 미만이다.
- Multi-AZ DB instance는 보통 60~120초가 소요된다.

참고 자료: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html>

#### 단점

- 비용이 크다.
- 3대가 각각 다른 AZ로 떠야 한다.
- **쓰기 DB가 여러 대인 구조는 아니다.**
  - LookDDak은 쓰기 비율이 높으므로, Multi-AZ DB Cluster의 읽기 확장 효과는 제한적일 수 있다.

어느 정도의 장애가 발생할지 예상하지 못하는 상황에서, failover 시간 단축과 read 장점을 위해 이 구조를 선택할 근거는 약할 수 있다.

가장 큰 미도입 이유는 **비용 문제**다.

| 구성 | 인스턴스 | 시간당 컴퓨트 | 월 컴퓨트 | gp3 스토리지 | 100GB 기준 월 합계 |
| --- | --- | --- | --- | --- | --- |
| Multi-AZ DB instance, Primary + Standby | `db.t3.medium` | `$0.208/h` | `$151.84` | `$0.262/GB-month` | `$178.04` |
| Multi-AZ DB cluster, Writer + Reader 2대 | `db.m6gd.large` | `$0.783/h` | `$571.59` | `$0.393/GB-month` | `$610.89` |

## 3. Read Replica, 샤딩, 파티셔닝 미도입 근거

Read Replica, 샤딩, 파티셔닝을 현재 도입하지 않는 근거는 다음과 같다.

1. 서비스 병목이 쓰기 위주의 CPU에 있고, 각 도구가 풀어주는 문제가 현재 병목과 다르다.
2. 예산 문제가 있다.
3. 도입 비용은 확실하지만, 효과는 검증되지 않았다.

### 3-1. Read Replica

- 현재 서비스 기준 읽기는 33%다.
- 읽기 요청을 전부 Replica로 넘겨도 Primary 부하는 최대 3분의 1만 줄어든다.
- 비동기로 인한 지연 발생 확률이 크다.
- 복사본이 Primary보다 늦을 수 있어, 채팅처럼 "방금 쓴 것을 바로 읽는" 기능에서 메시지가 안 보이는 문제가 생길 가능성이 있다.

### 3-2. Sharding

Primary-Standby 구조를 메인으로 가져가는 상황에서 샤딩을 적용하면, 샤드마다 Standby를 적용해야 한다. 이 경우 비용을 감당하기 어렵다.

### 3-3. Partitioning

Partitioning은 Primary의 쓰기 처리량을 직접 늘리는 해결책은 아니므로 현재 1차 대응은 아니다.

다만 `chat_message`처럼 대용량 누적 테이블에서 시간 범위 조회 및 보관 정책이 명확해지면 검토할 수 있다.

## 4. Cache 전략

피크 1,692 QPS 중 읽기 33%는 약 558 QPS다.

```text
피크 1,692 QPS 중 읽기 33%
= 약 558 QPS

쿼리당 CPU 0.7ms 가정 시:
전체 DB CPU = 1,692 * 0.7ms = 1,184ms/s
vCPU 2개 중 59%

읽기 몫 = 558 * 0.7ms = 391ms/s
vCPU 2개 중 19.5%p

캐시가 읽기의 70%를 흡수한다면:
절감 = 391 * 0.7 = 274ms/s
약 14%p 절감

DB CPU 59%에서 약 45%로 감소
```

쿼리당 CPU를 조금 늘린다고 해도, 캐시로 인한 효과는 **14%p~20%p**로 예상한다.

캐시는 의미가 없지 않지만, 지금 당장 비용을 지불하며 도입할 근거는 부족하다. 따라서 명확한 도입 트리거를 설정한다.

### 4-1. CloudFront Caching

랭킹처럼 모든 사용자에게 같은 결과를 보여주는 API는 DB까지 매번 가지 않고, CloudFront가 응답을 잠깐 저장해 두었다가 대신 응답하도록 한다.

요청 흐름은 다음과 같다.

```text
1. 사용자가 요청한다.
2. CloudFront가 요청을 받는다.
3. 캐시에 랭킹 응답이 있으면 바로 응답한다.
4. 캐시에 없으면 ALB, EC2, Spring으로 요청이 전달된다.
5. Spring이 DB를 조회한다.
6. 응답을 CloudFront가 TTL 동안 저장한다.
```

예시는 다음과 같다.

```text
첫 번째 요청:
CloudFront MISS
ALB, EC2, Spring을 거쳐 DB 조회

그 다음 60초 동안 같은 요청:
CloudFront HIT
DB에 접근하지 않음
```

참고 자료:

- <https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_CachePolicy.html>
- <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html>

CloudFront Caching의 특징은 다음과 같다.

- Redis와 다르게 ALB/EC2 부하를 줄일 수 있다.
- GET 응답에 유리하다.

### 4-2. 개인화 데이터 캐시

현재 서비스의 페르소나는 **필요할 때만 들어오는 목적형 사용자**다.

대부분의 사용자가 둘러보지 않는 재방문 간격이 긴 사용자일 것으로 예상한다.

따라서 개인화 데이터 캐시가 유의미해지는 상황은 많지 않을 것으로 예상한다.

```text
전역 데이터, 예: 랭킹 및 상품
= CloudFront, 공용 캐시

짧은 반복 조회
= 앱 메모리 캐시, 보조

개인화 데이터
= 캐시하지 않음, 적중률 낮음 및 정합성 위험
```

## 5. DB 장애 대응 방식

### 5-1. 장애 판단

Failover의 판단은 AWS에서 시행한다. RDS event 발생 시 Discord 알림 webhook을 설정하는 방향으로 검토한다.

Failover가 아닌 장애 판단의 지표는 **기능이 정상적으로 쓰이고 있는지**와 **DB가 포화되기 직전인지**를 기준으로 확인한다.

참고 자료: <https://docs.aws.amazon.com/wellarchitected/2023-10-03/framework/rel_withstand_component_failures_monitoring_health.html>

장애 판단에서는 다음 원칙을 우선한다.

> 기술 지표보다 사용자 경험 지표를 우선적으로 확인해 장애를 판단한다.

#### 5-1-1. 사용자 체감 지표

| 지표 | 이유 |
| --- | --- |
| API p95/p99 응답 시간 | 사용자가 느리다고 느끼는지 확인 |
| 5xx 에러율 | 실제 실패 발생 여부 |
| VTON 작업 실패율 | 외부 API 장애나 처리 실패 조기 감지 |
| `PROCESSING` 상태 5분 이상 체류 건수 | 고아 작업/처리 병목 감지 |
| 채팅 메시지 전송 실패율 | 핵심 기능 write 실패 감지 |
| 찜 추가 실패율 | DB write/unique/lock 문제 감지 |
| 구매 링크 클릭 수 급감 | 비즈니스 피해 직접 감지 |

#### 5-1-2. API/ALB 지표

| 지표 | 경고 | 심각 |
| --- | --- | --- |
| `TargetResponseTime p95` | 평소 대비 2배 | 평소 대비 4배 또는 1초 이상 |
| `HTTPCode_Target_5XX_Count` | 5분 연속 증가 | 에러율 1~5% 이상 |

Peak time인 11:30~13:30 및 18:00~20:00에는 별도의 기준을 잡아서 확인한다.

#### 5-1-3. DB 포화 지표

CloudWatch의 다음 지표를 확인한다.

- `CPUUtilization`
- `DatabaseConnections`
- `FreeableMemory`
- `FreeStorageSpace`
- `ReadLatency`
- `WriteLatency`
- `ReadIOPS`
- `WriteIOPS`

참고 자료: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/metrics-reference.html>

지표별 임계값은 별도로 설정한다.

#### 5-1-4. MySQL 내부 원인 지표

- 느린 쿼리
- 실행 중인 thread 수
- 느린 SQL query 색출

### 5-2. Switch Over

Switch over는 의도적으로 DB 역할 전환을 해야 하는 상황을 의미한다.

수동 switch over는 성능 저하를 해결하기 위한 수단이 아니라, **운영 작업이나 복구 훈련을 위한 통제된 전환 수단**으로 사용한다.

#### 5-2-1. 자동 Failover 하는 경우

| 상황 | 처리 |
| --- | --- |
| Primary DB 인스턴스 장애 | AWS 자동 failover |
| Primary AZ 장애 | AWS 자동 failover |
| 스토리지 장애 | AWS 자동 failover |
| 일부 OS 패치/유지보수 | AWS 관리 |
| 인스턴스 클래스 변경 중 전환 | AWS 관리 |

위와 같은 event 발생 시 Discord 알림을 송신하고, 팀 단위로 확인한 뒤 기록을 작성한다.

#### 5-2-2. 수동 Switch Over를 하지 않는 경우

| 증상 | 이유 | 대응 |
| --- | --- | --- |
| CPU 85~90% 이상 | 새 Primary도 같은 쿼리를 받으면 다시 느려짐 | 문제 SQL 확인, 쿼리 최적화 검토 |
| DBLoad 증가 | 처리할 일이 많다는 뜻 | 쿼리 최적화, 캐시, 트래픽 제한 |
| 커넥션 고갈 | 앱 커넥션 풀이 원인일 가능성 확인 | 풀 크기 축소, RDS Proxy 검토 |
| 느린 쿼리 증가 | 원인이 데이터/쿼리에 있음 | 인덱스/쿼리 수정 |
| VTON/LLM 실패 | 외부 API 문제일 수 있음 | 재시도, fallback, rate limit |
| 랭킹/검색 느림 | 쿼리 구조 문제 | 캐시 TTL 연장, 기능 임시 제한 |

#### 5-2-3. 수동 Switch Over를 하는 경우

| 경우 | 목적 | 조건 |
| --- | --- | --- |
| 정기 failover 테스트 | 실제 복구 시간 측정 | 저트래픽 시간대 |
| 인프라 변경 리허설 | 운영 절차 검증 | 롤백 계획 준비 |
| Primary 상태 이상 의심 | AWS 자동 failover가 안 됐고, 하드웨어/인스턴스 문제로 판단될 때 | AWS Health/Event, RDS 이벤트 확인 후 |

### 5-3. 백업

백업은 데이터 오삭제 및 오염 복구용이다.

RDS MySQL 기준으로 **자동 백업 + PITR** 방식을 사용한다.

참고 자료:

- <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html>
- <https://aws.amazon.com/ko/rds/features/backup/>

저장 기간은 0~35일 내로 설정 가능하다.

```text
자동 백업: ON
보존 기간: 14일
백업 윈도우: KST 03:00~04:00
수동 스냅샷: 주요 배포/마이그레이션 직전
```

자동 backup은 피크 시간대를 피해 새벽 시간대에 시행한다.

- 백업 중 몇 분간 latency가 올라갈 수 있다.
- 백업 시작 시점에 DB 부하가 무거우면 자동 백업이 건너뛰어질 수 있는 상황에 대비한다.

참고 자료: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ManagingAutomatedBackups.html>

#### 5-3-1. 수동 스냅샷 정책

수동 스냅샷은 다음 상황에서 생성한다.

- 마이그레이션 직전
- 큰 범위의 데이터 보정 작업 전

</details>

</details>

