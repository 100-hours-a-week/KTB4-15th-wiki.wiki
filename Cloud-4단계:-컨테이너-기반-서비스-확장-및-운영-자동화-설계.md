# 컨테이너 기반 서비스 확장 및 운영 자동화 설계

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

### **2.1. 기존 DB 최대 한계**

#### 1. 사양

1. 2vCPU
2. RAM 1GB


#### **2. 가용성 측정**


<details><summary>산출 방법</summary>

<h4><strong>1. CPU 처리량</strong></h4>
<ul>
<li>
<p>1 QPS를 처리할 때마다 CPU 연산이 필수로 발생</p>
<p>5000건의 데이터가 있고 SQL 쿼리 실행 속도가 vCPU 자원을 1건당 1ms 사용한다고 가정했을 때, 현재 인프라에서 (2vCPU) 버티는 QPS는</p>
<p>CPU 사용률 100% → (2000ms / 1ms ) = 2000 QPS<br>
CPU 사용률 10.4% → (2000ms / 1ms ) * 0.14(10.4%) = 280 QPS</p>
<ul>
<li>10.4%가 나온 이유 : t.X 인스턴스의 Baseline CPU Performance</li>
</ul>
<p><strong>결론: 1vCPU로는 최소 280QPS 처리량을 가진다.</strong></p>
</li>
</ul>
<h4>2. RAM 처리량</h4>
<p><strong>DB 세션 메모리 계산 (Peak 타임 기준)</strong></p>
<p>MySQL 기본 설정 적용 시, 서비스에서 복잡한 쿼리가 실행될 때 커넥션 1개가 점유하는 최대 세션 메모리</p>

구분 | 파라미터명 | 기본 설정값 (Byte / KB) | 메모리 점유량 (MB)
-- | -- | -- | --
기본 스택 메모리 | thread_stack | 1,024 KB | 1.000 MB
네트워크 버퍼 | net_buffer_length | 16 KB | 0.016 MB
순차 읽기 버퍼 | read_buffer_size | 131,072 Byte | 0.125 MB
랜덤 읽기 버퍼 | read_rnd_buffer_size | 262,144 Byte | 0.250 MB
정렬 버퍼 | sort_buffer_size | 262,144 Byte | 0.250 MB
조인 버퍼 | join_buffer_size | 262,144 Byte * 2 | 0.500 MB
임시 테이블 상한 | tmp_table_size | 16,777,216 Byte | 16.000 MB
최대 메모리 합계 | Peak Session Memory | - | 약 18.391 MB


<p><strong>결론</strong> : 기존 DB로는 200 QPS 이상의 쿼리가 발생하면 사용성이 매우 떨어져 이탈률이 증가한다.</p>
<!-- notionvc: 91255622-1a60-4dde-a5b1-2583995a12a1 -->

</details>


평가 항목 | 한계 수치 | 근거
-- | -- | --
CPU QPS 최소치 | 280 QPS | 쿼리 실행 속도 1ms, Baseline CPU Performance : 10.4%
RAM QPS 최소치 | 200 QPS | 현재 RAM 용량으로는 최악의 상황으로 계산 결과 최소 커넥션 풀 13개, 200 QPS 초과 시 대기 지연 폭증으로 사용자 이탈률 증가
주요 병목 원인 | 메모리 (1GB) | 세션 가용 메모리(250MB) 제약으로 최대 커넥션이 13개로 제한됨

<h3>2.2 BE, AI BE가 있는 기존 EC2 한계</h3>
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

<details><summary><h2>3. Scale-Up / Scale-Out 비교 및 선택 근거</h2></summary>

<details><summary><h3>3.1. 확장 설계 CSP</h3></summary>

> ”확장 설계 시, 현재의 CSP(AWS)에서 진행해도 괜찮은가?”
> 
1. 전환 비용이 큼 — IAM/OIDC, ECR, RDS, S3+CloudFront, SSM, ACM, Route53(v1 기준)으로 구축된 전체 스택을 다시 만들어야 함 → 마이그레이션 비용이 큼
2. 현재 AWS를 사용하는 상황에서 v2에서 별도로 다른 CSP(GCP, Azure 등)로 전환해야할 ‘근거’가 없음 — 전환비용 아끼기
</details>

<details><summary><h3>3.2. ScaleOut</h4></summary>

### 현재 서비스에서 중시해야할 점

**1. 고가용성**

DAU 20만 명인 현재 서비스에서 Peak Time 기준 초당 이용자 16.2명, 구매율 2%로 가정하면([참고](https://brunch.co.kr/@mobiinside/3526)), 서비스가 1분간 멈출 경우 **약** 20건의 상품 판매 기회가 즉시 손실됩니다.

16.2명×0.02×60s ≈ 19.4→약 20건/분 

즉, 장애 1분 = 매출 20건 손실이라는 직접적 비용이 발생하므로, 서비스의 고가용성이 핵심 요구사항이 됩니다.

**2. 확장성**

서비스가 성장하면서 DAU가 늘어날수록 평상시 RPS와 Peak RPS의 격차가 점점 커지고 있습니다. 고정된 자원의 인스턴스로 이 격차에 대응하려면 Peak RPS를 기준으로 설계해야 하는데, 이 경우 평상시에는 대부분의 자원이 유휴 상태로 남아 불필요한 비용 낭비로 이어집니다.

**3. 지속적 증설 필요성**

v1 기준 실측/추정치 : 2vCPU·4GB RAM 인스턴스의 처리 한계는 24 RPS입니다. 이를 vCPU 1개당 처리량(12 RPS)으로 환산해, 현재 AWS EC2에서 제공하는 최고 사양의 C계열 인스턴스(384vCPU, 768GB RAM)에 그대로 적용하면, Scale-Up만으로 도달 가능한 이론상 최대 한계는 다음과 같습니다.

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

</details>

</details>

<details><summary><h2>4. BE EC2 인스턴스 변경</h2></summary>

패밀리 | 접두사 | vCPU : RAM 비율 | 주요 특징
-- | -- | -- | --
버스터블 | T | 1 : 2~ 4 | 기본 CPU 성능을 제공하며, 필요 시 크레딧을 소모하여 CPU 성능을 버스팅함
범용 | M | 1 : 4 | CPU, 메모리, 네트워크가 1:4 비율로 가장 균형 잡힌 고정 성능 제공
컴퓨팅 최적화 | C | 1 : 2 | vCPU 성능 및 클럭 속도가 높음. 단위 vCPU당 비용 대비 컴퓨팅 성능 우수
메모리 최적화 | R, X | 1 : 8 이상 | vCPU 대비 대용량 RAM 제공
스토리지 최적화 | I, D | 높은 NVMe/HDD | 초저지연, 높은 IOPS의 로컬 NVMe SSD 또는 대용량 HDD 제공
가속 컴퓨팅 | G, P, Inf | GPU / NPU | NVIDIA GPU나 AWS 전용 AI 칩셋(Trainium/Inferentia) 탑재

<h4><strong>인스턴스 채택</strong></h4>
<ul>
<li>서비스의 한계 지점을 분석해 보았을 때, CPU 대비 메모리 한계 비는 <strong>24 RPS : 2390 RPS = 약 1 : 100</strong> 비율이다.(이미지 관련 처리 요청의 비율 : 10%)</li>
<li>이미지 관련 트래픽이 2배로 증가한다고 하더라도 (1:50) RAM 보다는 CPU가 병목이 일어난다.</li>
<li>따라서 C 계열 인스턴스를 사용하고자 한다.</li>
<li>C 계열 인스턴스를 사용하면 기존 t계열 인스턴스와 달리 CPU Baseline(기준 성능)이나 크레딧 등이 사라진다. 따라서 제 성능을 발휘할 수 있다. → 기존 20%로 계산한 RPS를 100%로 변경하여야한다.</li>
<li>따라서 같은 리소스더라도, 인스턴스 타입만 교체했을 경우에도 성능이 크게 향상된다.
<ul>
<li><strong>기존 24RPS</strong> (20% Base line T 계열 인스턴스) → <strong>120RPS</strong> (100% 고정 성능 보장)</li>
</ul>
</li>
</ul>
<h4>아키텍처 채택</h4>
<h4>ARM</h4>
<ul>
<li>동일 스펙의 Intel/AMD 계열보다 가격이 저렴하고 성능이 동일하거나 더 우위에 있다.
<ul>
<li><a href="https://tech-insider.org/aws-graviton-vs-intel-amd-2026/"><a href="https://tech-insider.org/aws-graviton-vs-intel-amd-2026">https://tech-insider.org/aws-graviton-vs-intel-amd-2026</a></a></li>
</ul>
</li>
<li>기존 x86 바이너리/라이브러리와의 호환성을 고려하여야 한다.</li>
</ul>
<h4>X86(AMD)</h4>
<ul>
<li>레거시 라이브러리나 코드에서 호환성이 문제되지 않는다.</li>
</ul>
<p>→ 현재 룩딱에서 사용하는 라이브러리를 살펴보았을 때, ARM에서 호환성이 문제되는 경우는 없다. 비용과 성능 면에서 X86 아키텍처보다 우수하다. 또한 ARM 아키텍처를 사용할 때 제한되는 n(네트워크), flex(가성비), d(SSD) 등은 현재 서비스의 특성에서 필요 없다. 따라서 <strong>ARM(g)프로세서를 사용</strong>한다.</p>
<p>현재 상황에서 1vCPU 당 수용할 수 있는 RPS는 C계열 인스턴스 기준 <strong>120RPS</strong> 이다.</p>
<p>V2에서 서비스가 성장하여 <strong>평균 RPS : 96, Peak RPS : 672</strong> 를 계산했을 때 트래픽을 견딜 수 있는 vCPU의 개수는 7.3이다.</p>

인스턴스 이름 | vCPU | RAM | Network 성능 | 스토리지 | 시간당 비용($)
-- | -- | -- | -- | -- | --
c8g.medium | 1 | 4 GiB | Up to 12.5 Gigabit | EBS only | 0.04488
c8g.large | 2 | 4 GiB | Up to 12.5 Gigabit | EBS only | 0.08976
c8g.xlarge | 4 | 8 GiB | Up to 12.5 Gigabit | EBS only | 0.17952
c8g.2xlarge | 8 | 16 GiB | Up to 15 Gigabit | EBS only | 0.35904
c8g.4xlarge | 16 | 32 GiB | Up to 15 Gigabit | EBS only | 0.71808

</details>


<details><summary><h2>5. DB 인스턴스 채택</h2></summary>

<h3>5.1. DB 병목 지점 해결 방안</h3>
<p>현재 v1 기준 RDS db.t3.micro를 사용중이며, 이 스펙에서의 한계지점 분석은 다음과 같다.</p>
<p><code>사양</code></p>
<ol>
<li>2vCPU</li>
<li>RAM 1GB</li>
</ol>
<p><code>가용성 측정</code></p>
<ul>
<li>
<p>산출 방법</p>
<h4><strong>1. CPU 처리량</strong></h4>
<ul>
<li>
<p>1 QPS를 처리할 때마다 CPU 연산이 필수로 발생</p>
<p>5000건의 데이터가 있고 SQL 쿼리 실행 속도가 vCPU 자원을 1건당 1ms 사용한다고 가정했을 때, 현재 인프라에서 (2vCPU) 버티는 QPS는</p>
<p>CPU 사용률 100% → (2000ms / 1ms ) = 2000 QPS<br>
CPU 사용률 10.4% → (2000ms / 1ms ) * 0.14(10.4%) = 280 QPS</p>
<ul>
<li>10.4%가 나온 이유 : t.X 인스턴스의 Baseline CPU Performance</li>
</ul>
<p><strong>결론: 1vCPU로는 최소 280QPS 처리량을 가진다.</strong></p>
</li>
</ul>
<h4>2. RAM 처리량</h4>
<p><strong>DB 세션 메모리 계산 (Peak 타임 기준)</strong></p>
<p>MySQL 기본 설정 적용 시, 서비스에서 복잡한 쿼리가 실행될 때 커넥션 1개가 점유하는 최대 세션 메모리</p>

구분 | 파라미터명 | 기본 설정값 (Byte / KB) | 메모리 점유량 (MB)
-- | -- | -- | --
기본 스택 메모리 | thread_stack | 1,024 KB | 1.000 MB
네트워크 버퍼 | net_buffer_length | 16 KB | 0.016 MB
순차 읽기 버퍼 | read_buffer_size | 131,072 Byte | 0.125 MB
랜덤 읽기 버퍼 | read_rnd_buffer_size | 262,144 Byte | 0.250 MB
정렬 버퍼 | sort_buffer_size | 262,144 Byte | 0.250 MB
조인 버퍼 | join_buffer_size | 262,144 Byte * 2 | 0.500 MB
임시 테이블 상한 | tmp_table_size | 16,777,216 Byte | 16.000 MB
최대 메모리 합계 | Peak Session Memory | - | 약 18.391 MB


<p>따라서 트래픽이 늘어나 DB가 먼저 다운되는 이유는 ‘세션 메모리 제약’일 가능성이 크다.</p>
<ul>
<li>계산했던 v2 예상 QPS 1634에 비해 약 12% 정도</li>
</ul>
<h4>2. DB spec 변경 및 확장 고려</h4>
<ul>
<li>
<p>현재 세션 가용 메모리가 부족한 것이 가장 큰 문제 → InnoDB 버퍼풀을 일정 크기로 제한 시킬 수 있음 → 나머지 메모리를 세션 가용 메모리로 사용</p>
</li>
<li>
<p>다만 버퍼풀은 <strong>테이블 데이터와 인덱스를 RAM에 캐싱하는 공간 → 줄이면, 평균 쿼리 시간이 증가 할 수 있음</strong></p>
<p>⇒ 세션 가용 메모리를 확보하는 것이 무의미해진다.</p>
</li>
<li>
<p>‘확장성’을 고려해야 함</p>
</li>
<li>
<p><strong>connection 1개 = 약 18.391 MB는</strong> <code>tmp_table_size</code> 이 대부분을 차지 → 메모리 내부 임시 테이블은 <code>GROUP BY</code>, <code>ORDER BY</code>, <code>DISTINCT</code>, 복잡한 조인/집계처럼 내부 임시 테이블이 필요한 경우에 의미가 커짐</p>
<p>*현재 서비스 기준 문제가 될만한 무거운 쿼리 → <strong>찜 랭킹</strong>(전체 유저 집계)과 <strong>채팅 검색</strong>(정렬 필요한 검색)</p>
</li>
</ul>
<ol>
<li>
<p><strong>찜 랭킹 Redis 도입</strong></p>
<pre><code class="language-sql">SELECT product_id, COUNT(*)
FROM likes
GROUP BY product_id
ORDER BY COUNT(*) DESC
LIMIT 10;
</code></pre>
<p>위와 같은 쿼리를 매번 돌리면 트래픽이 늘어날 수록 DB 부담 세짐</p>
<p>집계와 정렬을 포함하므로, MySQL 내부 임시 테이블이나 정렬 버퍼를 사용할 가능성 존재</p>
<ul>
<li>‘초’ 단위의 정확성이 필요한 기능은 아님 — 사용자 입장에서, 랭킹이 1초마다 빠르게 바뀌는지보다는, 빠르게 조회되는 게 중요</li>
</ul>
<p>따라서 다음과 같은 방식 고려</p>
<pre><code class="language-sql">기존:
유저 요청마다 likes 테이블 GROUP BY / COUNT / ORDER BY 실행

개선:
5~15분마다 배치가 랭킹 계산
→ 결과를 Redis 또는 ranking_summary 테이블에 저장
→ 유저 요청은 저장된 TOP N만 조회
</code></pre>
<p>찜 랭킹을 매 요청마다 계산하지 않고, 백그라운드 배치에서 주기적으로 계산한 뒤 Redis에 저장하는 방식</p>
</li>
<li>
<p><strong>Read Replica 도입 — 채팅 검색</strong></p>
<ul>
<li>
<p>복잡한 읽기 트래픽(채팅 검색)을 replica로 보내는 방향</p>
</li>
<li>
<p>검색어가 매번 다르므로 미리 다 캐싱하기 어려운 구조 → replica로 분리</p>
</li>
<li>
<p>db를 t3.medium으로 올린다고 가정하면,</p>
<pre><code>4,096MB − 250MB(고정오버헤드) − 2,048MB(버퍼풀 50%, 공식 권장 하한) − 200MB(기타 글로벌 메모리 안전여유)
= 1,598MB
1,598 ÷ 1.39 ≈ 1,149개 안전 커넥션
</code></pre>
</li>
<li>
<p>다만 쓰기 부하는 줄이지 못하고, replica 에 최신 데이터가 늦게 보내질 수 있음</p>
</li>
</ul>
</li>
<li>
<p>DB 인스턴스 스펙</p>
<pre><code>1. 찜 랭킹은 Redis 캐싱으로 실시간 집계 제거
2. 채팅 검색은 Read Replica로 분리
3. Primary DB에는 경량 CRUD 중심 쿼리만 남음
4. 주요 쿼리는 인덱스를 타서 tmp_table_size를 거의 사용하지 않음
5. V2 목표 DB QPS는 1,634 QPS
6. 평균 쿼리 처리 시간은 50ms
</code></pre>
<pre><code>1초 / 50ms = 20 QPS

1,634 QPS / 20 QPS
= 약 81.7개
</code></pre>
<p>대략 82개정도의 커넥션 수가 필요</p>
<p>db t3.medium의 경우, 다음과 같이 메모리를 분배한다고 가정</p>
<pre><code>전체 메모리: 4,096MB
고정 오버헤드: 250MB
버퍼 풀: 2,048MB
기타 글로벌 메모리 및 안전 여유: 200MB

4,096 - 250 - 2,048 - 200
= 1,598MB
</code></pre>
<p><a href="https://dev.mysql.com/doc/refman/8.4/en/innodb-dedicated-server.html">https://dev.mysql.com/doc/refman/8.4/en/innodb-dedicated-server.html</a></p>
<p>1~4GiB RAM 공식 권장 버퍼풀 50%.</p>
<p>무거운 쿼리를 Redis, replica로 분리 시 Primary DB에는 대부분 단순 CRUD 쿼리만 남게됨</p>
<pre><code>thread_stack: 1.000MB
net_buffer_length: 0.016MB
read_buffer_size: 0.125MB
read_rnd_buffer_size: 0.250MB

합계 ≈ 1.39MB
</code></pre>
<pre><code>1,598MB / 1.39MB
≈ 1,149개
</code></pre>
<p>따라서 수치적으로 여유를 가짐.</p>
<p>⇒ t3.medium</p>
</li>
</ol>
<ul>
<li>메인 채팅 대화 기능쪽 DB 쿼리 개선 고려해보기</li>
</ul>
<!-- notionvc: 5f0fb544-8dbb-4898-91e3-98e5bb439129 -->

</details>