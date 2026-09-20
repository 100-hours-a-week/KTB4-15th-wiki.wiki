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

<details><summary><h2>2.3. 기존 EC2 인스턴스 한계</h2></summary>


<h4>1. 사양</h4>
<ol>
<li>2vCPU</li>
<li>4GB RAM</li>
</ol>

항목 | 예상 메모리
-- | --
OS(Amazon Linux) + Docker 데몬 | 400MB
Nginx | 약 50MB
Next.js | 약 300MB
Spring Boot | 1.2GB
FastAPI | 500MB
PostgreSQL | 약 300MB
유휴 자원 | 약 1.3GB
합계 | 4GB


<h4><strong>2. 한계</strong></h4>
<ol>
<li><strong>DB 커넥션 수 증가가 곧바로 여유 메모리를 잠식한다</strong>
<ul>
<li>PostgreSQL은 커넥션마다 별도 OS 프로세스를 띄우며 5~10MB를 소모한다. 트래픽이 늘어 동시 커넥션이 늘면, 이는 BE/AI BE의 요청 처리용 여유 메모리와 직접 경쟁한다.</li>
</ul>
</li>
<li><strong>Next.js SSR 렌더링 부하가 API 서버 자원을 잠식한다</strong>
<ul>
<li>Next.js는 페이지가 요청될 때마다 서버 사이드 렌더링을 수행하며, 요청된 페이지의 JS 모듈은 언로드되지 않고 유지된다. 트래픽 증가로 다양한 페이지가 반복 요청되면 Next.js 자체 메모리 사용량이 점진적으로 늘어나, 백엔드 프로세스들의 여유 자원을 줄인다.</li>
</ul>
</li>
<li><strong>5개 프로세스가 서로 다른 트래픽 패턴을 가지는데 하나의 인스턴스에 묶여 있다</strong>
<ul>
<li>프론트엔드 렌더링, API 처리, DB 커넥션은 트래픽 증가 시점과 폭이 서로 다르다. 하나가 몰리면 나머지 전부가 자원을 나눠 쓰지 못해 함께 저하되며, 특정 컴포넌트만 독립적으로 확장할 수 없다.</li>
</ul>
</li>
<li><strong>버스터블 인스턴스의 성능 상한</strong>
<ul>
<li>프로세스가 늘어난 만큼 vCPU 경쟁도 심해지며, t3.medium의 20% baseline 초과 시 CPU 크레딧이 더 빠르게 소진되어 성능 제한에 조기 도달할 가능성이 커진다.</li>
</ul>
</li>
</ol>

    
</details>

</details>

<details><summary><h2>3. 인프라 확장 방향</h2></summary>

<details><summary><h2>3.1. Application 인프라 확장 방향 </h2></summary>

<h2><strong>3.1.1. Scale-Out VS Scale-Up</strong></h2>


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

<h4>1. 필요성</h4>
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
<h4>2. 컨테이너 관리 서비스 비교</h4>

비교 항목 | EC2 ASG | AWS ECS | Kubernetes (K8s / AWS EKS)
-- | -- | -- | --
운영 주체 및 관리 영역 | 사용자가 관리 (인스턴스, 배포 스크립트, 헬스체크, 장애 복구 로직 구성) | AWS 완전 관리형 | 컨트롤 플레인 운영 및 CNI, Ingress, 직접 관리 필요
컨트롤 플레인 비용 | 0원 (오케스트레이션 레이어 없음) | 0원 | 월 약 $73
AWS 서비스 연동성 | 높음 (EC2/ALB/CloudWatch) | 매우 높음 (IAM, ALB, CloudWatch, ECR 네이티브 통합) | AWS 전용 플러그인 별도 설치 및 관리 필요
생태계 및 오픈소스 | 없음 | AWS 생태계 중심으로 제한적 | Helm, Istio, ArgoCD, Prometheus 등 다양
배포 | AMI 재빌드(Packer) + Instance Refresh, User Data 재실행, 또는 CodeDeploy 직접 구성 | Task Definition 새 리비전 등록 → Service Update로 롤링 배포 자동화 | Deployment 리소스 기반 롤링 업데이트, Helm/ArgoCD로 GitOps 배포 파이프라인 구성 가능
스케일링 단위 | 인스턴스 전체 (예: c8g.medium 1대 = 2vCPU/4GB 단위로만 증감) | 태스크(컨테이너) 단위 | Pod 단위


<ul>
<li>현재 서비스는 트래픽에 대응하는것이 최우선 과제</li>
<li>K8S를 사용하면 다양한 <strong>오픈소스 생태계</strong>를 이용할 수 있지만 이러한 오픈소스 생태계는 현재 우선적으로 필요한 것이 아니다.</li>
<li>개발 인원이 서비스 트래픽에 비해 부족한 상황이므로, K8s를 선택한다면 많은 운영 리소스가 필요하고, EC2 ASG를 선택한다면 오케스트레이션 기능(장애 복구, 배포 자동화, 지표 연동)을 직접 구현해야 하는 리소스가 필요하다.</li>
<li>BareMetal로 K8s를 운영하면 운영 비용이 없지만 훨씬 더 많은 엔지니어링 시간이 필요하고, EKS를 사용한다면 클러스터당 $73의 고정 비용이 발생한다.</li>
<li>EC2 ASG는 고정 비용은 없으나, ECS/K8s가 기본 제공하는 기능(컨테이너 레벨 장애 복구, 정형화된 롤링 배포, 표준화된 오토스케일링 지표 연동)을 직접 구성해야 한다.</li>
<li>EC2 ASG는 실패 감지·자동 롤백 로직을 전부 직접 구축해야 한다.</li>
<li>ECS는 Task Definition 리비전 기반으로 롤백이 쉽다. Deployment Circuit Breaker를 켜두면 배포 실패 시 자동으로 이전 버전으로 되돌아가는 것까지 관리형으로 제공된다.</li>
<li>EC2 ASG의 스케일링 단위는 고정적으로 정해져있다. ECS는 Fargate 등태스크 정의 자체를 더 작은 단위(0.25vCPU 등)로 쪼갤 수 있어서, 필요한 용량에 더 촘촘하게 맞춰 태스크 수를 늘릴 수 있다.</li>
</ul>
<h4>3. 결론</h4>
<ul>
<li>현재 상황에서 적은 인원으로 많은 인스턴스를 동시에 운영하기 위해서는 AWS의 완전 관리형 서비스인 ECS를 쓰는 것이 적절하다.</li>
</ul>
<h4>4. ECS 한계 지점</h4>
<ol>
<li><strong>AWS 인프라 종속성</strong></li>
</ol>
<ul>
<li>ECS는 AWS 전용 서비스이다. Task Definition, IAM Role, ALB 연동 등 모든 설정이 AWS 생태계에 맞춰져 있으므로, 추후 GCP, Azure, 또는 On-premise로 인프라를 이전하거나 멀티 클라우드를 구축할 때 <strong>모든 인프라 설정을 처음부터 다시 작성</strong>해야 한다.</li>
</ul>
<ol>
<li><strong>유연성</strong></li>
</ol>
<ul>
<li>K8s의 경우 Pod의 배치 전략을 활용(동일한 유형의 Pod가 한 서버에 몰리지 않도록 강제로 분산 배치 등)해 세밀한 애플리케이션 스케줄링을 구현할 수 있지만, ECS는 상대적으로 스케줄링 제어 옵션이 단순하다.</li>
</ul>
<ol>
<li><strong>제한적인 오픈소스 생태계</strong></li>
</ol>
<ul>
<li>오픈소스 생태계에서 활성화된 Helm, ArgoCD(GitOps), Prometheus Operator 등의 K8s 전용 도구들을 ECS 환경에서는 직접 사용할 수 없으며, AWS 전용 도구에 의존해야 한다.</li>
</ul>

<h2>3.1.3. 오토스케일링</h2>
<h2><strong>1. 필요성</strong></h2>
<ul>
<li><strong>고정 사양 산정 시의 장애 리스크</strong>
<ul>
<li>피크 트래픽(Peak 672 RPS)에 맞춰 인프라 스펙을 고정할 경우, 이벤트나 마케팅 등으로 인한 예상치 못한 트래픽 스파이크 발생 시 CPU/메모리 임계치를 초과하여 서버 다운 및 서비스 중단으로 이어집니다.</li>
</ul>
</li>
<li><strong>과도한 프로비저닝으로 인한 비용 낭비</strong>
<ul>
<li>돌발 트래픽을 방어하기 위해 인프라를 상시 대규모로 구축해 둘 경우, 트래픽이 적은 야간 및 평시 시간대에 유휴 자원이 발생하여 인프라 비용 효율성이 저하됩니다.</li>
</ul>
</li>
<li><strong>결론</strong>
<ul>
<li>트래픽의 변동성에 유연하게 대응하기 위해 <strong>Auto Scaling을 도입</strong>합니다. 평시에는 최소한의 인스턴스로 비용을 최적화하고, 트래픽 증가 시 동적으로 자원을 확장하여 서비스 안정성과 비용 효율성을 동시에 확보합니다.</li>
</ul>
</li>
</ul>
<h2>2. Scale-out 프로비저닝 방법</h2>
<h4>1. Fargate vs <strong>EC2 launch type</strong></h4>

비교 항목 | Fargate | EC2 launch type
-- | -- | --
프로비저닝 속도 | 수십 초~1분대 (인스턴스 부팅 과정 없음) | 약 3~7분
과금 단위 | 태스크 실행 시간만 | 인스턴스가 떠 있는 시간 전체
동일 스펙 단가 | EC2 대비 20~30% 높음 | 기준가


<ul>
<li>인스턴스 부팅 과정이 없어 프로비저닝 시간이 EC2 대비 짧다.</li>
<li>트래픽 진입 시점의 예측 오차와 무관하게, 항상 일관되게 빠르게 반응할 수 있어 점심/저녁 피크 모두에서 안전하다.</li>
<li><strong>결론</strong>
<ul>
<li><strong>평상시 고정 baseline은 EC2로, 트래픽 증가에 따른 Scale-Out은 전량 Fargate로 처리하는 구조로 운영한다.</strong></li>
</ul>
</li>
</ul>
<h4>2. Scale-Out 기준</h4>
<ol>
<li><strong>Scheduled Scalling</strong></li>
</ol>
<ul>
<li>특정 시각에 미리 정해둔 용량으로 자동 조정하는 방식.</li>
<li>트래픽 패턴이 요일·시간대별로 반복되고 예측 가능할 때 유효하다. 예측이 실제 트래픽과 어긋나면(피크가 예상보다 일찍 오거나 크면) 대응이 늦어 장애로 이어질 수 있다</li>
</ul>
<ol>
<li><strong>Target Tracking</strong></li>
</ol>
<ul>
<li>특정 지표(예: CPU)가 목표값(예: 70%)을 유지하도록 AWS가 알아서 필요한 용량을 계산해서 조정하는 방식.</li>
</ul>
<ol>
<li><strong>Scheduled Scalling + Target Tracking</strong></li>
</ol>
<ul>
<li>룩딱은 점심, 저녁 피크 시간대가 대략적으로 존재한다. 그 시간대의 최소 용량 하한선을 Scheduled Scaling으로 미리 설정하고 Traget Tracking 으로 Scale-Out 하도록 결정한다.
<ul>
<li><strong>한계점</strong>
<ul>
<li>Scheduled Scaling으로 미리 올려둔 용량은, 예측한 피크가 실제로 안 오면 그대로 유휴 비용이 된다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<ol>
<li><strong>결론</strong></li>
</ol>
<ul>
<li>Scheduled Scaling은 예측 타이밍이 실제 트래픽과 정확히 맞아야만 효과가 있다. 따라서 초기에는 <strong>Target Tracking 방식으로 운영을 진행하며</strong> 스케일 아웃 속도가 트래픽 속도보다 떨어질 때 Schedule Scaling 방식을 고려해보도록 한다.</li>
</ul>
<h2>3. Target Tracking Scale-In-Out 기준</h2>
<h2>1. Spring Boot</h2>
<h4>1. 병목 지점</h4>
<p>Spring Boot는 인증/인가, DB CRUD, FastAPI로의 요청 중계, 가상피팅 job 생성/상태 관리를 수행하는 오케스트레이션 계층이다.</p>
<p>이 I/O 대기를 WebClient와 큐+webhook 구조로 스레드 점유에서 제거하면, 남는 부하는 순수 연산(JSON 파싱, ORM 매핑, Base64 디코딩)뿐이다.</p>
<h4>2. 기준 지표 선정</h4>
<p><strong>1. RAM</strong></p>
<p>JVM(G1 GC)은 힙을 확장한 뒤 GC로 객체를 회수해도 그 크기를 OS에 즉시 반환하지 않는다.</p>
<p><a href="https://openjdk.org/jeps/346">https://openjdk.org/jeps/346</a></p>
<p><a href="https://simonis.github.io/Memory/Uncommit.html">https://simonis.github.io/Memory/Uncommit.html</a></p>
<p>부하가 줄어도 메모리 그래프가 내려가지 않아 Scale-In 판단이 왜곡되므로 트리거로 사용하지 않는다.</p>
<p><strong>2. ThreadPool 사용률</strong></p>
<p>쓰레드 풀을 늘려도 개별 I/O 요청 자체는 빨라지지 않으며, 다운스트림(DB 커넥션 풀)이 이미 포화 상태라면 병목이 그쪽으로 옮겨갈 뿐 처리량이 늘지 않는다.</p>
<p><a href="https://atlasofengineering.com/computer-engineering/connection-pool-saturation/">https://atlasofengineering.com/computer-engineering/connection-pool-saturation/</a></p>
<p><strong>3. CPU</strong></p>
<ul>
<li>I/O 대기가 논블로킹·큐 구조로 제거되어 있어, 남은 부하가 전부 순수 연산이며 인스턴스 수에 비례해 분산된다.</li>
<li>요청 종류와 무관하게 실제 소모된 연산량을 그대로 반영하므로 트래픽 구성 변화에 자동 대응한다.</li>
</ul>
<p><strong>→ CPU 사용량 지표를 기준으로 스케일아웃 한다. 실제 운영시 병목을 관측하고 재조정 한다.</strong></p>
<h4>3. Scale-Out</h4>
<ul>
<li>목표값은 70%로 하고 실제 운영시 병목을 관측하고 조정 한다.</li>
<li>Cooldown은 한 번 Scale-Out이 일어난 직후, 그 조정이 지표에 실제로 반영될 때까지 다음 스케일링 판단을 잠깐 쉬는 대기 시간을 뜻한다. 컨테이너 시작 시 워밍업 CPU 스파이크가 발생하는데 이를 트래픽으로 판단하지 않도록 3분으로 설정한다.</li>
<li>CPU가 70%를 순간적으로 찍었다가 바로 내려가는 경우 (예: GC 일시 정지, 가상피팅 한두 건 몰림)의 경우를 대비하여 지속시간은 3분으로 설정한다.</li>
</ul>
<p><strong>Target :</strong> ECSServiceAverageCPUUtilization<br>
<strong>목표값 :</strong> 70%<br>
<strong>지속시간 :</strong> 3분<br>
<strong>Cooldown :</strong> 3분</p>
<h4><strong>4. Scale-In</strong></h4>
<ul>
<li>Target Tracking 기준 지표는 Scale-Out과 동일하게 CPU 사용량으로 하며, 값은 70%로 한다. Scale-Out과 다른 임계값을 쓰면 두 정책이 서로 다른 기준점을 놓고 경합해 예측하기 어려운 동작이 생기므로, 같은 목표값을 유지한다.</li>
<li>지속시간은 15분으로 설정한다. Scale-Out(3분)보다 훨씬 길게 잡는 이유는 리스크가 비대칭이기 때문이다. Scale-Out을 놓치면 요청 실패·지연 폭증으로 직결되지만, Scale-In이 몇 분 늦어도 그 시간만큼 비용이 조금 더 나가는 정도다.</li>
<li>Cooldown은 15분 이상으로 설정한다. 트래픽이 순간적으로 빠졌다가 금방 다시 몰리는 경우, Scale-In 직후 곧바로 Scale-Out이 재발동하면 컨테이너 종료, 재시작, 워밍업 비용이 반복된다. Cooldown을 길게 둬서 이런 쓰레싱을 방지한다.</li>
</ul>
<p><strong>Target :</strong> ECSServiceAverageCPUUtilization<br>
<strong>목표값 :</strong> 70%<br>
<strong>지속시간 : 15</strong>분<br>
<strong>Cooldown : 15</strong>분</p>
<h2>2. FastAPI</h2>
<h4>병목 지점</h4>
<p>Chat과 가상피팅이 같은 프로세스에서 도는데, 가상피팅은 이미지 파일 자체를 메모리에 들고 처리하는 게 결정적 차이다.</p>
<p>큐에 쌓인 만큼 동시에 다 처리하던 기존 구조에서는, 가상피팅 요청이 몰리면 이미지 여러 장이 동시에 메모리에 얹히면서 Chat이 쓸 메모리까지 잠식한다. 최악의 경우 OOM으로 서비스 전체가 죽는다.</p>
<h4>작업 큐(SQS) 제한</h4>
<p>동시 처리 제한이 없다는 건, 큐에 100개가 쌓여있으면 100개를 한꺼번에 다 끌어다 처리한다. 그럼 이미지 100장이 동시에 서버 메모리에 적재되어 OOM이 발생한다. 따라서 SQS에 동시 처리 제한을 걸어둔다.</p>
<pre><code>동시 처리 개수 = 5건 (실측 전 임시값, 보수적으로 시작)
</code></pre>
<p>정확한 상한은 이미지당 실제 메모리 사용량을 측정한 뒤 재산정하고, 운영하며 단계적으로 상향한다.</p>
<h4>기준 지표 산정</h4>
<p><strong>1. RAM</strong></p>
<p>워커 프로세스는 각자 독립된 메모리 공간을 가지며, 워커 수가 늘어날수록 총 메모리 요구량도 그만큼 늘어난다. 하지만 이것은 부하에 따라 늘고 주는 지표가 아니라 워커 수라는 고정 설정에 종속된 값이라, Scale-Out/In 판단 지표로는 부적합하다.</p>
<p><strong>2. CPU</strong></p>
<p>크게 부하가 가는 작업은 이미지 처리(S3 다운로드 복호화, 멀티파트 인코딩, VTON API 호출 시 암호화 등)다. 다만 SQS/큐 쪽에 동시 처리 제한을 걸어뒀기 때문에, 큐에 몇 건이 쌓여 있든 실제로 CPU 연산이 발생하는 건 그 건수 뿐이다.</p>
<p><strong>3. SQS</strong></p>
<p>가상피팅 요청이 몰리는 동안 CPU는 계속 낮게 유지되어 오토스케일링이 필요없다고 판단하지만, 실제로는 큐에 작업이 계속 쌓이면서 사용자들이 오래 대기하는 상황이 생길 수 있다.</p>
<p><strong>→ 따라서 큐의 깊이를 기준으로 오토스케일링을 진행한다</strong></p>
<h4>Scale-Out</h4>
<p><strong>Target :</strong> ApproximateNumberOfMessagesVisible<br>
<strong>목표값 : 10건 이상<br>
지속시간 : 3</strong>분<br>
<strong>Cooldown : 3</strong>분</p>
<h4>Scale-In</h4>
<p><strong>Target :</strong> ApproximateNumberOfMessagesVisible<br>
<strong>목표값 : 10건 미만<br>
지속시간 : 15</strong>분<br>
<strong>Cooldown : 15</strong>분</p>
<h2>3. Next.js</h2>
<h4>병목 지점</h4>
<p><strong>SSR 렌더링은 순수 CPU 연산</strong>이다. Next.js는 React 컴포넌트 트리를 HTML로 변환하는 실제 계산을 서버에서 수행한다.</p>
<h4>기준 지표 산정</h4>
<p><strong>CPU</strong></p>
<ul>
<li>SSR 렌더링 자체가 CPU 연산이므로, 요청량 증가가 CPU 사용률에 직접 반영된다.</li>
</ul>
<h4>Scale-Out</h4>
<p><strong>Target :</strong> ECSServiceAverageCPUUtilization<br>
<strong>목표값 :</strong> 70%<br>
<strong>지속시간 :</strong> 3분<br>
<strong>Cooldown :</strong> 3분</p>
<h4>Scale-In</h4>
<p><strong>Target :</strong> ECSServiceAverageCPUUtilization<br>
<strong>목표값 :</strong> 70%<br>
<strong>지속시간 :</strong> 3분<br>
<strong>Cooldown :</strong> 3분</p>
<h2>4. 로드밸런서</h2>
<h4>1. 기존</h4>
<p>기존 v1 아키텍처는 EC2 위에서 Nginx를 리버스 프록시로 직접 운영했다. v2에서는 Spring/FastAPI/Next.js 세 서비스 모두 오토스케일링 되는 구조로 설계되어 있다.</p>
<h4>2. Nginx를 유지할 경우의 문제</h4>
<ul>
<li>Nginx는 프록시할 대상을 설정 파일에 IP/포트로 고정해두는 구조다. Fargate Task는 뜰 때마다 새로운 IP를 할당받으므로, Task가 오토스케일링으로 증감할 때마다 Nginx 설정을 갱신하고 리로드해야 한다.</li>
<li>Nginx 자체도 별도의 관리 대상이 된다.</li>
</ul>
<h4>3. ALB 전환</h4>
<p><strong>ECS와의 연동성</strong></p>
<p>ECS 서비스를 ALB의 Target Group에 등록하면, Task가 새로 뜨거나 종료될 때 ECS가 자동으로 Target Group에 등록/해제한다. Scale-Out으로 Task가 늘어나는 즉시 ALB가 해당 Task를 트래픽 대상에 포함시키며, 별도의 수동 설정 갱신이 필요 없다.</p>
<p><strong>Health Check가 ECS 스케줄러와 직결됨</strong></p>
<p>ALB Target Group의 Health Check 실패가 ECS 스케줄러에 직접 전달되어, 비정상 Task를 자동으로 종료하고 새 Task로 교체한다. Nginx로 동일 기능을 구현하려면 별도의 헬스체크 로직과 ECS API 연동을 직접 구축해야 한다.</p>
<!-- notionvc: 64573c06-d016-470f-b6b4-fa1c212cc3ca -->

## 3.1.4. 메세지 큐 도입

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

## 3. Postgres DB 인프라 확장 방향

### 3-1. 분리 방식

| 방법 | 장점 | 단점 |
| --- | --- | --- |
| ECS에서 PostgreSQL 실행 | 현재 Docker 구조 재사용 | Task·볼륨·failover 관리가 복잡 |
| 전용 EC2에 직접 설치 | 자유도가 높고 인스턴스 비용만 비교하면 저렴 | OS 패치, 백업, 장애 복구, 복제, 모니터링을 직접 담당 |
| RDS for PostgreSQL | 백업·복구·모니터링·스토리지·Multi-AZ 관리, pgvector 지원 | EC2보다 비용이 높고 OS 접근 불가 |
| Aurora PostgreSQL | 자동 확장과 높은 가용성 | 현재 5만 벡터·18 QPS에는 비용과 구조가 다소 과함 |
| 별도 벡터 DB | 벡터 검색에 특화 | 상품 RDB와 분리되어 데이터 동기화 필요 |

RDS가 제일 적합하다고 판단하다. 근거는 다음과 같다.

1. **RDS PostgreSQL은 pgvector와 HNSW를 공식 지원**
    
    SQL과 데이터 모델을 크게 바꾸지 않고 이전 가능하다.
    
    https://aws.amazon.com/ko/rds/postgresql/
    

1. **운영 인력이 적은 상황에 부합**
    
    RDS는 자동 백업과 특정 시점 복구를 제공하고, 필요하면 Multi-AZ 장애 조치도 적용할 수 있다.
    
    https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ManagingAutomatedBackups.html
    
    https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html
    

V2에서는 애플리케이션이 ECS Task 단위로 생성·교체·확장된다. PostgreSQL을 같은 ECS 환경에서 운영하면 앱 배포와 DB 생명주기가 결합되고, 영구 볼륨과 장애 복구를 직접 관리해야 한다.

RDS PostgreSQL을 선택하면 현재 PostgreSQL과 pgvector 구조를 유지하면서 다음 운영 기능을 AWS에 맡길 수 있다.

- 자동 백업과 특정 시점 복구
- DB 모니터링
- 스토리지 확장
- 인스턴스 클래스 변경
- 필요 시 Multi-AZ 전환
- pgvector와 HNSW 사용

Aurora는 Aurora는 데이터를 3개 AZ에 분산해 6개 복사본으로 저장합니다. 저장 공간도 자동으로 증가한다.

https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html

제외 이유는 다음과 같다.

1. 더 강력한 데이터 복제 모델과 빠른 장애 복구 메커니즘을 제공하지만, DB 부하가 짧은 시간에 크게 변하는 형태에 적합 — 현재 부하는 수십 배로 변하는 구조는 아님(고정 형태의 RDS 적합)
2. 시간대마다 부하 차이가 매우 큰 구조는 아님

현재는 Aurora의 자동 확장과 고가용성에 비용을 지불해도 사용하는 기능이 적기 때문에 일반 RDS PostgreSQL이 더 적합하다.

### 3-2. RDS spec

| 계열 | 대표 사양 | CPU 특성 | 적합한 상황 |
| --- | --- | --- | --- |
| `t` | small 2GB, medium 4GB | 버스터블 | 평균 부하는 낮고 일시적 피크가 있음 |
| `m` | large 2 vCPU / 8GB | 지속 성능 | CPU와 메모리를 꾸준히 사용 |
| `r` | large 2 vCPU / 16GB | 메모리 최적화 | 데이터·인덱스가 수 GB 이상 |
| `c6gd` | large 2 vCPU / 4GB | 컴퓨팅 최적화 | 지속적인 고CPU 연산 |

현재 lookddak postgres의 특징은 다음과 같다.

```
상품 테이블: 약 323MB
HNSW 인덱스: 약 500MB
디스크상 총크기: 약 823MB 이상
피크 검색: 18 QPS
갱신 요청: 약 13.9건/초
```

서비스 트래픽 분석 상, 직장인의 점심 시간 및 퇴근 시간대에 트래픽이 몰릴 것으로 예상되기 때문에 일시적 peak가 있는 트래픽이 주될 것으로 예상된다. 하루 종일 CPU를 지속적으로 사용하는 것이 명확히 확인되지 않는 상황이므로 처음부터 비싼 M·R 계열을 선택할 근거가 부족하다. 짧은 피크를 처리하면서 비용이 낮은 `t4g`가 현재는 가장 합리적이라고 판단했다.

다만 CPU 사용이 기준선을 계속 넘고 크레딧 추가 과금이 발생한다면 `m` 계열로 변경한다.

시작 spec은 `t4g.small` 로 한다.

상품 테이블 약 323MB, HNSW 인덱스 약 500MB, 총 약 800MB정도의 메모리가 예상되므로 2GB의 메모리는 적절할 것으로 판단된다.

```
2GB 메모리
├─ shared_buffers
├─ OS 페이지 캐시
├─ PostgreSQL 백엔드 프로세스
├─ 연결별 쿼리 메모리
├─ autovacuum
├─ WAL 관련 메모리
└─ RDS 관리·OS 예약 메모리
```

다만 t4g.small 생성후, 50,000개 상품 적재 및 HNSW 생성 후 검색 18QPS, 크롤러 혼합 부하 테스트 시행 후 부족하면 medium으로 변경한다.

### 3-3. 확장성

Lookddak 서비스의 경우 커머스의 성격을 띄기 때문에 장애 시 구매 전환율의 저하로 이어져 손실이 발생하기에, 가용성이 중요하다고 판단해 다음 세 가지를 고려했다. postgres는 50,000개의 상품이 저장되는 상품 추천용 vector DB이므로 대부분이 read 작업이므로 replica를 함께 고려한다.

1. Multi-AZ
2. Read Rpelica
3. Single-AZ

|  | Single-AZ | Read Replica | Multi-AZ |
| --- | --- | --- | --- |
| 피크 18 QPS 처리 | 가능 | 가능 | 가능 |
| working set 823MB 캐시 | 2GB 인스턴스로 충분 | 동일 | 동일 |
| 평소 검색 지연 | 동일 | 동일(약간 유리) | **동일** |
- Multi-AZ는 더 나은 성능을 제공하지는 않음
- Read replica는 읽기를 분산하지만, 18 QPS에서는 굳이 나눌 필요 없음

5만 벡터와 피크 18 QPS는 단일 `db.t4g.small`에서 처리할 가능성이 높다고 보인다. 다만 HNSW 검색과 크롤러 갱신을 동시에 실행하는 부하 테스트의 필요성은 있어 보인다.

**샤딩은 제외했다.**

- 벡터 개수 50,000 — 샤딩을 도입하기에는 수치가 작음
- HNSW가 단일 인스턴스 메모리·스토리지에 충분히 들어갈 것으로 판단
- 주로 read 작업이 대부분

현재로서 샤딩을 적용하면 성능 이득보다 라우팅·장애·마이그레이션·백업 복잡성이 더 커질 것이라고 판단했다.

PostgreSQL은 Single-AZ로 운영한다. 근거는 비용이 아니라 **장애 영향 범위**다. 

- **상품 스냅샷이 MySQL에 남아 있어 Postgres 장애 시에도 인기 상품 기반 추천으로 우회할 수 있음**
    
    — 이 DB의 장애는 전체 서비스 중단이 아니라 추천 품질 저하로 한정됨
    
- 5만 건의 데이터 갱신(UPDATE) 작업은 한 시간 정도에 분산한다면 초당 약 14건 — 검색 18 QPS와 합쳐도 단일 Postgres가 처리할 가능성이 높아보임
    - 변경된 상품만 UPDATE
    - 크롤러 한 시간 이상에 걸쳐 분산, 검색 peak 시간과 겹치지 않게 설정
- 인스턴스 클래스 변경과 패치 작업에서는 Single-AZ 다운타임이 발생하므로 트래픽이 적은 시간대에 수행
- 추천 중단이 핵심 흐름 장애로 이어지는 시점(fallback 미구현, RTO 요구 강화)에는 Multi-AZ로 전환 고려

**최종 구조**

```
                   ┌─ 정상 ─→ RDS PostgreSQL
ECS FastAPI Task ──┤           + pgvector
                   │           + HNSW
                   │
                   └─ 장애 ─→ MySQL 최근 추천 결과
                               또는 인기 상품

EventBridge Scheduler
        ↓
ECS 크롤러 Task 1개
        ↓
RDS PostgreSQL Primary
```

**현재 수치만으로 Read Replica나 Multi-AZ가 필수인 것은 아니라고 판단했다.** 다만 `db.t4g.small`도 처리 가능하다고 확정된 사양이 아니라 검증 후보이다.

 V2 초기에는 Single-AZ와 자동 fallback으로 서비스 가용성을 확보하고, 혼합 부하 테스트와 장애 테스트 결과에 따라 `medium`, `m` 계열, Multi-AZ를 각각 독립적으로 결정한다.

Multi-AZ는 다음 중 하나가 확정되면 적용한다.

- PostgreSQL 장애가 상품 조회나 구매 기능까지 중단시킨다.
- 이전 추천 결과로 대체하는 방식이 정상적으로 작동하지 않는다
- 장애 테스트에서 Single-AZ 복구 시간이 서비스 목표를 초과한다.
- fallback 적용 시 구매 전환율 손실이 Multi-AZ 추가 비용보다 커진다.

### 3-4. 확장 단계 및 전환 기준

| 단계 | 구성 | 다음 단계 전환 기준 |
| --- | --- | --- |
| 1단계 | `db.t4g.small` | 혼합 테스트 기준 미달 |
| 2단계 | `db.t4g.medium` | 메모리·디스크 읽기가 병목일 때 |
| 3단계 | `m` 계열 | CPU 크레딧이 반복적으로 소진되거나 지속 CPU 부하 발생 |
| 4단계 | Read Replica | 인스턴스 상향 후에도 읽기 부하 때문에 검색 SLO 미달 |
| 5단계 | 파티셔닝·샤딩 | 단일 Primary와 Replica로 처리할 수 없는 데이터 규모 도달 |

### 3-5. 백업 및 복구 — S3

RDS PostgreSQL의 운영 데이터와 백업 데이터는 다음과 같이 구분된다.

```
RDS PostgreSQL
├─ 운영 데이터: RDS의 EBS 기반 DB 스토리지
└─ 복구용 데이터: RDS가 관리하는 자동 백업과 스냅샷
```

- 상품 데이터를 사용자의 S3 버킷에 원본 파일 형태로 저장하는 구조는 아님
- RDS가 자동 백업과 스냅샷을 AWS 내부의 S3 기반 백업 스토리지에 저장하고, 사용자는 이를 RDS 콘솔을 통해 관리
- 직접 S3 버킷으로 스냅샷을 내보내는 기능은 별도의 기능이며 현재 구조에서는 사용하지 않음

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html

https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ExportSnapshot.html

초기 백업 정책은 다음과 같이 설정한다.

```
자동 백업: 활성화
보존 기간: 7일
특정 시점 복구(PITR): 활성화
수동 스냅샷:
  **- 대규모 데이터 갱신 전
  - 스키마 마이그레이션 전
  - 주요 배포 전**
Cross-Region 백업: 초기에는 사용하지 않음
스냅샷 S3 Export: 사용하지 않음
```

자동 백업을 사용하면 보존 기간 안의 특정 시점으로 복구할 수 있다. 다만 기존 DB가 즉시 되돌아가는 것이 아니라, 백업으로부터 **새로운 RDS 인스턴스를 생성한 뒤 애플리케이션 연결 대상을 변경하는 방식**이다.

#### 장애 발생 시 복구 흐름

```
1. PostgreSQL 연결 실패 감지
2. 추천 요청을 MySQL 기존 추천 결과 또는 인기 상품으로 전환
3. RDS 인스턴스 복구 상태 확인
4. 필요하면 자동 백업 또는 스냅샷으로 새 RDS 복구
5. HNSW 인덱스와 검색 결과 검증
6. ECS의 PostgreSQL 연결 대상을 복구된 RDS로 변경
7. 추천 재개
```

### 3-6. ECS 사용에 따른 주의점

1. **커넥션 풀**
    
    ECS에서는 Task마다 독립된 풀이 만들어지는데, rolling 배포를 한다고 가정하면 구 버전과 신 버전 task가 동시에 뜨는 상황이 발생해 메모리 부족이 발생할 수 있다.
    
    ```
    //ex.
    
    평상시:
    10 Task × 풀 5 = 50개
    
    배포 중:
    20 Task × 풀 5 = 100개
    
    추가 커넥션:
    크롤러 2개
    마이그레이션 1개
    개발·운영 접속 여유
    ```
    
    가능한 모든 connectin(max_connections)를 모두 앱에 할당하지 않고 전체 커넥션 예산을 ECS 설계에 따라 조절해야 한다. — 코드 레벨에서의 조정
    

1. **마이그레이션 시 주의**
    
    ECS에서 여러 task 동시 시작시, 마이그레이션은 앱과 분리해 한 번만 시행하도록 한다.
    
    ```
    1. 새 애플리케이션 이미지 생성
    2. 마이그레이션 전용 ECS RunTask 1개 실행
    3. 마이그레이션 성공 확인
    4. ECS Service rolling deployment
    ```
    

## 4. BE DB 인프라 확장 방향

|  | PostgreSQL(벡터) | MySQL(서비스 DB) |
| --- | --- | --- |
| 데이터 | 5만 건 고정, 변하지 않음 | **매일 쌓임** (30일 20~21GB) |
| 워크로드 | 읽기 100%, 피크 18 QPS | **쓰기 74%**, 피크 464 QPS |
| 잃으면 | S3 원본으로 재생성 | **복구 불가** (회원·채팅·찜) |
| 스냅샷 | 하나로 영구 유효 | **찍는 순간부터 낡음** |
| 결론 | Single-AZ |  |

샤딩은 제외했다. 이유는 아래와 같다.

1. **현재 트래픽 형태와 맞지 않음**
    
    
    | 샤딩에 적합한 조건 | 우리 수치 | 판정 |
    | --- | --- | --- |
    | 단일 writer 쓰기 한계 초과 | 피크 **345 write QPS** | 단일 인스턴스 범위 |
    | 데이터가 한 인스턴스 초과 | 30일 **20~21GB** | 인스턴스 scale-up(작은 폭) |
    | working set > 최대 인스턴스 메모리 | 최악 **2.53GB** | 8GB 인스턴스로 수용 |
    
    현재는 MySQL 한 대의 저장 공간이나 쓰기 성능이 한계에 도달한다는 결과는 도출되지 않는다.
    
2. 샤딩 전에 고려해볼 요소들(더 적은 비용)이 우선적으로 있음
    
    
    | 순서 | 수단 | 효과 |
    | --- | --- | --- |
    | 1 | 쓰기 경로 최적화 (bulk INSERT, chat_room 갱신 축소) | 피크 QPS -20% |
    | 2 | `chat_message` 날짜 기준 파티셔닝 | 큰 테이블을 구간별로 분할 관리 |
    | 3 | 오래된 데이터 아카이빙(S3 이관) | working set 감소 |
    | 4 | 인스턴스 Scale-Up | 메모리·CPU 확보 |

### 4-1. Single-AZ VS Multi-AZ

|  | Single-AZ | Multi-AZ |
| --- | --- | --- |
| 자동 장애 조치 | 없음 | 있음 |
| RPO(데이터 손실) | **보통 5분** | **0** |
| RTO(복구 시간) | **수 분 ~ 수 시간** | **보통 1~2분** |
| 백업 시 I/O | 짧은 중단 | 대기본에서 떠서 중단 없음 |

정리하면, **Multi-AZ가 사는 것은 "RPO 5분 + RTO 수 시간"을 "RPO 0 + RTO 1~2분"으로 바꾸는 것**이고, 그 값이 60일에 약 $105(16만원) 정도이다.

> ”장애 시 손실?”
> 

```
[설계 전제 기준]  DAU 20만, 피크 345 write QPS
→ 5분 손실 = 약 10만 건의 쓰기 = 심각
```

DAU 20만 기준 목표 구성은 Multi-AZ이며, 그 근거는 RPO 5분이 곧 10만 건의 쓰기 손실

다만 **비용이 가장 큰 제약**이다.

BE DB를 Multi-AZ로 구성하고, Postgres RDS(db.t4g.small) 총 3대를 운영할 경우, 한달 RDS 비용은 대략 35~40만원이 예상되며, 이는 전체 예산의 50%에 달하는 금액이다. ECS 및 추후 쿠버네티스 전환에 따른 비용을 예상해봤을 때, 비용의 제약이 크다.

### 4-2. 유사서비스 분석

**사례 1. 드라마앤컴퍼니(리멤버)**

- 데이터와 워크로드가 빠르게 증가해 MySQL, MariaDB, Aurora를 두고 벤치마크 테스트를 진행한 후 Aurora로 이전을 결정
- RDS for MySQL → Aurora로의 마이그레이션은 중단 없이 5시간 만에 완료
- read/write 기준 MySQL 대비 5배를 상회하는 성능을 보였고 장애 조치는 자동으로 1분 이내에 가능해짐
- **처음에는 Aurora가 아니라 RDS MySQL로 시작** — 데이터와 워크로드가 증가했을 때 벤치마크 테스트 진행 후 Aurora로 이전

https://aws.amazon.com/ko/blogs/korea/dramancompany-customer-case/

**사례 2. 케이타운포유 — 이커머스, 훨씬 큰 규모**

- 200개국 6개 언어로 500만 회원을 대상으로 서비스하며 2021년 매출 2,000억을 돌파한 이커머스 회사
- 이벤트 발생 시 Aurora 오토스케일링으로 읽기 전용 인스턴스를 자동 증설하거나 사전 증설
- **동일하게 트래픽 증가시 Aurora로 이전**
    
    https://aws.amazon.com/ko/blogs/tech/amazon-aurora-auto-scaling-strategy-for-ktown4u-global-spike-traffic-response/
    

|  | 사례 기업들 | LookDDak V2 |
| --- | --- | --- |
| 규모 | 회원 수백만, 매출 수천억 | DAU 20만(설계 전제 |
| 인력 | 전담 DBA 보유 | 클라우드 2명 겸임 |
| DB | Aurora + 리더 오토스케일링 | RDS MySQL |
| 도달 경로 | **RDS MySQL로 시작 → 벤치마크 → Aurora 전환** | 같은 경로의 첫 단계 |

LookDDak과 유사한 형태의 이커머스 기업들의 DB 인프라 확장 방향을 조사한 결과, 처음부터 Aurora/Multi-AZ를 고려하지 않고, RDS MySQL로 시작해서, 지표가 나온 뒤 근거를 갖고 옮기는 형태를 많이 보인다.

### 4-3. 확장단계 및 전환 기준

따라서 V2의 기본 인프라는 Single-AZ RDS(db.t3.medium)을 사용한다.

앞서 언급했던 여러 유사 기업들의 확장 계기를 따져보았을 때, DB 인프라 확장을 고려한 시점은 다음과 같다.

1. 지표가 목표를 벗어났을 때
2. 복구에 걸리는 시간이 허용치를 넘었을 때
3. 대응할 팀의 부재

#### **Single-AZ로 시작 후 전환 기준**

- RDS 자동 백업과 PITR 활성화
- CloudWatch 장애 알람
- 장애 대응 절차 문서화

전환 기준

1. Single-AZ 장애 복구 시 측정한 실제 복구 시간이 팀이 정한 RTO를 초과하면 Multi-AZ로 전환
    
    ```
    장애 감지
    → 백업에서 새 RDS 생성
    → 보안 그룹·파라미터 그룹 적용
    → Secrets Manager 접속 정보 변경
    → ECS 재배포
    → 정상 동작 확인
    ```
    
2. 서비스 SLA/SLO가 확정되면 MySQL 장애로 발생한 **월 누적 중단 시간이 해당 목표의 월간 허용 장애 시간 중 50%를 소진**할 때 Multi-AZ로 전환
    
    
    | 가용성 목표 | 월 허용 장애 시간 | 50% 경고선 |
    | --- | --- | --- |
    | 99.9% | 약 43.2분 | 약 21.6분 |
    | 99.95% | 약 21.6분 | 약 10.8분 |
    | 99.99% | 약 4.3분 | 약 2.2분

</details>

</details>

<details><summary><h2>4. CI/CD </h2></summary>

V2(DAU 20만)에서는 중단 배포시, 서비스 중단 타임에 따른 손실(구매율 저하)가 크므로, 가용성을 보장하고 계획된 다운타임을 제거하고 배포 시간대 제약을 줄이기 위해 무중단 배포를 선택한다.

> ”DAU 20만 명인 현재 서비스에서 Peak Time 기준 초당 이용자 16.2명, 구매율 2%로 가정하면([참고](https://brunch.co.kr/@mobiinside/3526)), 서비스가 1분간 멈출 경우 **약** 20건의 상품 판매 기회가 즉시 손실됩니다.”
> 

- V2 트래픽에서 중단 배포를 선택할 경우, 고가용성이 중요한 LookDDak 서비스 특성 상 최대한 트래픽이 없는 새벽시간대에 진행해야 함
    - 배포 빈도를 떨어트려 장애 수정 속도를 악화시킴
- ECS는 별도 서버를 수동으로 교체하지 않고도 무중단 배포와 자동 롤백 기능을 제공
****

## 1.  배포 방식

### 1-1.  롤링 배포(ECS 기본)

```
Task A, B 실행 중 (desiredCount 2)
→ 새 Task C 시작
→ C가 ALB 헬스체크 통과
→ 기존 A를 ALB에서 제외(draining) → 종료
→ 새 Task D 시작 → 통과 → B 종료
```

새 Task로 순차 교체하는 방식

| 장점 | 한계 |
| --- | --- |
| 이미지·환경변수·실행 오류를 자동 감지 | 비즈니스 로직 오류는 잡지 못할 수 있음 |
| 실패 배포가 Task를 무한히 재생성하는 것을 방지 | 헬스체크가 부실하면 잘못된 버전도 성공 처리 |
| 마지막 정상 배포로 자동 롤백 | 롤백도 다시 Task를 교체하므로 수분 소요 |
| 별도 CodeDeploy 없이 ECS에서 제공 | 이전 정상 배포가 없으면 롤백 불가능 |
| 운영자 부재 시에도 기본 복구 가능 | DB 마이그레이션은 되돌려주지 않음 |

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service-options.html

https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_DeploymentConfiguration.html

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html

*AWS에서 롤링 배포를 비용과 운영 복잡성을 줄이면서 점진적으로 교체하는 기본 전략으로 설명

### 1-2. Blue/green(ECS 네이티브)

```
Blue: 현재 버전이 Production 트래픽 처리
Green: 새 버전 Task 전체 실행
→ Green ALB 헬스체크
→ 선택적으로 Green 전용 테스트 수행
→ 검증 성공 시 Production 트래픽을 Green으로 전환
→ bake time 동안 Blue 유지
→ 이상 발견 시 Blue로 트래픽 복귀
→ 정상일 경우 Blue 종료
```

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/blue-green-deployment-how-it-works.html

*bake time — 트래픽 전환 후에도 Blue Task를 바로 종료하지 않고 일정 시간 유지, bake time 중 문제 발생 시 blue로 전환

| 장점 | 단점 |
| --- | --- |
| **사용자 트래픽 전에 새 버전 검증 가능** | 배포 1회에 걸리는 시간이 길어짐(bake time) |
| 롤백이 트래픽 전환이라 빠름 | 구버전·신버전이 완전히 분리되지만 **DB는 공유** |
| CodeDeploy 불필요 (2025.7~) | 리스너·타깃그룹 2벌 구성 필요 |

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/migrate-codedeploy-to-ecs-bluegreen.html

### 1-3. Canary(선형 배포)

```
Canary: 새 버전에 10% → (관찰) → 100%
```

https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_CanaryConfiguration.html

| 장점 | 단점 |
| --- | --- |
| 새 버전 문제의 영향 범위를 제한 | 배포가 오래 걸림 |
| 실제 트래픽으로 검증 가능 | 오류율·응답시간 모니터링이 정확해야 함 |
| 고위험 변경에 유리 | 여러 버전이 더 오래 공존 |
| 자동 중단과 롤백 가능 | 초기 구축이 롤링보다 복잡 |

## 2. DB 마이그레이션

롤링뿐만 아니라 Blue/Green과 Canary도 구버전과 신버전이 동시에 같은 DB를 사용한다. 따라서 다음과 같은 문제가 발생 가능하다.

```
DB 컬럼 삭제
→ 신버전은 삭제된 컬럼을 사용하지 않음
→ 아직 실행 중인 구버전은 해당 컬럼을 조회
→ 구버전 오류
→ 롤백해도 구버전이 정상 동작하지 않음
```

이를 피하기 위해 무중단 배포에서 마이그레이션은 다음과 같은 순서로 진행 — **`expand-contract`**

```
1차: 새 컬럼 추가
     기존 컬럼은 유지

2차: 신버전이 새 컬럼을 읽고 쓰도록 배포
     필요하면 일정 기간 기존 컬럼에도 함께 기록

3차: 구버전이 완전히 사라지고 롤백 기간이 끝난 뒤
     기존 컬럼 삭제
```

마이그레이션은 애플리케이션 Task가 시작될 때마다 실행하지 않는다. ECS에서는 여러 Task가 동시에 시작될 수 있으므로, 마이그레이션 전용 Task를 한 번만 실행해야 한다.

## 3. LookDDak 배포 방식

| 워크로드 | 배포 방식 | 근거 |
| --- | --- | --- |
| Spring Boot API | 롤링 + 서킷 브레이커 | ALB 기반 서비스이며 현재 운영 인력과 관측 수준에서 가장 단순함 |
| Next.js | 롤링 | 일반 HTTP 서비스로 순차 교체 가능. 구버전 정적 자산 보존 필요 |
| **FastAPI Chat API** | **롤링 + 서킷 브레이커** | 채팅·LLM 요청을 실시간 처리 |
| **FastAPI VTON Worker** | **롤링** | ALB 트래픽 분배 대상이 아니므로 Blue/Green·Canary 이점이 작음 |
| 크롤러 | ECS RunTask | 다음 실행부터 새 이미지 사용 |

롤링 배포를 선택하는 이유는 다음과 같다.

1. `desiredCount=2`, `minimumHealthyPercent=100`으로 기존 처리 용량을 유지하면서 무중단 교체가 가능 — 별도의 리소스 사용X
2. Blue/Green보다 Target Group과 검증 Hook 구성이 단순해 소규모 운영팀에 적합 — 발생 가능한 에러 방지
3. 서킷 브레이커로 이미지·설정·기동·헬스체크 실패를 자동 감지 가능
    - CloudWatch Alarm을 추가하면 정상 기동 후 발생하는 5xx와 응답 지연도 롤백 기준으로 사용할 수 있음
4. FastAPI는 SQS Worker는 ALB 기반 Blue/Green·Canary를 전체 서비스에 일관되게 적용하기 어렵다.

## 4. CI/CD 파이프라인

### 4-1. 전체 흐름

GitHub 저장소를 사용한다는 전제에서는 **GitHub Actions + ECR + ECS** 구성이 가장 단순하다.

```
Pull Request
→ 정적 검사·테스트·Docker 빌드 검증
→ 코드 리뷰 후 main 병합
→ Docker 이미지 한 번 빌드
→ ECR 업로드

→ Staging 배포·검증
→ 운영 배포 승인
→ DB 마이그레이션 전용 Task 실행
→ ECS 롤링 배포
→ Smoke Test·CloudWatch 감시
→ 성공 또는 자동 롤백
```

운영 배포 권한 — GitHub에 장기 AWS Access Key를 저장하지 않고 **OIDC로 임시 권한을 발급 유지** 

### 4-2. CI 단계

Pull Request마다 다음 검증을 통과해야 병합할 수 있게 한다.

| 단계 | 검증 내용 |
| --- | --- |
| 코드 검사 | formatter, lint, type check |
| 단위 테스트 | Spring, Next.js, FastAPI 각각 실행 |
| 통합 테스트 | MySQL·Postgres등 실제 의존성과 API 연동 검증 |
| Docker 검증 | 이미지가 정상적으로 빌드되고 컨테이너가 기동하는지 확인 |
| API 계약 검증 | Spring과 FastAPI, Next.js와 Spring 사이 요청·응답 호환성 확인 |

`main` 브랜치 직접 push를 막고, CI 성공과 최소 1명의 리뷰를 병합 조건으로 둔다.

### 4-3. 이미지 관리

서비스별로 ECR 저장소를 분리한다.

```
lookddak-next
lookddak-spring
lookddak-fastapi-chat
lookddak-vton-worker
lookddak-crawler
```

- 이미지는 `latest` 대신 Git commit SHA로 식별
- ECR 기본 `scan on push`를 사용하고 `CRITICAL` 취약점이 발견되면 배포를 중단

### 4-4. 운영 배포 단계

```
1. Git SHA 이미지 빌드 및 ECR 업로드
2. Staging Task Definition 신규 리비전 등록
3. Staging 롤링 배포
4. Smoke Test 실행
5. 운영 배포 자동 승인
6. DB 변경이 있으면 Migration RunTask 1개 실행
7. Migration exit code 0 확인
8. 운영 Task Definition 신규 리비전 등록
9. ECS Service 업데이트
10. ECS 안정 상태 및 CloudWatch Alarm 확인
11. 배포 결과 알림
```

현재는 관측 체계가 충분하지 않으므로 운영 배포 전에 승인 단계를 두는 편이 안전하다. 배포 성공률과 자동 검증 수준이 높아진 뒤 자동 승인으로 전환한다.

동시에 두 운영 배포가 실행되지 않도록 **배포 동시성은 1개로 제한**한다. 새 commit이 들어와도 진행 중인 운영 배포를 강제로 취소하지 않고 다음 순서로 기다리게 한다.

## 5. 롤링 배포 세부 설정

API 서비스의 시작값은 다음과 같이 잡을 수 있다.

| 항목 | Spring | Next.js | FastAPI Chat |
| --- | --- | --- | --- |
| `desiredCount` | 최소 2 | 최소 2 | 최소 2 |
| `minimumHealthyPercent` | 100% | 100% | 100% |
| `maximumPercent` | 150% | 150% | 150% |
| Circuit Breaker | 활성 | 활성 | 활성 |
| 자동 Rollback | 활성 | 활성 | 활성 |
| Health grace period | 120초 | 30초 | 30초 |
| Deregistration delay | 30초 | 30초 | 120초 이상 검토 |
| `stopTimeout` | 45초 | 45초 | 최대 120초 |

`desiredCount=2`, `maximumPercent=150%`이면 최대 3개가 실행되므로 새 태스크를 한 개씩 교체한다. 

`200%`도 가능하지만 새 태스크 두 개를 동시에 실행하므로 EC2 여유 용량과 DB 커넥션도 두 배 가까이 필요하다. 

---

## 6. 워크로드별 처리

| 워크로드 | 배포 처리 |
| --- | --- |
| Spring Boot | ALB 헬스체크를 사용하는 표준 롤링 배포 |
| Next.js | 롤링 배포 동일 |
| FastAPI Chat API | ALB 기반 롤링, 스트리밍 연결의 graceful shutdown 적용 |
| FastAPI VTON Worker | ECS 롤링 배포, 기존 Worker를 새 Worker로 순차 교체하며, 완료되지 않은 작업은 SQS에서 다시 전달 |
| Crawler | 신규 Task Definition 등록 후 Scheduler 갱신 — 상시 실행 서비스가 아니므로 롤링 배포하지 않으며, 다음 예약 실행부터 새 이미지 사용 |
| DB Migration | 애플리케이션과 분리된 ECS RunTask를 정확히 한 번 실행 — 구체화 필요 |

---

## 7. 보안

- DB 비밀번호와 API Key는 GitHub Actions나 Task Definition 평문에 넣지 않고 Parameter Store 활용
- CI용 IAM Role과 운영 배포용 IAM Role을 분리
- 모든 로그에 `git_sha`, `service`, `task_definition_revision`, `request_id`를 남김
- ECS 배포 성공·실패 이벤트를 EventBridge로 받아 discord에 알린다. [ECS 배포 이벤트](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html)
- Secret이 변경되어도 실행 중인 Task에는 자동 반영되지 않으므로 Secret 교체 후 새 배포를 실행한다.

**최종적으로는** `PR 검증 → 이미지 1회 빌드 → Staging 검증 → 운영 승인 → 마이그레이션 1회 → ECS 롤링 → Smoke Test·Alarm 감시 → 자동 롤백` 구조가 적합합니다.

</details>

