# 1. CI(지속적 통합) 파이프라인 설계

<details><summary><h3>CI/CD의 필요성</h3></summary>

룩딱은 스타트업 기업으로서 코드 변경이 자주 발생한다. 따라서 코드 통합 과정도 빈번하게 이루어질 수밖에 없다.

이에 따라 CI/CD 환경을 구축하여 코드를 지속적으로 통합하고, 품질을 검증하며, 빠르게 배포할 수 있는 구조를 마련하고자 한다.

</details>

<details><summary><h3>Self Hosted Runner vs Hosted Runner</h3></summary>

룩딱은 이제 막 출시를 시작한 스타트업 기업이므로, 현재 단계에서는 비용을 최소화하는 것이 우선적인 과제이다.

**1. Self Hosted Runner**

- 장점
  - CI 환경이 항상 같은 서버에서 실행되므로, 캐싱 등을 활용해 빌드 시간을 단축할 수 있다.
  - Polling 방식으로 GitHub 코드를 가져오면, Hosted Runner와 달리 외부 접근 포인트를 별도로 만들지 않아도 된다.

- 단점
  - EC2 내부에 별도의 CI/CD 도구를 설치해야 하므로 EC2 리소스를 사용한다.
  - 유지보수를 직접 수행해야 한다.

**2. Hosted Runner**

GitHub, GitLab 등에서 제공하는 CI/CD 러너이다.

- 장점
  - 별도의 서버 구축이나 유지보수가 필요 없다.
  - 매번 독립적인 환경에서 실행되므로 이전 작업의 영향을 받지 않는다.

- 단점
  - 매번 다른 독립 환경에서 실행되므로, 배포 시 EC2 접속 등 별도 처리가 필요하다.

위 사항을 고려하여 CI/CD 도구를 선택한다.

</details>

<details><summary><h3>1-1. CI 도구</h3></summary>

- 코드 저장소: GitHub
- 팀 구성: 6명, 클라우드 담당 2명이 인프라와 CI/CD를 겸임
- 배포 대상: EC2 1대, Docker Compose, ECR
- 최종 산출물: Docker 이미지(BE/AI 각각) -> ECR push

1. **GitHub Actions**

   `비용` - 실행 시간 기준 과금

   - Private repo Free 플랜 기준 월 2,000분, artifact storage 500MB, cache storage repo당 10GB 제공
   - Public repo는 무제한 제공, 초과 시 분당 $0.006 과금

   https://docs.github.com/en/billing/concepts/product-billing/github-actions

   https://docs.github.com/en/billing/reference/actions-runner-pricing

   -> Public repo를 사용할 예정이므로 별도 요금은 발생하지 않는다.

   `장점`

   - GitHub와 통합되어 있어 git push, PR 생성 등의 동작과 연동해 runner가 실행된다.
   - 별도 서버가 필요 없다.
   - Public repo 사용 시 무료이다.
   - Private repo를 사용하더라도 V1 트래픽 수준에서는 요금이 부과될 가능성이 낮다.

   `단점`

   - GitHub 생태계에 종속된다.

2. **GitLab CI/CD**

   저장소, 이슈 관리, 컨테이너 레지스트리, 파이프라인을 함께 관리할 수 있는 종합 플랫폼이다.

   `장점`

   - 컨테이너 레지스트리가 기본 내장되어 있어 GitLab만 사용한다면 ECR 없이도 이미지 저장이 가능하다.
   - 단, 이미 ECR을 사용할 예정이므로 해당 장점의 의미는 크지 않다.

   `단점`

   - GitHub repo를 사용하려면 저장소 이전이 필요하며, 관리 지점이 추가된다.
   - 무료 한도가 월 400분으로 GitHub Actions보다 비용 발생 가능성이 높다.

   https://about.gitlab.com/pricing/

3. **Jenkins**

   `장점`

   - 다양한 SCM, 클라우드, 빌드 환경과 연동할 수 있다.
   - 플러그인 생태계가 풍부하다.
   - 파이프라인 설계 자유도가 높다.

   `단점`

   - 별도의 관리 포인트가 생긴다.
   - 서버를 직접 운영해야 하므로 추가 EC2가 필요하다.
   - 서버 보안, 패치, 업데이트 등 운영 부담이 증가한다.

4. **CircleCI**

   SaaS 기반 CI/CD 서비스이다.

   - 고성능 Docker 캐시 레이어를 사용할 수 있다.
   - GitHub에 내장된 서비스가 아닌 서드파티 CI이므로 별도 Webhook 설정이 필요하다.
   - 비용
     - 월 6,000분 무료
     - 사용자 5명 제한
     - Webhook 메시지에 포함된 개발자 계정 정보를 확인하고 5명까지만 제한하도록 구성해야 한다.

   -> 우리 팀은 개발자가 6명이므로 적합하지 않다.

5. **DroneCI**

   Self-hosted 기반 CI/CD 서비스이다.

   - 파이프라인의 각 단계(빌드, 테스트, 배포)가 독립된 Docker 컨테이너에서 동작한다.

   -> On-premise 유지보수 및 리소스 비용이 발생한다.

#### 결론 : Github Action 선택

1. 비용 절감: Public repository를 활용할 예정이므로 무료

2. 운영 공수 최소화: Jenkins나 DroneCI처럼 별도의 Master/Worker EC2 서버를 구축하고 보안 패치나 업데이트를 관리할 필요가 없다.

3. 팀 규모 제약 없음: CircleCI처럼 사용자 수 5명 제한에 걸려 계정을 우회하거나 추가 비용을 지불할 필요가 없다.

4. 통합성: 기존 코드베이스와 PR, Commit 이벤트가 완벽히 연동되어 Webhook 등 복잡한 외부 연동 설정이 필요 없다.

</details>

<details><summary><h3>1-2. 브랜치 구조</h3></summary>

<h2><strong>1. 브랜치 전략</strong></h2>

이름 | From | To | 주요 역할 및 설명 | 권한 및 운영 규칙
-- | -- | -- | -- | --
main | - | - | 실제 사용자에게 서비스되는 운영 코드 관리 | 직접 Push 금지, PR 필수, Pr Merge 시 배포된다.
develop | main | main | 다음 배포를 위해 기능 개발을 통합하고 검증하는 개발 브랜치 | 직접 Push 금지, PR 및 CI 통과 필수
feature/* | develop | develop | 단위 기능 개발 또는 작업 수행 | 작업 완료 후 PR 생성 및 develop으로 Merge 시 브랜치 삭제 권장
hotfix/* | main | main, develop | 운영 환경(main)에서 발생한 긴급 버그 수정 | 수정 및 검증 완료 후 main과 develop 양쪽에 모두 Merge 및 브랜치 삭제

**develop 브랜치를 두는 이유: 배포 횟수를 줄이기 위해서다.**

**현재 무중단 배포를 포기하고 짧은 다운타임을 감수**하기로 했다. 대신 **트래픽이 적은 시간대에 배포하는 전략**을 채택했다.

즉 우리 구조에서 **배포 1회 = 다운타임 1회**다. feature가 main으로 직행하면 하루에 여러 번 다운타임이 발생하고, 그중 상당수가 트래픽 시간대에 걸린다. 따라서 develop은 **여러 feature를 모아 한 번에 배포하는 버퍼** 역할로 둔다.

### Git repository 구성


저장소 | 공개 여부 | 산출물 | 배포 대상
-- | -- | -- | --
lookddak-fe | Public | Docker 이미지 | EC2 (compose)
lookddak-be | Public | Docker 이미지 | EC2 (compose)
lookddak-ai | Public | Docker 이미지 | EC2 (compose)
lookddak-crawler | Public | Docker 이미지 | ECS Fargate


<!-- notionvc: 9b882282-56cb-4c46-adff-678e9bbdbd3a -->

<p>크롤러는 별도로 develop 브랜치를 두지 않는다. Fargate 태스크는 스케줄에 맞춰 뜨고 끝나면 사라지므로, 이미지를 바꿔도 <strong>사용자가 겪는 다운타임이 없다.</strong></p>
<p>따라서 feature → main의 브랜치 구조를 가진다.</p>
<h2><strong>2. 브랜치 별 CI 동작 시점</strong></h2>
<ol>
<li>feature/* → develop (기능 개발)</li>
<li>develop → main (운영 서버 배포)</li>
<li>hotfix → main (긴급 수정)</li>
<li>hotfix → develop (긴급 수정)</li>
</ol>

</details>

<details><summary><h3>1-3. CI 워크플로우</h3></summary>

## 1. FE Workflow

FE는 Next.js SSR을 사용하며, 최종 배포는 ECR에 push된 Docker 이미지를 ECS/EC2 환경에서 실행하는 방식이다.

기존처럼 GitHub Actions Runner의 Node 환경에서만 빌드하면, CI에서 사용하는 Node 버전과 Dockerfile 내부 Node 버전이 달라질 수 있다. 이 경우 “CI는 통과했지만 배포된 컨테이너에서는 실행되지 않는 문제”가 발생할 수 있다.

따라서 FE도 BE/AI와 동일하게 Docker 기반 빌드로 검증한다.

### Steps

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 타입 검사, 린트, Next.js 빌드 수행

<details><summary>FE Workflow</summary>

```yaml
name: Lookddack Frontend CI

on:
  pull_request:
    branches: [ "develop", "main" ]

concurrency:
  group: fe-ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  test-and-build:
    name: Frontend CI Pipeline (Docker)
    runs-on: ubuntu-24.04
    timeout-minutes: 15

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and Test in Docker
        uses: docker/build-push-action@v5
        with:
          context: .
          target: builder
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

</details>

### FE Dockerfile 기준

Dockerfile의 `builder` stage에는 다음 흐름이 포함되어야 한다.

```dockerfile
FROM node:24 AS builder

WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

COPY . .

RUN pnpm lint
RUN pnpm exec tsc --noEmit
RUN pnpm build
```

`lint`, `tsc --noEmit`, `next build` 중 하나라도 실패하면 Docker build 자체가 실패하고, CI도 실패한다.

#### `output: 'standalone'` 설정

Next.js를 Docker로 배포할 때 앱과 `node_modules` 전체를 이미지에 넣으면 이미지가 매우 커질 수 있다. 특히 Next.js, React, 빌드 도구, TypeScript, ESLint, 각종 dev dependency까지 최종 이미지에 섞이면 이미지 크기가 불필요하게 커진다.

Next.js의 `output: 'standalone'`은 빌드 시 실제 실행에 필요한 파일만 추적하여 `.next/standalone` 폴더를 생성한다.

공식 문서:

- https://nextjs.org/docs/app/api-reference/config/next-config-js/output
- https://docs.docker.com/guides/nextjs/

`next.config.js` 또는 `next.config.ts`에 다음 설정을 추가한다.

```js
const nextConfig = {
  output: 'standalone',
};

module.exports = nextConfig;
```

단, `output: 'standalone'`은 서버 실행에 필요한 파일은 모아주지만, 다음 두 디렉터리는 기본으로 함께 복사하지 않는다.

```text
public/
.next/static
```

따라서 runtime stage에서 아래 내용을 추가한다.

```dockerfile
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
```

standalone output은 보통 `next start`가 아니라 다음 방식으로 실행한다.

```dockerfile
CMD ["node", "server.js"]
```

---

## 2. BE Workflow

BE는 Spring Boot 기반 서버이며, CI에서도 Docker 기반 빌드로 검증한다.

Runner의 JDK 환경으로 빌드하고 CD에서 Dockerfile로 이미지를 다시 빌드하면, CI와 CD의 빌드 환경이 달라질 수 있다. 이 경우 JDK 버전, Gradle 설정, OS 패키지 차이로 인해 CI는 통과했지만 배포 이미지 빌드에서 실패할 수 있다.

따라서 BE는 Dockerfile의 멀티 스테이지 빌드 구조를 사용하고, CI에서는 `builder` stage까지 빌드하여 테스트와 컴파일을 검증한다.

### Steps

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 Gradle 테스트 및 빌드 수행

<details><summary>BE Workflow</summary>

```yaml
name: Lookddack BE CI

on:
  pull_request:
    branches: [ "develop", "main" ]

concurrency:
  group: be-ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  test-and-build:
    name: Backend CI Pipeline (Docker)
    runs-on: ubuntu-24.04
    timeout-minutes: 15

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and Test in Docker
        uses: docker/build-push-action@v5
        with:
          context: .
          target: builder
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

</details>

---

## 3. AI Workflow

AI 서버도 FE/BE와 동일하게 Docker 기반 빌드로 검증한다.

Python 의존성, 시스템 패키지, 런타임 환경이 Runner와 Docker 이미지에서 달라질 수 있으므로, CI에서 최종 배포 이미지와 동일한 Dockerfile 흐름을 검증한다.

### Steps

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 의존성 설치, 코드 검사, 테스트 수행

<details><summary>AI Workflow</summary>

```yaml
name: Lookddack AI CI

on:
  pull_request:
    branches: [ "develop", "main" ]

concurrency:
  group: ai-ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  test-and-build:
    name: AI Backend CI Pipeline
    runs-on: ubuntu-24.04
    timeout-minutes: 15

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and Test in Docker
        uses: docker/build-push-action@v5
        with:
          context: .
          target: builder
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

</details>

#### `concurrency`를 사용하는 이유

PR에 커밋을 연달아 push하면 이전 실행 결과는 의미가 없어지는 경우가 많다.  
`cancel-in-progress: true`를 설정하면 같은 브랜치에서 새 CI가 시작될 때 이전 실행을 자동 취소한다.

이를 통해 GitHub Actions 실행 시간을 줄이고, 불필요한 중복 빌드를 방지한다.

---

## 4. Crawler Workflow

크롤러는 FE/BE/AI와 CI 목적이 다르다.

| 구분 | FE / BE / AI | Crawler |
| --- | --- | --- |
| 실행 환경 | EC2 또는 컨테이너 런타임 | ECS Fargate |
| 배포 방식 | 이미지 태그 교체 | 태스크 정의 리비전 등록 |
| 주요 실패 양상 | 빌드/테스트 실패를 CI에서 확인 가능 | 빌드는 성공하지만 Selenium 실행 시 브라우저가 뜨지 않을 수 있음 |

Selenium 크롤러는 Python 코드만 있어서는 동작하지 않는다. 실제 웹페이지를 렌더링할 브라우저와, Selenium 명령을 브라우저에 전달하는 드라이버가 함께 필요하다.

```text
Python crawler code
  ↓
Selenium
  ↓
ChromeDriver
  ↓
Chromium
```

CI의 목적은 Fargate 운영 환경 전체를 검증하는 것이 아니다.  
GitHub Actions에서 `docker run`은 GitHub runner의 Docker 환경에서 실행되며, ECS Fargate와 커널, 보안 프로파일, 네트워크, 리소스 제한이 다르다.

따라서 크롤러 CI의 목적은 다음으로 제한한다.

```text
이 Docker 이미지 안에 Selenium 실행에 필요한 브라우저 구성 요소가 제대로 들어 있는가?
```

### CI와 CD의 역할 분리

| 검증 항목 | 담당 단계 |
| --- | --- |
| Chromium / ChromeDriver가 이미지 안에 존재하는가 | CI |
| Chromium과 ChromeDriver 메이저 버전이 일치하는가 | CI |
| Selenium이 컨테이너 안에서 로컬 HTML을 열 수 있는가 | CI |
| Fargate task가 실제로 기동되는가 | CD |
| Fargate task role 권한이 맞는가 | CD |
| Fargate 네트워크 설정이 맞는가 | CD |
| Fargate 메모리 제한 안에서 실행되는가 | CD |

### Chromium을 사용하는 이유

크롤러 컨테이너에서는 Google Chrome 대신 Chromium을 사용한다.

| 구분 | Chrome | Chromium |
| --- | --- | --- |
| 성격 | Google 공식 브라우저 | 오픈소스 기반 브라우저 |
| 설치 | Google repository 추가가 필요한 경우가 많음 | Debian/Ubuntu apt로 설치 가능 |
| 컨테이너 구성 | 상대적으로 복잡 | 상대적으로 단순 |

크롤러 이미지는 `chromium`과 `chromium-driver`를 함께 설치한다.  
둘의 메이저 버전이 맞지 않으면 Docker 이미지 빌드는 성공하더라도 Selenium WebDriver 세션 생성 시점에 실패할 수 있다.

Selenium Manager가 실행 시점에 인터넷에서 ChromeDriver를 다운로드하지 않도록, 코드에서 브라우저와 드라이버 경로를 명시한다.

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options

options = Options()
options.binary_location = "/usr/bin/chromium"

service = Service(executable_path="/usr/bin/chromedriver")

driver = webdriver.Chrome(service=service, options=options)
```

이렇게 하면 이미지 안에 포함된 Chromium / ChromeDriver 조합을 사용하므로, 운영 실행 시점의 네트워크 의존성을 줄이고 버전 불일치 가능성을 낮출 수 있다.

### 컨테이너 전용 실행 옵션

Selenium은 일반 로컬 PC가 아니라 컨테이너 환경에서 실행되므로 Chrome 옵션을 명시해야 한다.

| 옵션 | 필요한 이유 |
| --- | --- |
| `--headless=new` | 화면 없는 서버 환경에서 브라우저 실행 |
| `--no-sandbox` | 컨테이너 권한 환경에서 Chromium 실행 실패 방지 |
| `--disable-dev-shm-usage` | Docker/Fargate의 작은 `/dev/shm` 문제 회피 |
| `--disable-gpu` | GPU 없는 서버 환경에서 오류 방지 |

`/dev/shm`은 Chrome이 렌더링 과정에서 사용하는 메모리 기반 임시 공간이다. Docker/Fargate에서는 기본 크기가 작아 페이지 로딩 중 탭 크래시가 발생할 수 있다.

일반 Docker에서는 `--shm-size`로 `/dev/shm` 크기를 키울 수 있지만, Fargate에서는 해당 방식을 사용할 수 없다. 따라서 Chromium이 `/dev/shm` 대신 `/tmp`를 사용하도록 `--disable-dev-shm-usage` 옵션을 추가한다.

CI에서도 `--shm-size`를 별도로 키우지 않는다. GitHub runner에서만 사용할 수 있는 조건으로 테스트가 통과하면, Fargate에서는 실패할 수 있기 때문이다.

### Crawler CI 흐름

```text
1. 코드 checkout
2. Docker 이미지 빌드
3. 빌드한 이미지를 GitHub runner Docker에 load
4. 이미지 안에서 verify_stack 실행
```

`verify_stack`은 운영 환경 전체를 검증하는 테스트가 아니다.  
이 스크립트는 이미지 안에 필요한 브라우저 스택이 정상적으로 들어 있는지 확인한다.

```text
crawler.verify_stack 역할

1. chromium / chromedriver 바이너리가 존재하고 실행되는지 확인
2. 두 메이저 버전이 일치하는지 확인
3. Selenium WebDriver 세션이 생성되는지 확인
4. 로컬 HTML 파일을 열어 title을 읽을 수 있는지 확인
5. driver.quit()으로 브라우저 프로세스를 정상 종료하는지 확인
```

<details><summary>Crawler Workflow</summary>

```yaml
name: Lookddack Crawler CI

on:
  pull_request:
    branches: [ "main" ]

concurrency:
  group: crawler-ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  test-and-build:
    name: Crawler CI Pipeline
    runs-on: ubuntu-24.04
    timeout-minutes: 20

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: false
          load: true
          tags: lookddak-crawler:ci
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Verify browser stack in image
        run: |
          docker run --rm lookddak-crawler:ci \
            python -m crawler.verify_stack
```

</details>

따라서 크롤러 검증은 CI와 CD로 역할을 나눈다.

```text
CI = 이미지 안에 필요한 브라우저 스택이 들어 있는지 검증
CD = 실제 Fargate 환경에서 task가 실행되는지 검증
```

</details>

<details><summary><h3>1-4. Docker Image 관리 전략</h3></summary>

- Registry: ECR
- Repository 구성: BE/AI 각각 별도 저장소로 분리

  `분리 이유`

  - 서비스 특성상 BE/AI 담당 인원이 명확히 분리된 팀 구조이다.
  - 담당 인원과 역할이 명확히 분리되어 있으므로, 각각의 독립적인 개발 주기를 보장하기 위함이다.
  - 배포 주기는 동일하지만, BE와 AI 팀의 상황에 맞춰 배포할 수 있도록 분리된 구조로 설계한다.
  - 저장소별로 독립적인 보관 개수 설정 및 IAM 권한 부여가 가능하다.
  - 이미지 분리를 통해 이미지 추적이 쉬워진다.

<h3>ECR repository</h3>

레포 | 이미지 크기 | 보관 개수 | 용량
-- | -- | -- | --
lookddak-be | ~300 MB | 35 | 10.5 GB
lookddak-ai | ~400 MB | 35 | 14.0 GB
lookddak-fe | ~180 MB | 35 | 6.3 GB
lookddak-crawler | ~1.0 GB | 10 | 10.0 GB
  |   | 합계 | 40.8 GB


<p>40.8 GB × $0.10 = 월 약 $4.1</p>
<p>Selenium 크롤러 이미지는 Chrome/Chromium과 관련 OS 라이브러리를 포함하므로 일반 BE/FE/AI 이미지보다 커질 가능성이 높다.</p>
<ul>
<li>비용 산정에서는 1.0GB를 기준으로 계산하되, 실제 크기는 베이스 이미지에 따라 달라질 수 있어 최초 push 후 ECR 저장 용량으로 보정</li>
<li>크롤러는 Fargate scheduled task로 실행되며 상시 서비스보다 롤백 요구가 낮으므로 최근 10개 이미지만 보관</li>
</ul>


- Tag 정책: **Git commit SHA(7자리 짧은 SHA)** 사용, latest 배제

  - 애자일한 배포로 이미지가 자주 쌓이는 상황에서 롤백을 용이하게 하기 위함이다.
  - SemVer 제외 이유

    -> 애자일하게 배포하여 유저를 빠르게 수집해야 하는 상황에서는 배포가 자주 발생할 수 있다. 이때 태그 기준을 정하는 것 자체가 병목이 될 수 있다.

    ```text
    이번 배포는 1.0.1인가?
    이번엔 기능 추가니까 1.1.0인가?
    API 변경됐으니 2.0.0인가?
    ```

    내부 기준을 정할 수는 있지만, 현재 단계에서 굳이 시간을 투자할 이유는 없다.

- 이미지 관리 정책: BE/AI 각각 35개씩 저장(기간 기반 삭제 X)

  - Rollback 정책
    - ECR 저장 비용은 GB당 월 $0.10이다.
    - 이미지 하나를 300~500MB로 가정한다.
    - BE/AI 각각 35개까지 저장한다.
      - 이미지 하나 용량을 250~400MB 정도로 가정하면 `(35 + 35) × 300MB ≈ 21GB`이다.
      - GB당 $0.10이므로 **월 약 $2.1** 수준이다.
      - 다소 과대 추정의 경향이 있다.
      - 베이스 이미지에서 파생된 레이어는 공유 및 중복 제거되므로, 실제로 커밋마다 쌓이는 레이어 용량은 조금 더 적을 것으로 추정한다.

    -> 정확한 비용은 배포 후 재측정이 필요하다.

    -> 약 2~4일치 이미지로 추정한다.

    - untagged image는 1일 후 삭제한다.

  -> 추후 개발 진행 후 배포 빈도를 확인하고, 결과에 따라 재조정할 수 있다.

</details>

<details><summary><h3>1-5. 실패 처리 정책</h3></summary>

1. **feat → dev(hotfix) PR 단계 — 빌드 테스트 실패**
    - branch protection으로 머지 버튼 자체를 막음
        
        → 애자일하게 빠른 배포를 해야 하는 상황 + 인력이 적은데, CI 실패된 코드가 dev에 통합되게 되면 디버깅 및 복구에 많은 비용 소모(애초에 차단)
        
    - 영향 범위: PR 작성자 1명 — 담당해서 처리
    - 새 커밋 push → `synchronize`로 CI 자동 재실행
    - 알림: GitHub 기본값(PR trigger한 사람에게만 알림 가도록 설정)

2. **dev → main PR**
    - feat→dev와 동일하게 새 커밋으로 재검증
    - dev는 여러 사람이 작업한 코드가 통합되어 있는 환경이므로, 해당 repo를 사용하고 있는 모든 파트 인원에게 알리는게 적절
        - discord 알림 webhook 설정은 하지 않음 — 인원이 많지 않으므로 직접 알리는 방식 채택

</details>

<details><summary><h3>1-6. 현재 구조의 한계점</h3></summary>

1. 빠르게 배포해야 하는 상황과 대치 — dev에 여러 feature가 쌓였다가 main으로 승격되는 구조는 feature가 많아질 경우, 하나의 feature만 문제가 생겨도 dev에 통합되지 못해 배포가 늦어질 수 있다.
2. AI-BE 통합 검증의 부재
    - CI가 개별 repo/build 단위의 검증에 머무르므로, FE-BE-AI 간 API 계약 변경을 사전에 완전히 보장하지 못한다.
3. 테스트 코드 불확실 — 테스트 코드가 핵심 로직을 정확히 검증하는지 미정이기 때문에 CI flow자체가 불확실성을 가지고 있다.


</details>

