# 1. CI(지속적 통합) 파이프라인 설계

<details><summary><h3> CI/CD의 필요성</h3></summary>

룩딱은 스타트업 기업으로써 코드의 변경사항이 많다. 따라서 코드 통합 과정이 타 기업보다 더 많이 이루어진다. 따라서 CI/CD 환경을 구축하여 지속적으로 코드를 통합하고 품질을 개선하며 빠르게 배포하고자 한다.

</details>

<details><summary><h3> Self Hosted Runner vs Hosted Runner</h3></summary>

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

<details><summary><h3> 1-1. CI 도구</h3></summary>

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

<details><summary><h3>1-2. 브랜치 구조</h3></summary>

- 브랜치 구조
    - FE
        - main : 배포 브랜치
        - develop : 배포 이전 개발된 코드를 병합하고 CI를 진행하는 브랜치
        - feature : 기능을 개발하는 브랜치
        - hotfix : 급하게 수정해야하는 버그를 고치는 브랜치

        → dev를 둔다 — dev를 안둬서 main에 자주 합쳐지는 상황을 가정했을 때, 통합 검증이 안된 상태로 CDN에 배포된다면 리소스 낭비가 많아짐
        → 룩딱은 QA를 진행할 인력이 없고 규모도 안되기 때문에, 따로 release 브랜치를 두지 않고, 기능 개발 → develop → main 개발된 기능이 즉시 배포되도록 한다.
                
    - BE
        - main : EC2 내의 BE Docker Container에 배포하는 브랜치
        - 이하는 위와 동일
       
        
    - AI
        - main : EC2 내의 AI BE Docker Container에 배포하는 브랜치
        - 이하는 위와 동일

</details>

<details><summary><h3>1-3. CI 워크플로우</h3></summary>
#### 1. FE

AWS EC2 OS : 
    26.04 -> 너무 최신 소프트웨어라 안정성 검증이 아직 덜 됨
    24.04 -> 2년동안 큰 문제 없이 검증된 버전, 보안 지원 : 29.04
    22.04 -> 4년전에 나온 안정성이 높은 검증된 버전, 보안 지원 : 27.04
    보안 지원이 짧거나(22.04) 안정성 검증이 안 된(26.04) 다른 버전을 쓸 이유가 없으므로 24 버전 선택

- 브랜치
    - dev를 둔다 — dev를 안둬서 main에 자주 합쳐지는 상황을 가정했을 때, 통합 검증이 안된 상태로 CDN에 배포된다면 리소스 낭비가 많아짐
        
        → dev를 두고 통합 검증을 하고 배포되는 식이 자원 낭비를 줄이는 구조
        
- workflows

```yaml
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

<details><summary><h3>1-4. Docker Image 관리 전략</h3></summary>


*1단계에서 정리한 부분과 겹침 — 간단히 정리

- registry — ECR
- Repository 구성 — BE/AI 각각 별도 저장소로 분리
    
    `분리 이유`
    
    - 서비스 특성상 BE/AI 담당 인원이 명확히 분리된 팀 구조 — 담당 인원 및 서로의 역할 분리가 명확히 되어있어, 각각의 독립적인 개발 주기를 보장하기 위함
    - 배포 주기는 동일하지만, BE, AI 팀의 상황에 따른 배포를 위해 분리된 구조로 설계
    - 저장소별로 독립적인 보관개수 설정 가능 및 IAM 권한 부여 가능
    - 이미지 분리를 통해 이미지 추적 쉬워짐
    
- Tag 정책 — **Git commit SHA (7자리 짧은 SHA)** 사용, latest 배제
    - 애자일한 배포로 이미지가 자주 쌓이는 상황에서 롤백 용이성 위함
    - Sem.ver 제외 이유 → 애자일하게 배포하여 유저를 빠르게 수집해야 하는 상황에서, 배포도 자주 일어날텐데, tag 기준을 고르는 거 자체가 병목이 될 수 있음
        
        ```
        이번 배포는 1.0.1인가?
        이번엔 기능 추가니까 1.1.0인가?
        API 변경됐으니 2.0.0인가?
        ```
        
        내부 기준을 정하면 되겠지만, 굳이 시간 투자할 이유X 
        

- 이미지 관리 정책 — BE/AI 각각 35개씩 저장(기간 기반 삭제X)
    - rollback 정책
        - ECR 저장 비용 GB당 월 $0.10 → 이미지 하나 300~500MB 잡았을 때
        - BE/AI 각각 35개까지 저장
            - 이미지 하나 용량 250~400MB 정도라고 가정하면 (35+35)×300MB ≈ 21GB, GB당 $0.10이니 **월 약 $2.1(다소 과대 추정의 경향)**
            - 베이스 이미지에서 파생된 레이어는 공유 및 중복 제거해 실제로 커밋마다 쌓이는 레이어 용량은 조금 더 적을것으로 추정
            
            → 정확한 건 배포 후 재측정 필요
            
            → 2~4일치 이미지 추정
            
            - untagged image는 1일 후 삭제
        
        → 추후 개발 진행 후 배포 빈도 확인 후 결과에 따라 재조정 여부 있음

</details>

### 피드백

- 위키 구조 수정 — 단계별로 문서화 / 위키에 클라우드 섹션 추가
- jar/docker file 분리 — 맞을지? 우분투환경에 의해 달라질 것 — 지금은 감수해도 될듯
- 리포 별로 브랜치 표로 정리 — CI Trigger 개요 정리
- 빠른 배포를 위해 포기한 것들(한계점)이 무엇일지 정리
- 문서화 정리

→ 3단계 승인받을 때 같이 리뷰하기