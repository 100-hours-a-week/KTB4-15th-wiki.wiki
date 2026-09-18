<details><summary><h1>1. CI pipeline</h1></summary>

## **1. FE Workflow**

- FE는 Next.js SSR을 사용하며, 최종 배포는 ECR에 push된 Docker 이미지를 ECS/EC2 환경에서 실행하는 방식
- 기존처럼 GitHub Actions Runner의 Node 환경에서만 빌드하면, CI에서 사용하는 Node 버전과 Dockerfile 내부 Node 버전이 달라질 수 있다. 이 경우 “CI는 통과했지만 배포된 컨테이너에서는 실행되지 않는 문제”가 발생할 수 있다. 따라서 FE도 BE/AI와 동일하게 Docker 기반 빌드로 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 타입 검사, 린트, Next.js 빌드 수행
- FE Workflow
    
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
    

### **FE Dockerfile 기준**

Dockerfile의 `builder` stage에는 다음 흐름이 포함되어야 한다.

```
FROM node:24 AS builder

WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

COPY . .

RUN pnpm lint
RUN pnpm exec tsc --noEmit
RUN pnpm build
```

`lint`, `tsc --noEmit`, `next build` 중 하나라도 실패하면 Docker build 자체가 실패하고, CI도 실패한다.

#### **`output: 'standalone'` 설정**

Next.js를 Docker로 배포할 때 앱과 `node_modules` 전체를 이미지에 넣으면 이미지가 매우 커질 수 있다. 특히 Next.js, React, 빌드 도구, TypeScript, ESLint, 각종 dev dependency까지 최종 이미지에 섞이면 이미지 크기가 불필요하게 커진다.

Next.js의 `output: 'standalone'`은 빌드 시 실제 실행에 필요한 파일만 추적하여 `.next/standalone` 폴더를 생성한다.

공식 문서:

- https://nextjs.org/docs/app/api-reference/config/next-config-js/output
- https://docs.docker.com/guides/nextjs/

`next.config.js` 또는 `next.config.ts`에 다음 설정을 추가한다.

```
const nextConfig = {
  output: 'standalone',
};

module.exports = nextConfig;
```

단, `output: 'standalone'`은 서버 실행에 필요한 파일은 모아주지만, 다음 두 디렉터리는 기본으로 함께 복사하지 않는다.

```
public/
.next/static
```

따라서 runtime stage에서 아래 내용을 추가한다.

```
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
```

standalone output은 보통 `next start`가 아니라 다음 방식으로 실행한다.

```
CMD ["node", "server.js"]
```

---

## **2. BE Workflow**

BE는 Spring Boot 기반 서버이며, CI에서도 Docker 기반 빌드로 검증한다.

Runner의 JDK 환경으로 빌드하고 CD에서 Dockerfile로 이미지를 다시 빌드하면, CI와 CD의 빌드 환경이 달라질 수 있다. 이 경우 JDK 버전, Gradle 설정, OS 패키지 차이로 인해 CI는 통과했지만 배포 이미지 빌드에서 실패할 수 있다.

따라서 BE는 Dockerfile의 멀티 스테이지 빌드 구조를 사용하고, CI에서는 `builder` stage까지 빌드하여 테스트와 컴파일을 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 Gradle 테스트 및 빌드 수행
- BE Workflow
    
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
    

---

## **3. AI Workflow**

AI 서버도 FE/BE와 동일하게 Docker 기반 빌드로 검증한다.

Python 의존성, 시스템 패키지, 런타임 환경이 Runner와 Docker 이미지에서 달라질 수 있으므로, CI에서 최종 배포 이미지와 동일한 Dockerfile 흐름을 검증한다.

### **Steps**

1. 소스코드 다운로드
2. Docker Buildx 구성
3. Docker 컨테이너 기반 빌드
4. builder stage에서 의존성 설치, 코드 검사, 테스트 수행
- AI Workflow
    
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
    

#### **`concurrency`를 사용하는 이유**

PR에 커밋을 연달아 push하면 이전 실행 결과는 의미가 없어지는 경우가 많다.

`cancel-in-progress: true`를 설정하면 같은 브랜치에서 새 CI가 시작될 때 이전 실행을 자동 취소한다.

이를 통해 GitHub Actions 실행 시간을 줄이고, 불필요한 중복 빌드를 방지한다.

---

## **4. Crawler Workflow**

크롤러는 계속 실행되는 서버가 아니라, 정해진 시간에 실행되어 데이터를 수집하고 종료되는 배치 작업이다.

| 구분 | FE / BE / AI | Crawler |
| --- | --- | --- |
| 실행 형태 | 계속 실행되는 서버 | 실행 후 종료되는 배치 |
| 실행 환경 | EC2 컨테이너 | ECS Fargate |
| 성공 판단 | 서버 기동·healthcheck | 프로세스 종료 코드 |
| 배포 방식 | 이미지 태그 교체 | 이미지 태그 교체·태스크 정의 등록 |
| 주요 실패 | 빌드·서버 기동 실패 | JSON 변경·검증 실패·DB 저장 실패 |

```
Python crawler
  ↓
BFF API 호출
  ↓
JSON 응답 수신
  ↓
응답 구조와 필수 필드 검증
  ↓
상품 데이터 변환·저장
```

현재는 크롤러 코드와 JSON 파싱 테스트가 아직 구현되지 않은 상태다.
따라서 지금 CI의 목적은 다음으로 제한한다.

> ”현재 Dockerfile을 사용해
최종 runtime 이미지를 정상적으로 빌드할 수 있는가?”
> 

### **CI와 CD의 역할 분리**

| 검증 항목 | 담당 |
| --- | --- |
| Dockerfile 문법과 최종 이미지 빌드 | CI |
| Python 운영 의존성 설치 | CI |
| JSON fixture 기반 파싱 테스트 | 추후 CI에 추가 |
| 실제 BFF API 응답 검증 | 운영 크롤러 |
| ECR 이미지 push | CD |
| Fargate Task Definition 등록 | CD |
| Fargate Task 기동 | CD |
| Task Role 권한 | CD |
| 외부 API 네트워크 접근 | CD |
| 운영 DB 연결 | CD |
| 제한된 메모리 안에서 작업 완료 | CD·운영 |

### **Crawler CI 흐름**

```
1. 크롤러 코드 checkout
2. Docker Buildx 설정
3. builder stage 실행
4. Python 운영 의존성 설치
5. runtime stage 생성
6. 최종 이미지 빌드 성공 여부 확인
```

- Crawler Workflow
    
    ```yaml
    name: LookDDak Crawler CI
    
    on:
      pull_request:
        branches: ["main"]
    
    # CI는 저장소 코드를 읽기만 한다.
    permissions:
      contents: read
    
    # 같은 브랜치에 새로운 commit이 올라오면
    # 이전에 실행 중이던 CI를 취소한다.
    concurrency:
      group: crawler-ci-${{ github.head_ref }}
      cancel-in-progress: true
    
    jobs:
      build:
        name: Build Crawler Image
        runs-on: ubuntu-24.04
        timeout-minutes: 20
    
        steps:
          # PR의 소스 코드를 GitHub Runner로 가져온다.
          - name: Checkout code
            uses: actions/checkout@v7
            with:
              persist-credentials: false
    
          # BuildKit 캐시를 사용할 수 있도록
          # Docker Buildx 빌더를 준비한다.
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v4
    
          # Dockerfile의 builder와 runtime 단계를 끝까지 빌드한다.
          # PR CI이므로 ECR에는 이미지를 push하지 않는다.
          - name: Build runtime image
            uses: docker/build-push-action@v7
            with:
              context: .
              push: false
              build-args: |
                GIT_SHA=${{ github.sha }}
              tags: lookddak-crawler:ci
              cache-from: type=gha
              cache-to: type=gha,mode=max
    ```
</details>

<details><summary><h1>2. CD pipeline</h1></summary>



</details>
