
<html><head></head><body><h1>LookDDak V1 인프라 설계 문서</h1>

<details><summary><h1>1. 서비스 규모 정의 </h1></summary>

우리 서비스의 대상 : 직장인 2030 남성, 2030 직장인 남성이 자주 이용하는 커뮤니티는 **Blind**

직장인 커뮤니티 **Blind** 기준 1 Click 당 100원, CVR(고객 전환률) 8.7%

<table>
  <thead>
    <tr>
      <th colspan="3">홍보비용 100만원 투자 시 고객 예상 수치</th>
    </tr>
    <tr>
      <th>항목</th>
      <th>기준</th>
      <th>예상 수치</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>클릭당 비용 (CPC)</strong></td>
      <td>100원</td>
      <td>100원</td>
    </tr>
    <tr>
      <td><strong>예상 클릭 수</strong></td>
      <td>1,000,000원 ÷ 100원</td>
      <td>10,000명</td>
    </tr>
    <tr>
      <td><strong>고객 전환율 (CVR)</strong></td>
      <td>8.7%</td>
      <td>8.7%</td>
    </tr>
    <tr>
      <td><strong>예상 전환 고객 수</strong></td>
      <td>10,000명 × 8.7%</td>
      <td>870명</td>
    </tr>
    <tr>
      <td><strong>고객 1명 확보 비용 (CAC)</strong></td>
      <td>1,000,000원 ÷ 870명</td>
      <td>약 1,149원</td>
    </tr>
  </tbody>
</table>

블라인드 일일 활성 사용자 수(DAU): 약 7만 2천 명, 100만원으로는 하루만에 고객 870명이 서비스를 이용할 것으로 예상됨. 따라서 100만원 홍보비용을 지불했을 때 **우리 서비스의 DAU : 870명**

<details>
<summary><h3>1-1.</h3> <h3> User story mapping </h3></summary><br>

### 1. 여름이 되면서 출근시 입을 기본적인 얇은 와이셔츠를 하나 구매하려고 하는 상황 → 짧은 시간에 그냥 괜찮은 느낌의 와이셔츠를 구매하고 싶음

1. 계절의 변화로 인해 패션에 관심없는 김민우도 옷을 사야할 필요가 생김 → 서비스 접근이 계절의 변화에 따라 spike 형태로 생길 가능성 존재
2. 앱에 회원가입 후 전신 사진을 찍어올림(살짝 귀찮음)
3. 에이전트와 대화 → "10만원대 이하의 출근할 때 입을 여름용 와이셔츠 추천해줘"
4. 조건 필터링 → 몇 가지 조건을 LLM이 요청
5. 검색
6. 추천 상품 3개를 확인 → 구매 링크 이동, 상품 이유 설명 확인을 통해 어떤 것을 고를지 결정함
7. 마음에 드는 상품을 찜함
8. VTON 가상 피팅은 굳이 하지않음 *패션에 관심없고 빨리 옷을 사고싶은 김민우와 같은 페르소나라면, 굳이 이동하지 않을 듯함

   → 어떤 상품 카테고리 일 때 VTON을 할 것인가
   - 핏 민감도 높은 의류 → 정장·아우터·니트류 — VTON 이동률 높음(반품 리스크가 높은 상품)
   - 기본 일상용 캐주얼 → 셔츠·티셔츠 — 이동률 낮음
9. 찜하기 해놓고 바로 구매로 이어질 확률도 꽤 높을 듯 → 남성의 경우 목적성이 강해 바로 행동을 마무리지으려는 경향이 셈

### 2. 김민우는 동기 결혼식에 참석하려고 하는데 마땅한 양복이 없는 상황 → 빠르게 몸에 맞는 양복 하나를 구매하려고 함

1. 경조사에 따라 옷을 사야할 필요가 생김 ⇒ 경조사는 주기성을 띄는 구매행동은 아닌데, 이건 그럼 의미없는건가?

   → baseline 트래픽 *주기별(계절형) 트리거는 spike 배수를 만들 거라고 예상
2. 에이전트와 대화 → "20만원 대의 결혼식에 입고갈 깔끔한 양복 추천해줘. 몸에 잘 맞았으면 좋겠어"
3. 조건 필터링
4. 검색
5. 추천 상품 확인해 찜하기
6. VTON 가상 피팅을 시행해 몸에 맞는지 확인 → 양복과 같은 핏이 중요한 옷에 대해 VTON 수행할 듯
7. 바로 구매로 이어질 확률 높음(명확한 행사 일정이 잡혀 있고, 이는 옷을 구매해야 하는 더 명확한 목적을 줌)

</details>

<details>
<summary><h3>1-2.</h3> <h3> User 서비스 사용 흐름 </h3></summary><br>

1. 서비스 접속
2. 회원 가입
   - AI 가상 피팅을 위한 사용자 프로필 사진 입력 → 이 부분에서 사용자가 AI로 측정하는것에 대해서 새롭고 신기한 느낌을 줘야 벗어나지 않음
3. AI 패션 쇼핑 에이전트를 통한 대화 시작
   - 첫 질문은 우리 서비스에서 정의한 추천 문구를 통해 검색해볼 확률이 높음
   - 따라서 캐싱된 LLM 답변 또는 추천을 하도록 한다.
4. 답변이 이렇게 나오는구나 라고 유저가 인식
5. 본격적인 패션 쇼핑은 지금부터 시작
   - 질의를 하며 답변을 받고 링크에 접속해서 상품을 살펴보는 과정 → 3번으로 가정
   - 쇼핑을 하는 와중에 회원 가입에서 등록한 프로필 사진을 이용하여 AI 가상 피팅을 생성해보는 사람의 비율 : 50%로 가정

</details>

<details>
<summary><h3>1-3.</h3> <h3> RPS 계산 </h3></summary><br>

- 사용자의 평균적인 API 요청 횟수 : 20초에 1회
- 한 사람당 3번의 추천을 받는 대화를 주고 받는 세션의 길이 : 15분
  - 한 사람당 API 요청 횟수 : `600초/20=` **45회**
- 그 중 AI 가상 피팅을 생성한 사람의 비율 : 50%
- AI 가상 피팅 생성 기능을 이용하는 세션의 길이 : 7분 30초
  - 한 사람당 API 요청 횟수 : 세션길이/평균 요청 횟수/가상피팅 생성 비율 = `450초/20/2=` **11.25회**
- 하루 전체 API 요청 수
  - `870명×56.25회=` **48,937회**
- 평균 RPS
  - `48937 / 86400초` = **0.56 RPS**
- Peak Time RPS
  - 피크 시간대 트래픽을 평균의 5배로 가정
    - _우리 서비스의 페르소나는 직장인인데, 직장인은 서비스를 사용하는 시간이 정해져 있다. 점심시간이나 퇴근시간에 앱을 주로 이용할텐데 평소 RPS보다 훨씬 높은 빈도로 우리 서비스를 사용할 것이다. 따라서 5배로 피크 트래픽 배수를 정했다._
  - `0.56 * 5` = **2.8 RPS**

</details>

<details>
<summary><h3>1-4.</h3> <h3> QPS 계산 </h3></summary><br>

- 요청에서는 대화가 `45 / 56.25` = **80%** 의 비율을 가진다.
- 대화는 지속적으로 DB에 저장되므로 사용자가 새로운 메시지를 전송하면
  - 기존 대화 내역 조회(이전 대화 맥락 AI에게 전달하기 위함) → Read 1회
    - DB Read 횟수 : `48,937×80%=` **39,149회**
  - 사용자 메시지 저장 → Write 1회
    - **39,149회**
  - AI 응답 저장 → Write 1회
    - DB Write 횟수 : `39,149×2=` **78,298회**
- 총 QPS ⇒ `39,149 + 78,298 =` **117,447회**
- 평균 QPS ⇒ `78300 / 86400=` **1.36 QPS**
- Peak Time QPS ⇒ 5배로 가정 → **6.79 QPS**

</details>

<details>
<summary><h3>1-5.</h3> <h3> 계절형 spike 반영 </h3></summary><br>

**가을 시즌 전환기(9월→10월) 의복 온라인쇼핑 거래액 전월대비 증감률, 3개년 연속:**

| 시점 | 전월대비 증감률 | 출처 |
| --- | --- | --- |
| 2023년 10월 | +41.3% | 2023년 10월 온라인쇼핑 거래액은 전월대비 의복 41.3%, 통신기기 145.2% 등에서 증가했다 |
| 2024년 10월 | +43.2% | 2024년 10월 온라인쇼핑 상품군별 거래액은 전월대비 의복이 43.2% 증가했다 |
| 2025년 10월 | +32.1% | 2025년 10월 온라인쇼핑 상품군별 거래액은 전월대비 의복이 32.1% 증가했다 |

3개년 평균 = (41.3+43.2+32.1)/3 ≈ **+38.9% → 약 1.39배**

- '거래액' 지표 → 방향성 지표로 사용

- https://mods.go.kr/board.es?act=view&bid=241&list_no=428315&mainXml=Y&mid=a10301010000
- https://kostat.go.kr/board.es?act=view&bid=241&list_no=433999&mid=a10301120300
- https://www.kostat.go.kr/board.es?mid=a10301010000&bid=241&act=view&list_no=439502

</details>

<details>
<summary><h3>1-6.</h3> <h3> 기획 변동에 따른 RPS/QPS 재계산 </h3></summary><br>

<ol>
<li>
<p>페르소나가 패션에 관심이 조금 더 있는데, <strong>시간 쓰기 싫어하는 사람으로 변경</strong></p>
<p>→ 찜 목록에 기반한 추천 기능 추가</p>
<p>→ 기능 자체가 패션에 아예 관심이 없는 타깃층보다는 패션에 어느정도 관심이 있는 유저에 더 적합한 방향으로 바뀌었다고 판단</p>
</li>
<li>
<p>앱에 머무르는 시간 조금 더 늘어날거라고 예상 → 필터링 UI도 없어지고 오직 채팅 기반으로만 이루어지므로 채팅 횟수도 늘어남 → <strong>세션 유지 시간 증가</strong></p>
<ul>
<li>조건을 정해두고 부족한 조건을 필터링해서 물어보는게 아닌, 상황만 입력되어도 바로 검색 가능하게 하는 식</li>
</ul>
</li>
<li>
<p>찜 목록 기반 추천 기능이 추가 → 다만 찜 목록이 어느정도 쌓여야(10개) 유의미하게 사용자의 앱 체류 시간이나 요청 횟수가 늘어날 것 같음</p>
</li>
<li>
<p>피팅 전환율 미미하게 증가 — 기존 패션에 거의 관심이 없는 페르소나에서, 어느 정도 관심은 있지만, 시간을 쓰기 싫어하는 페르소나로 변경</p>
</li>
</ol>
<p>위 사항을 기반으로 RPS 계산 재시행. 바뀐 변수는 다음과 같음.</p>
<ul>
<li>사용자의 세션 길이 1.5배 증가</li>
<li>가상 피팅을 사용하는 시간 1.5배 증가</li>
</ul>
<p><strong>결과</strong></p>
<ul>
<li>기존 peak 시 RPS 2.66 → 3.92</li>
<li>기존 peak 시 QPS 6.37 → 9.55</li>
</ul>
<p>큰 변화는 없다고 판단. 기존 아키텍처 설계 방향 유지.</p>
<hr>

## 결론

```
서비스 DAU = 870 명
스파이크 QPS ≈ 6.79 × 1.4 = 약 9.5 QPS
스파이크 RPS ≈ 2.8 × 1.4 = 약 3.92 RPS
```
</details>

</details>

<details><summary><h1>2. 아키텍처 설계</h1></summary>

<img width="647" height="579" alt="Image" src="https://github.com/user-attachments/assets/908db132-4d14-4745-8dfc-6211b9b2df21" />


<details>
<summary><h3>2-1.</h3> <h3> On-premise VS CSP </h3></summary><br>

### 1. 온프레미스

- 온프레미스는 데이터와 시스템을 완전 통제하며, 맞춤형 보안 설계 가능
- but, 초기 구축 비용이 높음 → 초기 스타트업에게 금전적인 여유X, 서버 하드웨어를 살 초기 자본X
- 확장성 고려 했을 때도 불리 → 트래픽을 대비한 여유 용량 필요

  → 빠르게 성장하는 속도에 따라 트래픽을 유동적으로 처리하기 위해 클라우드 필요

### 2. 클라우드

- 서버나 저장공간 마련하지 않아도 됨 → 확장성 및 유연성
- 자동 서버 확장

⇒ 이제 막 시작하려는 우리 서비스 입장에서 초기 인프라 구축 비용을 아낄 수 있음
⇒ 사용한 만큼 요금 지불

그외에도,

- 팀 자체가 전문 프로 개발자X → 인프라 운영 인력, 경험, 자본이 존재하지 않는 상황
- 서버실 관리할 인력과 자원 X

  → 클라우드의 관리형 보안 기능이 더 적합

- https://velog.io/@dochis/%EC%B4%88%EA%B8%B0-%EC%8A%A4%ED%83%80%ED%8A%B8%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%84%9C%EB%B2%84%EC%84%A0%ED%83%9D-%EA%B0%80%EC%9D%B4%EB%93%9C
- https://seokjun.kim/stop-using-aws-gcp-azure/
- https://commandlinux.com/statistics/aws-vs-azure-vs-gcp-market-share/

</details>

<details>
<summary><h3>2-2.</h3> <h3> CSP 비교분석 </h3></summary><br>

후보 — GCP, Azure, AWS

| 플랫폼 | 특징 |
| --- | --- |
| AWS | 가장 먼저 등장한 클라우드 플랫폼 |
| Azure | Microsoft 생태계 중심 |
| GCP | 데이터·AI 강점 |



→ GCP는 $300/90일 free credit을 제공하며, AWS와 Azure은 각각 6개월/12개월 $200 free credit을 제공한다. 초기 스타트업 서비스 상황에서 비용적인 부분을 제일 우선적으로 고려했을 때 GCP가 제공하는 free credit이 300달러로 제일 높지만, 90일 내에 300달러를 다 사용할 정도의 트래픽을 받지 못해 현재 팀 상황에 제일 적합하지 않은 비용 구조라고 판단했다.

**AWS VS Azure**

- Azure는 마이크로소프트 제품과의 통합에서 강점을 가지고 있음 → 성능과 비용 구조가 비슷한 상황에서, 특정 회사와의 통합이 강점을 드러내는 AZURE보다는,
  - 여러 SaaS 및 파트너 기업 생태계를 가지고 있는 AWS를 도입하기로 결정
  - 명확하게 AWS가 낫다 보다는, 굳이 Azure를 도입할 이유가 없다고 판단

- https://blog.bsgglobal.com/aws-vs-azure-vs-gcp-왜-대부분-기업은-aws를-선택할까
- https://azure.microsoft.com/ko-kr/pricing/azure-vs-aws
- https://docs.cloud.google.com/free/docs/free-cloud-features?hl=ko

</details>

<details>
<summary><h3>2-3.</h3> <h3> 컨테이너 도입 </h3></summary><br>

- 개발 환경과 운영 환경에서 발생하는 환경 차이를 차단한다.
- 컨테이너 기술을 사용하면 하나의 Host에서 여러개의 어플리케이션을 구동할 때 완전히 격리되어 동작한다.
  - 예를들어 Nginx 만 띄울 경우에는 굳이 사용할 필요가 없지만 Nginx + Spring 등 여러 애플리케이션을 구동할 경우 필요성이 제기된다.
- 여러대의 EC2를 사용하여 격리하면 되지 않나? → 비용이 증가한다.

</details>

<details>
<summary><h3>2-4.</h3> <h3> VPC 내부 인스턴스 배치 </h3></summary><br>

Public Subnet과 Private Subnet의 차이

- Subnet의 라우팅 테이블에 인터넷 게이트웨이로 향하는 경로가 존재 하는가

1. Frontend
   - S3, CloudFront 사용하지 않는 경우에
   - Public Subnet에 있어야 한다. 외부에서 접속하기 위해서는 Public Subnet에 있어야 하기 때문이다.
   - 외부에서 접속할 수 있는 할당된 IP 주소가 필요하다.
2. Backend
   1. Public Subnet에 위치
      - Public Subnet에 있으면 Hacker들의 IP Scanning 대상이 된다.
        - 스캐닝 패킷이나 유해 트래픽은 AWS의 네트워크 인터페이스 및 보안 그룹 검사 단계까지 도달한다. DDos같은 공격이 온다면 네트워크 성능 저하가 발생할 수 있다.
      - 고정 IP 할당 비용이 발생한다.
   2. IP가 없는 Public Subnet에 위치
      - 백엔드 서버는 이미지 다운로드, 외부 API 요청, 패키지 다운로드 등 아웃바운드가 필요하다. 따라서 NAT Gateway가 필요하다.
   3. Private Subnet에 위치
      - NAT Gateway가 필요하다. (비용)
      - 추가로 접속할 수 있는 관리 포인트가 필요하다. Bastion, SSM, VPN
   - **위 세 가지를 비교해보았을 때, IP가 없는 Public Subnet이나 Private Subnet에 위치시키면, NAT Gateway 비용이 필수적으로 발생한다. 현재 룩딱은 스타트업 기업으로써 저비용으로 서비스를 운영하는 것이 최선의 선택이다. 비용을 절감시키기 위해 Public Subnet에 Public IP를 할당하여 백엔드를 배치한다.**
   - 유의해야 할 점
     - _퍼블릭 서브넷에 퍼블릭 IP를 할당하여 인스턴스를 위치시키기 때문에 포트가 열려있다면 누구나 해당 포트를 통해 공격할 수 있다. 따라서 접속을 위한 포트, 요청 처리를 위한 포트에 대한 관리를 보안그룹을 통해 철저하게 해야 한다._

</details>

<details>
<summary><h3>2-5.</h3> <h3> FE 배포 </h3></summary><br>


### 1-1. FE
 
- github pages 후보 제외
- **SSR 필요X → CSR 정적 배포(정적 서빙)**
- react + Node.js 사용
#### 1. Vercel
 
**장점**
 
- 설정 용이, 속도 빠름 → React, Vue, Next.js 등과 같은 대표적인 FE 프레임워크와 호환됨. github push시 자동 배포
- 하이브리드 & SSR 방식 둘 다 지원
**단점**
 
- 별도 청구, 트래픽 증가 시 과금 구조 예측이 어려운 구조
*Vercel의 과금 구조
 
1. hobby plan(무료 플랜) → 개인, 비상업적 용도
2. Pro($20/월) → 1TB 데이터 전송 + Edge 요청 1,000만 건, 크레딧과 별도로 무료
   - V1(peak 시 RPS 4 정도) → v1에서는 초과 요금 거의 발생하지 않을 듯
   - 금액 임계값 설정 가능 → 알림 오게 설정 가능
3. Enterprise($100/월) — 대규모 기업용
   https://vercel.com/docs/plans
   https://www.fencode.dev/en/blog/vercel-free-vs-pro-2026-official-limits-pricing
- 다만, vercel의 장점(설정 용이 및 SSR 지원)이 지금 우리 서비스에 크게 필요하지는 않고, 이러한 장점보다 단점이 더 드러날 것이라고 판단
- 비용 구조상 최소 월 20달러 지출은 고정인데, CDN+S3(사실상 0원)에 비해 20달러의 금액을 지불할 정도로 장점이 더 크지 않다고 생각함
#### 2. Nginx 서빙
 
**장점**
 
- 배포 파이프라인 통일 → Docker compose로 하나의 EC2에 배포하기 편함
- CORS 설정 신경쓸 필요 X → FE/BE 다른 출처가 아니므로 CORS 설정 필요X — 설정 자체가 그렇게 큰 문제는 아님. 어려운 이유는 아닐듯
- 관리 포인트 줄어듬
**단점**
 
- EC2 1대 가정 → BE/AI 컨테이너화는 확정인데, 금액을 아끼기 위해서 굳이 FE 서빙을 위한 메모리까지 고려할 필요 있을 지
- 확장 구조를 고려했을 때도(지금 고려하는게 맞을지..), Nginx가 EC2 안에서 서빙된다면, 추후 부하가 커지는 상황에서 FE/BE 분리가 확장성에도 좋음
#### 3. CDN + S3
 
**장점**
 
- CDN+S3를 쓰면 EC2는 순수하게 BE/AI 처리량만 고려해서 스펙을 더 작게, 더 싸게 잡을 여지가 생김 → 원본 서버 부하 감소
- 앞서 언급한 확장성 — FE/BE 분리
- 보안 강화 → WAF와 같은 AWS 보안 서비스와 연동 및 HTTPS 지원
- 비용 효율성
  - S3 스탠다드 스토리지(서울 리전) 요금은 **GB당 월 $0.025 수준**
    https://aws.amazon.com/ko/s3/pricing/
    | 이미지 수 | 평균 1MB 가정 시 용량 | 월 저장 비용 |
    | --- | --- | --- |
    | 1,000장 | 1GB | 약 $0.023 (약 32원) |
    | 10,000장 | 10GB | 약 $0.23 (약 320원) |
    | 100,000장 | 100GB | 약 $2.3 (약 3,200원) |
  - CDN 요금 → 2026 하반기에 정액 요금제 추가(On-demand/정액제 방식)
    - 데이터 전송 비용 → 서울 리전 기준 약 $0.12/GB
    - CDN으로 들어오는 요청 → 서울 리전 기준 100만건당 $0.9
    ⇒ v1 기준 트래픽에서 영향X
    https://aws.amazon.com/ko/cloudfront/pricing/
    https://brunch.co.kr/@mentorsapiens/131
  - S3 → CDN 무료
**단점**
 
- 초과 과금 위험 → 트래픽 폭증 시(DDoS 공격 등) 으로 급격히 늘어날 수 있음
- 최신화 지연 — 원본 서버(Origin Server)의 데이터가 수정되었음에도 CDN 엣지 서버(Edge Server)에 기존 캐시가 남아 있어 사용자가 오래된(Stale) 콘텐츠를 보게 될 수 있음
https://blog.blazingcdn.com/en-us/what-is-the-price-per-tb-of-aws-cloudfront-cdn
 
**현재 우리 서비스에서 고려하고 있는 것은**
 
- 빠른 배포를 통한 유저 모으기 → 유저 데이터 수집
- 초기 스타트업으로 인한 금액 절약
두 가지 조건에 제일 부합하는건 CDN+S3라고 생각.
 
1. 금액적인 부분에서 정액제가 아닌 On-demand 형식의 요금제를 선택한다면 v1 수준에서의 트래픽에서 크게 과금될 가능성 없어보임
2. EC2 한 대로 배포한다고 가정했을 때, 배포 통일성을 따진다면 FE도 한 EC2에 있는게 더 배포상 편리할 수 있지만, EC2 금액을 아끼려고 한다면 FE는 분리시켜 EC2 스펙을 더 작게 잡도록 한다.

</details>

<details>
<summary><h3>2-6.</h3> <h3> BE/AI EC2 </h3></summary><br>
 
- public subnet 위치
- EC2 1대 — FinOps 우선 고려, 현재 트래픽(피크 RPS 3.92, QPS 9.5) 감당하기에도 1대로 충분할 것으로 판단
  - AI 처리(LLM 호출, VTON 요청)를 비동기(async)로 구현이 맞는지? — CPU 부하 분산
- EC2 노출 port는 BE 컨테이너로 제한 → AI쪽이 외부에 열려있을 이유 X
  - 모든 인바운드 트래픽은 BE 서버를 거친다.
#### Nginx 여부
 
지금 상황에 필요 없을거라는 판단
 
- 경로 라우팅을 한다고 해도(BE/AI) CDN이 가능
- TLS 처리 → CDN에서 가능 — CDN ↔ EC2는? HTTPS로 처리해도 괜찮을지
- 로드밸런싱도 지금 필요X
- 느린 연결 버퍼링 처리 → v1에서 가정한 트래픽은 병목이 될 가능성 X → 충분히 Spring Boot로 처리 가능
→ 다만 보안 및 연결 관리 디테일을 Spring Boot(BE)/FastAPI(AI) 쪽에서 직접 신경 써야 하긴 함
 
#### Docker 도입의 근거
 
- 도커와 견줄만한 다른 후보군은 좀 애매 → podman
- docker-compose 사용을 통한 빠른 배포를 위해 관리지점 통일
- AWS 생태계와 밀접하게 연관 → 문서들도 다 도커기준으로 적혀있음
#### EC2 spec — t3.medium
 
- 현재 초기 스타트업에서 유저 데이터를 많이 빠르게 모으려는 상황 → 금액을 아끼는 것도 중요하지만, 안정적인 서빙으로 꾸준히 배포되어야 함
  | 항목 | 예상 메모리 |
  | --- | --- |
  | OS(Amazon Linux) + Docker 데몬 | ~300~400MB |
  | Spring Boot(JVM) — 힙+메타스페이스+스레드스택+코드캐시 | ~700MB~1.2GB |
  | FastAPI(Python/uvicorn) | ~300~500MB |
  | **합계(휴지 상태 기준)** | **약 1.3~2.1GB** |
  - Spring Boot의 JVM이 어느정도 일지 정확히 모르는상황 → t3.small은 계산시 메모리가 조금 타이트하다는 상황
  - t3.small을 통해 비용을 아끼는걸 위해 EC2 장애 확률을 조금이라도 가지고 있는건 리스키하다고 생각
  → 이부분은 안정적인 서빙을 위해 t3.medium 유지

</details>

<details>
<summary><h3>2-7.</h3> <h3> 이미지 서빙 </h3></summary><br>
 
*우리 서비스는 이미지가 많이 저장되는 구조
 
1. 이미지를 인스턴스 안에 넣으면, 현재 비용을 절약하려는 상황에서 disk(EBS) 용량 비용 문제 가능성
   |  | 요금(월, GB당) |
   | --- | --- |
   | EBS gp3 | 약 $0.08 |
   | S3 스탠다드 | 약 $0.023~0.025 |
   https://aws.amazon.com/ko/ebs/pricing/
   https://aws.amazon.com/ko/s3/pricing/
   → 3배 이상 비쌈
2. 무중단 배포 시행 → 인스턴스 교체 과정에서 blue-green을 가정한다면 컨테이너 단위 교체 과정에서 도커 컨테이너 안의 데이터 유실될 가능성?
   → 이건 도커 볼륨으로 해결 가능한 논리라고 생각
   → 기각
3. 저장 용량 관리
   - EBS는 크기를 미리 정하고 필요 시 늘리는 구조 → 지금의 트래픽에서 어느정도의 이미지가 필요할 지 모르는 상황에서 제약이 있음

</details>

<details>
<summary><h3>2-8.</h3> <h3> DB 분리 </h3></summary><br>
 
- 전신사진 등 민감정보 보호(법적 근거, 이미 확인함)
- DB는 데이터가 날아가면 안됨 → 우리 서비스는 개인정보가 중요하고, 빠른 배포를 통해 애자일하게 유저 데이터를 수집해야 하는 상황에서 데이터 손실은 현재 상황에서 너무 리스크가 큼
#### 1. DB용 별도 EC2(private)
 
- NAT가 다시 필요해짐 → docker 이미지를 받아오기 위한 아웃바운드 필요
- ECR 쓰면 되는거 아닌가? → NAT 없이 쓰려면 VPC 엔드포인트 필요
```
  private DB EC2
    -> com.amazonaws.ap-northeast-2.ecr.api   # ECR API/Auth
    -> com.amazonaws.ap-northeast-2.ecr.dkr   # Docker Registry API
    -> com.amazonaws.ap-northeast-2.s3        # 이미지 layer 다운로드
```
 
```
  NAT Gateway 1개:
  0.059 * 730h = 약 $43.07 / month
 
  ECR용 Interface Endpoint 2개:
  0.013 * 2 * 730h = 약 $18.98 / month
  + S3 Gateway Endpoint = $0
```
 
  - VPC 엔드포인트를 사용한다고 해도 월 약 $19 비용이 예상됨
  - 여기에 SSM이나 Secrets Manager가 추가된다면 추가 비용 더 발생할 것으로 예상
  - NAT Instance → 비용은 $5/월 정도지만, 추가 관리포인트 및 관리포인트 추가
  https://brunch.co.kr/@mentorsapiens/105
 
  https://aws.amazon.com/ko/vpc/pricing/
 
#### 2. DB용 별도 EC2(public)
 
**장점**
 
- 네트워크 추가비용 없음
- BE/AI와 분리에 따라 별도 관리 및 리사이징 가능
**단점**
 
- 외부에서 DB 접근의 여지를 주게 됨 → DDoS 공격 표적
- 보안 그룹 최소화 및 비표준 포트 사용, DB 비밀번호 설정 강화 등의 별도 보안조치 필요
- 개인정보보호법 관련 검토 필요(출시 가정시)
- 퍼블릭 IP 사용 시 월 약 $3.65 추가 과금 발생
- 패치·백업·모니터링·장애복구를 전부 직접 구현해야 함
- 월 $15달러 정도 별도 EC2 관리 비용 예상 + 퍼블릭 IP + EBS 요금 → RDS가 더 저렴할 수도 있음
#### 3. RDS
 
**장점**
 
- Private Subnet에 둬도 네트워크 추가비용 0원 (컨테이너가 아니라 Docker 이미지를 pull할 필요가 없음)
  → 다만 별도로 접속해 migration 실행해줘야함 — v1은 초기 배포라 애자일 스럽게 운영 예정, 스키마 변경이 자주 일어날 수 있음
```
  GitHub Actions
    -> 백엔드 EC2 또는 배포 서버에 접속
    -> migration 실행
    -> 애플리케이션 재시작
```
 
- 구조적으로 인터넷 라우팅 차단 → 보안은 가장 강력
- 백업, 패치, 모니터링 관리 위임 
- Multi-AZ, 리드 레플리카, 스토리지 자동 확장 등 확장 경로가 마련되어 있음 → 확장성에 유리
**단점**
 
- 순수 비용이 비쌈 → 월 $15 ~ $20 예상
  - '이 비용을 다 지불하고도 얻는 이익이 더 클것인가'
https://aws.amazon.com/ko/rds/pricing/
 
#### 4. BE와 같은 EC2 컨테이너로 배치
 
**장점**
 
- 추가 비용X
- 구현이 빠르고 간단
**단점**
 
- DB 메모리 사용이 많은데, BE+AI와 같이 인스턴스를 나눠 써야함
- 보안적인 격리가 다른 옵션들에 비해 얕음
- 백업/복구 직접해야 함
#### RDS가 낫지 않을까 — RDS db.t3.micro
 
1. 같은 EC2 배치는 우리 서비스는 전신 사진과 같은 개인정보 보호가 다소 중요하다고 판단 → 보안적인 격리 및 배포 상황에서 별도로 분리하는 것이 좋다고 판단
   - Spring(JVM) 쪽이 얼마나 메모리를 차지할지 정확히 모르는상황 → 앱/DB 분리를 통해 각자의 메모리를 보장해 주는게 최소한 안정적인 서빙을 하는데 중요할것이라고 판단
2. 비용 자체가 오히려 EC2 운영하는 것보다 적을 수 있음 → 월 $15달러 정도 별도 EC2 관리 비용 예상 + 퍼블릭 IP + EBS 요금(Seoul 기준 월 $18~19 - t3.small 수준으로 추정, 여기에 퍼블릭 IP 월 $3.65, EBS 스토리지 몇 GB)
3. 우리 서비스는 v1에서 애자일하게 유저를 최대한 빨리 받아보면서 그에 기반한 데이터로 빠르게 수정할 거라고 가정 → 계속된 배포 상황에서 EC2 관리 + 보안 관리가 어려울 수 있음 — 관리 포인트 줄이기
4. 모니터링 제공 → CPU, 연결 수, 스토리지 등
5. 전신 사진을 필수로 받는 부분에서, 가상 피팅 이미지 및 개인의 얼굴이 드러난 전신사진은 꽤 민감도가 높은 데이터라고 판단
- v1 단계 → `db.t3.micro`는 RDS에서 MySQL/PostgreSQL 모두 공식 지원 및 `2 vCPU`, `1 GiB RAM` 구성. 현재 트래픽에 충분할 것으로 판단(Single-AZ)
  - 월 비용 $20 추정
  - https://aws.amazon.com/ko/rds/pricing/

</details>

<details>
<summary><h3>2-9.</h3> <h3> Route53 도입 </h3></summary><br>
 
- Cloudflare → Route53 + CloudFront + AWS WAF + AWS Shield의 조합
  - CDN 포함
  - TLS/SSL 제공
다만, 굳이 CDN+Route53을 사용한다고 했을 때, shield나 proxy 기능 사용 가능한데, 추가로 CDN+S3(FE 배포 및 이미지저장)을 포기하면서까지 Cloudflare 도입의 이유는 없다고 보임 → 두개 다 쓰면 이중 프록시
 
**HTTPS 처리**
 
1. 클라이언트 ↔ CDN
   - ACM 인증서 발급 및 자동 갱신으로 TLS 처리 가능
   - CDN으로 인해 클라이언트와 물리적으로 가까운 거리에서 TLS handshake 처리
2. CDN ↔ EC2
   - HTTP Only — EC2가 public에 위치하므로, 민감정보가 그대로 이동하는 보안상 약점이 될 수 있음
   - HTTPS Only — EC2에 인증서 필요 → Nginx를 사용하지 않는다면, BE/AI가 각각 TLS 인증서 설정이 필요

</details>

<details>
<summary><h3>2-10.</h3> <h3> 보안 그룹 </h3></summary><br>
 
#### app-sg (EC2 — BE+AI, Public Subnet)
 
**인바운드**
 
| 프로토콜 | 포트 | Source | 설명 |
| --- | --- | --- | --- |
| TCP | 80 | CloudFront  | |
 
- 22번 포트 규칙 자체를 만들지 않음 — SSM 사용
- Docker compose 설정으로 BE 컨테이너 포트만 열기 — `ports:` 로 호스트의 80번 포트에 매핑
**아웃바운드**
 
| 프로토콜 | 포트 | Destination | 설명 |
| --- | --- | --- | --- |
| TCP | 443 | 0.0.0.0/0 | ECR pull, SSM 통신, LLM API, PixelAPI 호출 |
| TCP | 3306 | db-sg (RDS 보안그룹) | RDS 접근 |
 
#### db-sg (RDS — Private Subnet)
 
**인바운드**
 
| 프로토콜 | 포트 | Source | 설명 |
| --- | --- | --- | --- |
| TCP | 3306 | app-sg (EC2 보안그룹) | EC2에서만 접근 허용, IP가 아니라 SG 자체를 참조 |
 
- 아웃바운드 트래픽 X
#### 배포 방식
 
- 초기 스타트업 많은 유저를 모으려는 애자일한 상황에서 무중단 배포가 좋을 것 같다는 판단
- 다만 Nginx 및 ALB를 다 쓰지않기로 결정 → 짧은 다운타임을 감수
  - v1 기준 트래픽이 많지 않으므로
  - **트래픽이 적은 시간대에 배포하는 전략**

</details>

</details>

<details><summary><h1> 3. Docker compose 운영 전략 및 컨테이너 구성 명세</h1></summary>

<p><strong>Docker volume - 미사용</strong></p>
<ul>
<li>전신사진·상품이미지·VTON 결과 → <strong>S3</strong></li>
<li>DB 데이터 → <strong>RDS</strong></li>
<li>세션/인증 상태 → REST API + RDS 기반이면 컨테이너 로컬에 저장할 이유가 없음</li>
<li>설정/시크릿 → 다음 섹션(3-3)에서 다룰 문제고, 이것도 실행 시점에 주입되는 값이라 "영속적으로 남아야 하는 상태"는 아님</li>
</ul>
<p><strong>restart 정책 — always</strong></p>
<ol>
<li>on-failure — 애자일 한 상황에서 실패시 복구만 되는것이 아닌, 항상 돌아가야 하는 게 맞다고 판단</li>
<li>unless-stopped — 일부러 멈춘 컨테이너에 대해서는 재부팅 후에도 키지 않음</li>
<li>always — 굳이 unless-stopped로 두고 컨테이너를 멈춘 상황을 가정할 이유가 없다고 생각했음. v1에서. 최대한 항상 띄워놓고 유저 초기 수집이 중요한 상황</li>
</ol>
<ul>
<li>로그 관리</li>
</ul>
<p><strong>도커 네트워크 — 커스텀 브리지 명시</strong>(BE 컨테이너와 AI 컨테이너를 같은 내부 Docker로 묶음)</p>
<ul>
<li>
<p>컨테이너 끼리 서비스 이름으로 통신</p>
</li>
<li>
<p>기본 네트워크로 두지만, 컴포즈 파일에 의도가 명시적으로 드러내기 위함</p>
</li>
<li>
<p>internal: true — 네트워크를 인터넷과 차단하는 옵션(제외)</p>
</li>
<li>
<p>host network — EC2 호스트 네트워크 사용 → AI 직접 노출 차단</p>
</li>
</ul>
<p><strong>로그 관리</strong></p>
<ol>
<li>
<p>Docker 기본</p>
<ul>
<li>비용은 0원이지만</li>
<li>로그가 계속 disk에 쌓이는 구조 — EC2 스펙을 아껴야 하는 상황</li>
</ul>
</li>
<li>
<p>CloudWatch</p>
<ul>
<li>비용은 있음 → <code>10GB</code>까지 늘어나도 위 계산처럼 대략 <strong>월 $4 내외</strong></li>
<li>EC2와 분리해 로그 수집 → EC2 디스크 용량 줄이기</li>
<li>로그접근성 용이하게 함</li>
</ul>
<p>https://aws.amazon.com/ko/cloudwatch/pricing/</p>
</li>
</ol>

</details>

<details><summary><h1>4. 이미지 빌드 및 저장 전략</h1></summary>

<details>
<summary><h3>4-1.</h3> <h3> Registry </h3></summary><br>

<h4>1. Docker hub</h4>
<ul>
<li>장점 — 설정 난이도 X, 통용되서 사용되는 Registry</li>
<li>단점 — 무료 티어 pull 제한이 강화됨(작년) → 인증 안 한 사용자 IP당 시간당 10회, 무료 인증 계정도 시간당 40회
<ul>
<li>애자일하게 자주 배포한다는 가정상 조금 불리할 수도 있을듯</li>
<li>IAM과 연동도 힘들 것으로 예상</li>
</ul>
</li>
</ul>
<h4>2. ECR</h4>
<p><strong>장점</strong></p>
<ul>
<li>
<p>IAM role로 인증 — EC2에 IAM Role 붙이면 별도의 token 필요X</p>
</li>
<li>
<p>같은 AWS 내 서비스 → pull 용이(속도)</p>
</li>
<li>
<p>같은 리전 내 EC2로의 데이터 전송은 무료 → EC2 퍼블릭 배치이므로 별도의 요금X</p>
</li>
<li>
<p>프라이빗 저장소 GB당 월 $0.10, 신규 계정 500MB/12개월 무료</p>
<p>→ 지금의 구조에서 크게 별도 비용 발생 안될듯</p>
</li>
</ul>
<p><strong>단점</strong></p>
<ul>
<li>초기 인증 설정 필요</li>
</ul>
<p>→ 제일 잘맞는것 같음</p>
<h4>3. GHCR</h4>
<p>→ github 제공 레지스트리, github actions와 밀착 통합</p>
<p><strong>장점</strong></p>
<ul>
<li>github actions로 CI/CD 진행 시 build→push가 <code>GITHUB_TOKEN</code>만으로 워크플로우 안에서 자연스럽게 됨</li>
<li>비용 0</li>
</ul>
<pre><code>백/AI EC2가 public subnet에 있음
  -&gt; GHCR pull 가능
  -&gt; NAT 불필요
  -&gt; GHCR 비용 현재 $0

DB를 RDS로 씀
  -&gt; Docker image pull 없음
  -&gt; GHCR/ECR 비용 고려 불필요
</code></pre>
<p>https://docs.github.com/en/billing/concepts/product-billing/github-packages#how-use-of-github-packages-is-measured</p>
<p><strong>단점</strong></p>
<ul>
<li>EC2에서 pull 하려면 GitHub PAT(Personal Access Token)가 필요</li>
</ul>
<p>전반적으로 괜찮지만, 굳이 ECR보다 나은 점은 없어보임</p>
<h4>4. Private Registry</h4>
<ul>
<li>장점 — 외부 의존성/속도 제한 없음, 통제권을 가짐</li>
<li>단점 — 관리 포인트 추가(초기 스타트업 가정 시 굳이 늘릴 필요X)</li>
</ul>

</details>

<details>
<summary><h3>4-2.</h3> <h3> 이미지 빌드 전략 </h3></summary><br>
<ul>
<li>
<p>tag — latest 배제, Git SHA로 관리(애자일한 배포시 이미지 저장이 많아질 가능성 대비해 롤백 용이성을 위함)</p>
<ul>
<li>7자리 짧은 SHA tag 사용</li>
<li>배포된 SHA tag 기록 — 현재 어떤 이미지가 올라가 있는지 확인</li>
</ul>
</li>
<li>
<p>rollback 정책</p>
<ul>
<li>
<p>ECR 저장 비용 GB당 월 $0.10 → 이미지 하나 300~500MB 잡았을 때</p>
</li>
<li>
<p>BE/AI 각각 35개까지 저장</p>
<ul>
<li>이미지 하나 용량 250~400MB 정도라고 가정하면 (35+35)×300MB ≈ 21GB, GB당 $0.10이니 <strong>월 약 $2.1(다소 과대 추정의 경향)</strong></li>
<li>베이스 이미지에서 파생된 레이어는 공유 및 중복 제거해 실제로 커밋마다 쌓이는 레이어 용량은 조금 더 적을것으로 추정</li>
</ul>
<p>→ 정확한 건 배포 후 재측정 필요</p>
</li>
<li>
<p>rollback 실행은 수동 명령보다는 CI/CD workflow에 수동 트리거하는 방식 고려</p>
</li>
</ul>
</li>
</ul>

</details>

<details>
<summary><h3>4-3.</h3> <h3> Secret 관리 및 환경변수 관리 </h3></summary><br>
<p>시크릿 값 ex.</p>
<ul>
<li>RDS 접속 정보(호스트, 포트, 사용자, 비밀번호, DB명)</li>
<li>LLM API 키</li>
<li>PixelAPI API 키</li>
</ul>
<p><strong>Secret Manager</strong></p>
<ul>
<li>
<p>단점 — $0.40 + API 호출 비용</p>
</li>
<li>
<p>장점 — 자동 rotation 및 RDS 네이티브 통합</p>
<p>→ 지금 굳이 로테이션 기능(유출됐을 때 대비)이 필요없을 것이라고 판단. 그정도의 시크릿 값 없음</p>
<p>→ 큰 조직도 아니고, env가 여려곳으로 흩어질 상황이 아니므로, 한곳에서 관리하면서 유출될 경우에 들어가서 바꾸면 된다고 판단함</p>
</li>
</ul>
<p><strong>Vault</strong></p>
<ul>
<li>별도의 서버 운용 — 별도의 관리 포인트</li>
<li>별도의 비용 발생</li>
</ul>
<p><strong>SSM Parameter store 사용</strong></p>
<ol>
<li>
<p>EC2 자체를 이미 SSM 접속용으로 IAM Role 가짐 → <code>ssm:GetParameter</code> 권한만 스코프를 좁혀서 추가 *새로운 인증방식 별도로 필요X</p>
</li>
<li>
<p>비용 0원 — Standard 티어는 파라미터 10,000개까지, 값 4KB까지 무료</p>
<p>https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html</p>
</li>
</ol>
</details>
</details>

<details><summary><h1>5. 현재 구조의 장점과 한계</h1></summary>

HTML 태그(`<h3>`, `<ol>`, `<ul>` 등)를 순수 마크다운(Markdown) 문법으로 깔끔하게 정돈한 내용입니다.

---

### 장점

1. **개인 정보 보호 여러 층에서 구조화**
* RDS private subnet으로 EC2(BE Container)만 접근 가능하게 배치


2. **팀의 상황(운영 인력 많지 않음)을 고려한 관리 지점 최소화**
* RDS, ECR, CloudWatch와 같은 관리형 서비스 배치


3. **v1 이후 확장 설계 고려**
* FE, BE/AI 분리, DB 분리 및 SHA tagging으로 배포 잦아질 상황 대비


4. **서비스 구체적 특징을 기반으로 설계**
* 전신사진이라는 민감정보 데이터 → 데이터 손실이 사업 리스크



### 한계

1. **완전한 무중단 배포 불가**
* 기존 컨테이너를 종료하고 다시 띄우는 상황에서, 포트가 공백 상황 발생


2. **컨테이너별 리소스 상한 설계**
* 실측 이후 정할 예정


3. **모니터링 수준이 약함**
* 로그만 확보하는 정도

</details>
<details><summary><h1>6. Docker-compose.yml (미완)</h1></summary>

None

</details>


<details><summary><h1>7. CI(지속적 통합) 파이프라인 설계</h1></summary>

<details><summary><h3> 7-0. CI/CD의 필요성</h3></summary>

룩딱은 스타트업 기업으로써 코드의 변경사항이 많다. 따라서 코드 통합 과정이 타 기업보다 더 많이 이루어진다. 따라서 CI/CD 환경을 구축하여 지속적으로 코드를 통합하고 품질을 개선하며 빠르게 배포하고자 한다.

</details>

<details><summary><h3>7-1. Self Hosted Runner vs Hosted Runner</h3></summary>

룩딱은 이제 막 출시를 한 스타트업 기업이므로, 현재 상황에서는 비용을 최소화하는 것이 우선적인 과제이다.

Self Hosted Runner

- CI 환경이 항상 같은 서버에서 실행되기 때문에, 캐싱 등을 활용할 수 있어 빌드 시간이 단축된다.
- Polling 방식을 이용해서 Github Code를 가져오면, Hosted Runner와 달리 외부에서 접근할 접근 포인트를 만들지 않아도 된다.
- EC2 내에 별도로 CI/CD 도구를 설치 해야 하므로 EC2의 리소스를 사용해야 한다.
- 유지보수를 직접 수행해야 한다.

Hosted Runner

- Github, GitLab 등에서 제공하는 CI/CD 러너이다.
- 별도의 서버 구축이나 유지보수를 할 필요가 없다.
- 항상 다른 독립적인 환경에서 진행되므로 배포 시 EC2 접속 등이 필요하다.
- 항상 다른 독립적인 환경이기 때문에 이전 작업에 영향을 받지 않는다.

위 사항을 고려하여 CI/CD 도구를 선택하도록 한다.

</details>

<details><summary><h3> 7-1. CI 도구</h3></summary>

- 코드저장소 — github
- 팀: 6명, 클라우드 담당 2명이 인프라+CI/CD 겸임
- 배포 대상: EC2 1대, Docker Compose, ECR
- 최종 산출물: Docker 이미지 (BE/AI 각각) → ECR push

1. **Github actions**
    
    `비용` — ‘실행 시간’에 따라 과금
    
    - private repo Free 플랜 월 2,000분, artifact storage 500MB, cache storage repo당 10GB
    - public repo는 무제한, 초과 시 분당 $0.006
    
    https://docs.github.com/en/billing/concepts/product-billing/github-actions
    
    https://docs.github.com/en/billing/reference/actions-runner-pricing
    
    → public repo 사용 예정. 별도의 요금 X
    
    `장점`
    
    - github와 일체 — git push, pr 날리기와 같은 행동과 연동되어 runner가 동작 → 별도 서버 필요X
    - public repo 사용시 무료
    - private이라고 해도, v1의 트래픽 수준에서는 요금 부과 안 될 정도
    
    `단점`
    
    - github 생태계에 제한되어 있음
    
2. **Gitlab CI/CD**
    
    저장소, 이슈 관리, 컨테이너 레지스트리, 파이프라인까지 관리해주는 종합 플랫폼
    
    `장점`
    
    - 컨테이너 레지스트리가 기본 내장돼 있어, GitLab만 쓴다면 ECR 없이도 이미지 저장 가능 — 이미 ECR 사용 예정. 의미X
    
    `단점`
    
    - github repo 쓰려면 저장소 이전 필요 — 관리지점 하나 추가
    - 무료 한도 월 400분 — github actions보다 비용 발생 확률 높음
        
        https://about.gitlab.com/pricing/
        

3. **Jenkins**
    
    장점
    
    - 어떤 SCM·클라우드·빌드 환경과도 연동 가능 (플러그인 생태계가 압도적)
    - 파이프라인 설계 자유도가 높음
    
    단점
    
    - 별도의 관리포인트 — 서버를 띄워놔야 함(추가 EC2 필요)
    - 서버 보안, 패치, 업데이트 등 관리 포인트 추가

4. **CircleCI**
    - SaaS 서비스
    - 고성능 도커 캐시 레이어를 사용한다.
    - Github에 내장되지 않은 서드파티 CI이기 때문에 별도로 웹훅을 별도로 설정하여야 한다.
    - 비용
        - 월 6000분 무료
        - 5명 사용자 제한 (웹 훅 메세지에 있는 개발자 계정 정보를 확인하고 5명까지만 제한하도록 함)
    
    → 우리팀은 6명의 개발자가 있기 때문에 적합하지 않음
    
5. **DroneCI**
    - Self-hosted 서비스
    - 파이프라인의 매 단계(빌드, 테스트, 배포)가 각각 독립된 Docker 컨테이너에서 동작
    
    → On-promise 유지보수 및 리소스 비용이 든다.

</details>

<details><summary><h3>7-4. 브랜치 구조</h3></summary>

- 브랜치 구조
    - FE
        - main : 배포 브랜치
        - develop : 배포 이전 개발된 코드를 병합하고 CI를 진행하는 브랜치
        - feature : 기능을 개발하는 브랜치
        - hotfix : 급하게 수정해야하는 버그를 고치는 브랜치
        
        - develop 브랜치에 PR, hotfix 브랜치에 PR이 발생하면 CI가 수행되도록 한다.
        - 기능이 합쳐지는 단위인 develop 브랜치에 PR이 발생하면 CI가 실행되도록 한다.
        - CI가 매 작업마다 실행될 필요는 없으며 배포 이전 단계인 develop PR시 트리거 되는것이 적당하다.
        → 룩딱은 QA를 진행할 인력이 없고 규모도 안되기 때문에, 따로 release 브랜치를 두지 않는다. 기능 개발 → develop → main 개발된 기능이 즉시 배포되도록 한다.
        
    - BE
        - main : EC2 내의 BE Docker Container에 배포하는 브랜치
        - 이하는 위와 동일
        
        →
        
    - AI
        - main : EC2 내의 AI BE Docker Container에 배포하는 브랜치
        - 이하는 위와 동일

</details>

<details><summary><h3>7-5. CI Trigger </h3></summary>

<details><summary><h3>

<details><summary><h3>7-5. CI 워크플로우</h3></summary>
#### 1. FE

- 브랜치
    - dev를 둔다 — dev를 안둬서 main에 자주 합쳐지는 상황을 가정했을 때, 통합 검증이 안된 상태로 CDN에 배포된다면 리소스 낭비가 많아짐
        
        → dev를 두고 통합 검증을 하고 배포되는 식이 자원 낭비를 줄이는 구조
        
- workflows

```bash
name: Lookddack Frontend CI

on:
  pull_request:
    branches: [ "develop", "hotfix" ]

jobs:
  test-and-build:
    name: Frontend CI Pipeline
    runs-on: ubuntu-24.04
    # 프론트엔드 Dockerfile의 Base 이미지와 동일한 환경으로 설정

    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 1
        # 최신 커밋 1개만 받아와 다운로드 속도와 디스크 공간을 최적화

      - name: Install pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9
        # 프로젝트에서 사용하는 pnpm 버전 지정

      - name: Set up Node.js 24
        uses: actions/setup-node@v4
        with:
          node-version: '24'
          cache: 'pnpm'  
        # pnpm 의존성을 GitHub 원격 스토리지에 자동 캐싱

      - name: Install dependencies
        run: pnpm install --frozen-lockfile
        # 의존성 설치 (캐시 활용)
        
      - name: Type check
        run: pnpm exec tsc --noEmit
	      # TypeScript 타입 검사

      - name: Run Lint
        run: pnpm lint
        # ESLint / Code Style 검사 (package.json에 lint 스크립트가 정의되어 있어야 함)

      - name: Run Build
        run: pnpm build
        # Vite 빌드
```

- 왜 pnpm 사용했는지
- cache 사용의 이유
- run: pnpm install --frozen-lockfile 사용 근거
- 타입 체크 & lint 검증 분리 이유

#### 1. BE

- JDK :
    - 백엔드에서 아직 정해지지 않았으므로 JDK17로 가정

```yaml
name: Lookddack BE CI

on:
  pull_request:
    branches: [ "develop", "hotfix" ]

jobs:
  test-and-build:
    name: CI workflows
    runs-on: ubuntu-24.04
    # 백엔드 Dockerfile의 Base 이미지와 동일한 환경으로 설정

    steps:
      - name: Checkout code
        uses: actions/checkout@9c091bb21b7c1c1d1991bb908d89e4e9dddfe3e0
        with:
          fetch-depth: 1
        # 최신 커밋 1개만 받아와 다운로드 속도와 디스크 공간을 최적화합니다.

      - name: Set up JDK
        uses: actions/setup-java@0f481fcb613427c0f801b606911222b5b6f3083a
        with:
          java-version: '17.0.19'
          distribution: 'liberica'
        # 추후 JDK 버전이 확정되면 변경

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@3f131e8634966bd73d06cc69884922b02e6faf92
        # Gradle을 따로 세팅하는 이유 : 원격 스토리지의 캐시 기능을 활용하여 build cache를 사용하기 위해서

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Run Test
        env:
          SPRING_PROFILES_ACTIVE: test
        run: ./gradlew test --build-cache

      - name: Run Build
        run: ./gradlew build --build-cache -x test
        
    

```
</details>

</details>