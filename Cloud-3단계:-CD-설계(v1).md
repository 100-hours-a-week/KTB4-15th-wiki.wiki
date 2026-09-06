# CD 설계(v1)

<details><summary><h1>1. 배포 전략</h1></summary>

1. 메모리
    - 유휴 상태 합계: 약 1.3~2.1GB (OS+Docker 300-400MB, Spring 700MB-1.2GB, FastAPI 300-500MB)
    - t3.medium 총 메모리: 4GB → 유휴 시 여유분 1.9~2.7GB
    - blue/green을 가정했을 때 4GB 안에 들어갈 여유는 있음
2. 라우팅 장비의 부재
    - nginx, alb 둘다 부재한 아키텍처 → 트래픽 전환해줄 게 없다.
3. 데이터베이스 스키마 변경
    - 초기 배포 시기이기 때문에, 데이터베이스 스키마가 많이 변경될것으로 예상된다. 중단 배포를 진행하면 트래픽이 유입되지 않는 정적 상태에서 DB 마이그레이션을 진행하므로 동시성 이슈나 데이터 유실 위험이 없다.
4. 서비스 특성
    - 서비스를 사용하다가 중단 배포가 진행 되어 서비스를 이용할 수 없는 시간은 약 몇 분 내이다.
    - 서비스 이용자 수가 크게 많지 않다.
    - 한국인 대상 국내 서비스이기 때문에, 저 트래픽 시간대가 명확하다.

컴퓨팅 리소스는 무중단 배포를 진행하는데 여유가 있으나, 라우팅 어플리케이션을 추가로 설정해야 하며, 무중단 배포 시 고려해야할 점(DB 마이그레이션 등)은 추가 유지보수 대상이다. 또한 서비스 특성 상 중단배포 시 크게 서비스 퀄리티에 영향이 있지 않을 것이므로 **중단 배포를 진행**한다.

**결론 — 중단 배포(in-place recreate) 채택 + 저트래픽 시간대 배포(hotfix 예외)**

- 저트래픽 시간대(ex. 새벽)에 수행해 사용자 영향 줄이기
    - 다만 배포 후 헬스 체크 및 rollback 절차를 명확히 명시
- 심각한 장애나 보안 이슈를 수정하는 hotfix는 시간대 제한의 예외로 둠
- docker image pull은 컨테이너 교체전 시행해 다운타임에 포함하지 않도록 함

https://techoral.com/aws/aws-codedeploy-guide.html

</details>

<details><summary><h1>2. CD 실행 트리거</h1></summary>

1. CD 트리거 종류
    - main에 합칠 때 이미 develop에서 Main 으로 향하는 PR을 확인하고 Merge 버튼을 누를 것이므로 CD 수동 트리거는 필요하지 않다. 또한 hotfix/* 브랜치에서는  따라서 모든 CD는 자동 트리거 방식을 사용한다.
2. CD 동작 시점
    1. develop -> main (일반적인 배포)
    2. hotfix -> main (긴급 수정)

</details>


<details><summary><h1>3. CD Pipeline 설계</h1></summary>

### 3.1. 배포 보안 설계

1. 배포 시 AWS 접속, 환경변수 및 Secret 관리 방식
    
    
    | 방식 | 설명 | 장점 | 단점 | 우리 서비스 적합도 |
    | --- | --- | --- | --- | --- |
    | IAM User Access Key를 GitHub Secrets에 저장 | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` 저장 | 설정이 쉬움 | 장기 키 유출 위험, 회수/교체 부담 | 낮음 |
    | IAM User 키 + AssumeRole | GitHub에는 낮은 권한 키 저장, 실제 작업은 Role assume | 직접 access key보다 권한 분리 가능 | 그래도 장기 키를 저장함 | 보통 |
    | GitHub OIDC + IAM Role | GitHub가 임시 토큰 발급, AWS STS가 임시 자격증명 발급 | 장기 키 저장 없음, 권한 최소화 가능, 현재 권장 방식 | 초기 설정이 조금 복잡 | 높음 |
    
    **결론 : GitHub에 AWS 장기 키를 저장하지 않는다. — OIDC 사용**
    
    *단순히 v1만 고려한 CI/CD이지만, CI/CD는 추후 확장 설계에 따라 재조정이 필요하므로, 지금 보안적인 요소를 챙기는게 맞을것이라는 판단
    
    ```
    OIDC 인증 방식
    
    OIDC로 인증하고 → STS로 임시 키를 받고 → 그 키로 S3/ECR/CloudFront/SSM 같은 AWS API를 호출하는 흐름
    
    - 매번 CD workflow가 돌 때마다 흐름을 반복 → 보통 수 초 이내로 끝남
    1. Github가 특정 workflow에 OIDC 토큰 발급
    2. Github actions → AWS STS(Security Token Service)에 IAM Role Assume(권한 위임) 요청
        
        AWS STS — AWS 리소스에 대한 일시적이고 제한적인 접근 권한(임시 보안 자격 증명)을 생성하여 제공하는 웹 서비스
        
    3. 토큰 발급자 및 repo, branch 등의 조건 확인 후 AWS STS가 임시 자격증명 발급 → 1시간여 정도의 유효기간
    4. Github actions가 해당 임시키로 AWS API 호출
    ```
    
2. 권한
    
    ```bash
    lookddak-fe-deploy-role
      - S3 접근 권한
      - CloudFront 접근 권한
      - Parameter Store 접근 권한
    
    lookddak-be-deploy-role
      - ECR 접근 권한
      - EC2 접근 권한
    
    EC2 instance role
      - Parameter Store 접근 권한
    ```
    

### 3.2. FE 파이프라인


이미지 빌드까지는 CI와 동일

#### STEP

1. 코드 checkout
2. Git SHA 생성
3. pnpm/Node 설정
4. 의존성 설치
5. AWS OIDC 인증
6. 파라미터 스토어에서 환경 변수 불러오기
7. pnpm build
8. dist/를 S3 backups/<SHA>/에 업로드
9. healthcheck
    - 단순히 HTTP 200만 확인하는 것을 넘어, 로컬 빌드 결과물의 Hash명과 실제 CloudFront가 반환하는 index.html 내 Hash명을 비교하여 구버전 캐시 상태를 감지합니다.
    
    9-1. rollback
    
    - 배포 실패 시 `aws s3api copy-object`를 호출해 이전 `index.html` 버전으로 원복하고 무효화를 재실행합니다.

<details><summary><h4> workflows </h4></summary>

```yaml
name: Frontend CI/CD Pipeline

on:
  push:
    branches:
      - main

permissions:
  id-token: write 
  contents: read

jobs:
  deploy:
    name: Build & Deploy Frontend
    runs-on: ubuntu-latest

    steps:
      # 1. 코드 checkout
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. 짧은 Git SHA 생성
      - name: Set Short Git SHA
        id: vars
        run: echo "SHORT_SHA=${GITHUB_SHA:~0,7}" >> $GITHUB_OUTPUT

      # 3. pnpm/Node 설정
      - name: Install pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 9

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'

      # 4. 의존성 설치
      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      # 5. AWS OIDC 인증
      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      # 6. 파라미터 스토어에서 환경 변수 불러오기 (.env 파일 생성)
      - name: Fetch Environment Variables from SSM Parameter Store
        run: |
          aws ssm get-parameters-by-path \
            --path "/my-app/frontend/" \
            --with-decryption \
            --query "Parameters[*].[Name,Value]" \
            --output text | awk -F'/' '{print $NF}' | sed 's/\t/=/' > .env

      # 7. pnpm build (빌드 시점에 .env 주입됨)
      - name: Build project
        run: pnpm build

      # 8. S3 백업 및 최신 정적 자원 업로드
      # 8-1. dist/를 S3 backups/<SHA>/ 에 백업
      # 8-2. 루트 버킷으로 최신 빌드 동기화 (S3 Versioning에 의해 index.html 새 버전 생성)
      - name: Upload to S3 (Backup & Root Sync)
        run: |
          aws s3 sync ./dist s3://${{ secrets.S3_BUCKET_NAME }}/backups/${{ steps.vars.outputs.SHORT_SHA }}/
          aws s3 sync ./dist s3://${{ secrets.S3_BUCKET_NAME }}/ --delete --exclude "backups/*"

      # 9. Health Check (CloudFront 캐시 무효화 및 캐시 반영 검증)
      - name: Invalidate Cache & Verify Deployment
        id: healthcheck
        # 9.1CloudFront 캐시 무효화 실행
        run: |
          INVALIDATION_ID=$(aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*" \
            --query "Invalidation.Id" --output text)

          echo "Waiting for CloudFront Invalidation ($INVALIDATION_ID)..."
          aws cloudfront wait invalidation-completed \
            --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
            --id $INVALIDATION_ID

          # 로컬 빌드 결과물의 최신 JS 파일명 추출
          LATEST_JS=$(grep -oE 'assets/[a-zA-Z0-9_-]+\.js' ./dist/index.html | head -n 1)

          # CloudFront가 실제로 응답하는 index.html 내 JS 파일명 추출
          SERVED_JS=$(curl -s https://${{ secrets.FRONTEND_DOMAIN }}/index.html | grep -oE 'assets/[a-zA-Z0-9_-]+\.js' | head -n 1)

          echo "Latest Build JS: $LATEST_JS"
          echo "Served CloudFront JS: $SERVED_JS"

          # 구버전 캐시 응답 시 Health Check 실패 처리
          if [ "$LATEST_JS" != "$SERVED_JS" ]; then
            echo "Health Check Failed: CloudFront is serving a stale cache!"
            exit 1
          fi

          echo "Health Check Passed: CloudFront is serving the latest version."

      # 10-1. 오류 발생 시 S3 Versioning API 기반 자동 롤백
      - name: Automatic Rollback on Failure
        if: failure() && steps.healthcheck.outcome == 'failure'
        run: |
          echo "=================================================="
          echo "Health Check Failed! Initiating S3 Versioning Rollback..."
          echo "=================================================="

          # index.html의 이전 버저닝 ID 추출 (Versions[1]이 직전 정상 버전)
          PREVIOUS_VERSION=$(aws s3api list-object-versions \
            --bucket "${{ secrets.S3_BUCKET_NAME }}" \
            --prefix "index.html" \
            --query "Versions[1].VersionId" \
            --output text)

          if [ -n "$PREVIOUS_VERSION" ] && [ "$PREVIOUS_VERSION" != "None" ]; then
            echo "Restoring index.html to Previous Version ID: $PREVIOUS_VERSION"

            # S3 Versioning API로 index.html 복원
            aws s3api copy-object \
              --bucket "${{ secrets.S3_BUCKET_NAME }}" \
              --copy-source "${{ secrets.S3_BUCKET_NAME }}/index.html?versionId=$PREVIOUS_VERSION" \
              --key "index.html"

            # index.html 무효화 재실행
            INVALIDATION_ID=$(aws cloudfront create-invalidation \
              --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
              --paths "/index.html" \
              --query "Invalidation.Id" --output text)

            aws cloudfront wait invalidation-completed \
              --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
              --id $INVALIDATION_ID

            echo "Rollback successfully completed!"
          else
            echo "Rollback Failed: No previous S3 version found."
          fi
```

</details>

### 3.3. BE/AI-BE pipeline

#### STEP

이미지 빌드까지는 CI와 동일

1. Checkout
2. 태그 생성
3. Docker image build (앞서 생성된 태그 부착)
4. AWS OIDC 인증
5. Docker image ECR push
6. EC2 접속
7. [deploy.sh](http://deploy.sh/) 실행
    1. 이미지를 풀 받는다.
    2. 기존 컨테이너의 이름을 COPY한다.
    3. 현재 실행되고 있는 컨테이너를 내린다.
    4. 헬스 체크
        1. 헬스 체크 실패 시 앞선 컨테이너를 내리고 앞에서 복사한 기존 컨테이너를 띄운다.
        2. 다운로드 받은 이미지 및 컨테이너 리소스 삭제
        3. 특정 error code로 종료
    5. 다운로드 받은 이미지 및 컨테이너 리소스 삭제
    6. 성공 코드로 종료

<details><summary><h4> workflows </h4></summary>

```yaml
name: Backend CI/CD Pipeline

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Build & Deploy Backend
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. 태그 생성 (타임스탬프 + Git SHA)
      - name: Create Image Tag
        id: vars
        run: |
          TAG_NAME="v$(date +'%Y%m%d-%H%M%S')-${GITHUB_SHA:~0,7}"
          echo "IMAGE_TAG=${TAG_NAME}" >> $GITHUB_OUTPUT

      # 4. AWS OIDC 인증 (3번 빌드 전에 인증 수행)
      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # 3 & 5. Docker image build & ECR push
      - name: Build and Push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: ${{ secrets.ECR_REPOSITORY_NAME }}
          IMAGE_TAG: ${{ steps.vars.outputs.IMAGE_TAG }}
        run: |
          IMAGE_URI="$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"
          echo "FULL_IMAGE_URI=$IMAGE_URI" >> $GITHUB_ENV
          
          docker build -t $IMAGE_URI .
          docker push $IMAGE_URI

      # 6 & 7. EC2 접속 및 deploy.sh 실행 (인자로 BE, AI 구분)
      - name: Execute Remote Deploy Script via AWS SSM
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "${{ secrets.EC2_INSTANCE_ID }}" \
            --document-name "AWS-RunShellScript" \
            --parameters "commands=[\"bash /home/ubuntu/deploy-common.sh BE $FULL_IMAGE_URI\"]" \
            --query "Command.CommandId" \
            --output text)

          echo "SSM Command Sent. Command ID: $COMMAND_ID"

          # SSM 명령 실행 완료 대기
          aws ssm wait command-executed \
            --command-id "$COMMAND_ID" \
            --instance-id "${{ secrets.EC2_INSTANCE_ID }}"

          # 실행 결과 및 Exit Code 확인
          EXIT_CODE=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" \
            --instance-id "${{ secrets.EC2_INSTANCE_ID }}" \
            --query "ResponseCode" \
            --output text)

          STATUS=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" \
            --instance-id "${{ secrets.EC2_INSTANCE_ID }}" \
            --query "Status" \
            --output text)

          echo "Deployment Status: $STATUS (Exit Code: $EXIT_CODE)"

          if [ "$EXIT_CODE" -ne 0 ]; then
            echo "Remote deployment script failed with exit code $EXIT_CODE"
            exit 1
          fi

```

</details>

### 3.4. AI pipeline

- BE와 구조 동일, 아래 부분만 다름

|  | BE | AI |
| --- | --- | --- |
| 헬스체크 경로 | `/actuator/health` | `/health` |
| 호스트 포트 공개 | O (`80:8080`) | X (`expose`만) |
| 배포 검증 방식 | `docker exec`로 컨테이너 내부에서 curl | 동일 |
| 예상 기동 시간 상한 | 90초 (JVM 콜드스타트) | 30초 (uvicorn) |

### 3.5. 배포 스크립트(BE/AI 공용)

#### Deploy.sh 를 사용하는 이유
- 배포 로직이 GitHub Actions에 얽혀있지 않기 때문에, 배포 방식의 핵심 제어가 EC2 서버 환경에 격리됩니다.
- CI/CD 파이프라인에 장애가 발생했거나, 급하게 EC2 내부에서 특정 이미지를 직접 배포해야 할 때가 있습니다. deploy.sh가 있다면, EC2에 SSH로 접속하거나 로컬에서 ./deploy-common.sh BE <ECR_IMAGE_URI> 단 한 줄만 실행하면 완벽히 동일한 백업/롤백 배포 로직을 수행할 수 있습니다.

#### STEP

1. 파라미터 입력 및 환경 설정
2. Docker 이미지 Pull
3. 기존 컨테이너 백업
4. 신규 컨테이너 구동
5. Health Check 수행
    1. Health Check 실패 시 롤백
    2. 에러 코드 종료
6. 배포 성공 후 리소스 정리
7. 성공 코드로 종료


<details><summary><h4> deploy.sh </h4></summary>

```bash
#!/bin/bash
# 트레이스 출력(set -x) 및 미정의 변수 사용 시 중단(set -u)
set -ux

# 파라미터 수신 ($1: SERVICE_TYPE [BE|AI], $2: ECR_IMAGE_URI)
SERVICE_TYPE="${1:-}"
ECR_IMAGE_URI="${2:-}"

if [ -z "$SERVICE_TYPE" ] || [ -z "$ECR_IMAGE_URI" ]; then
  echo "Error: SERVICE_TYPE(BE|AI)과 ECR_IMAGE_URI 인자가 모두 필요합니다."
  echo "Usage: ./deploy-common.sh [BE|AI] [ECR_IMAGE_URI]"
  exit 1
fi

# 서비스 타입별 설정 분기
if [ "$SERVICE_TYPE" = "BE" ]; then
  CONTAINER_NAME="backend-api"
  PORT=8080
  HEALTH_ENDPOINT="/actuator/health"
  DOCKER_RUN_OPTS="-p ${PORT}:8080 -e SPRING_PROFILES_ACTIVE=prod"
  MAX_RETRIES=12    # 5초 x 12 = 최대 60초 대기
  RETRY_INTERVAL=5
elif [ "$SERVICE_TYPE" = "AI" ]; then
  CONTAINER_NAME="ai-inference-api"
  PORT=8000
  HEALTH_ENDPOINT="/health"
  # AI 특화: GPU 할당 및 Shared Memory 확장
  DOCKER_RUN_OPTS="--gpus all --shm-size=8g -p ${PORT}:8000 -e MODEL_ENV=production"
  MAX_RETRIES=18    # 10초 x 18 = 최대 180초 대기 (모델 로딩 시간 고려)
  RETRY_INTERVAL=10
else
  echo "Error: 지원하지 않는 SERVICE_TYPE입니다. (BE 또는 AI 만 가능)"
  exit 1
fi

BACKUP_CONTAINER_NAME="${CONTAINER_NAME}-backup"

echo "=== [STEP 7] Docker 이미지 Pull ($SERVICE_TYPE) ==="
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin $(echo $ECR_IMAGE_URI | cut -d'/' -f1)
docker pull "$ECR_IMAGE_URI"

echo "=== 기존 실행 중인 컨테이너 백업 ==="
# 이전 백업 잔재 제거
docker rm -f "$BACKUP_CONTAINER_NAME" 2>/dev/null || true

# 현재 실행 중인 컨테이너 백업으로 rename
if [ $(docker ps -a -q -f name="^/${CONTAINER_NAME}$") ]; then
  echo "Existing container found. Renaming to $BACKUP_CONTAINER_NAME..."
  docker stop "$CONTAINER_NAME" 2>/dev/null || true
  docker rename "$CONTAINER_NAME" "$BACKUP_CONTAINER_NAME"
fi

echo "=== 신규 $SERVICE_TYPE 컨테이너 구동 ==="
# Eval 구문으로 동적 DOCKER_RUN_OPTS 바인딩
eval "docker run -d --name \"$CONTAINER_NAME\" $DOCKER_RUN_OPTS \"$ECR_IMAGE_URI\""

echo "=== Health Check 수행 (경로: http://127.0.0.1:${PORT}${HEALTH_ENDPOINT}) ==="
HEALTH_PASSED=false

for ((i=1; i<=MAX_RETRIES; i++)); do
  HTTP_STATUS=$(curl --connect-timeout 3 --max-time 5 -o /dev/null -s -w "%{http_code}" http://127.0.0.1:${PORT}${HEALTH_ENDPOINT} || true)
  
  if [ "$HTTP_STATUS" -eq 200 ]; then
    echo "Health check passed!"
    HEALTH_PASSED=true
    break
  fi
  echo "Waiting for container/model startup... ($i/$MAX_RETRIES)"
  sleep $RETRY_INTERVAL
done

# === Health Check 실패 시 롤백 및 에러 종료 ===
if [ "$HEALTH_PASSED" = false ]; then
  echo "=================================================="
  echo "Error: Health Check Failed! Initiating Rollback..."
  echo "=================================================="

  # 실패한 신규 컨테이너 정지 및 삭제
  docker stop "$CONTAINER_NAME" 2>/dev/null || true
  docker rm "$CONTAINER_NAME" 2>/dev/null || true

  # 기존 백업 컨테이너 원복 및 재구동
  if [ $(docker ps -a -q -f name="^/${BACKUP_CONTAINER_NAME}$") ]; then
    echo "Restoring previous backup container..."
    docker rename "$BACKUP_CONTAINER_NAME" "$CONTAINER_NAME"
    docker start "$CONTAINER_NAME"
    echo "Rollback completed. Restored previous version."
  else
    echo "No backup container available to restore."
  fi

  # 실패한 신규 이미지 제거
  docker rmi "$ECR_IMAGE_URI" 2>/dev/null || true

  echo "Deployment Failed with Exit Code 1."
  exit 1
fi

echo "=== 배포 성공 후 백업 컨테이너 및 찌꺼기 리소스 정리 ==="
docker rm -f "$BACKUP_CONTAINER_NAME" 2>/dev/null || true
docker image prune -f

echo "=== 성공 코드로 종료 ==="
exit 0
```

</details>

- 배포 스크립트를 수행하다 timeout 정책 필요

</details>


<details><summary><h1>4. 배포 검증 및 Rollback 설계</h1></summary>


### 배포 검증

- 도커 컴포즈용 헬스체크는 평소 컨테이너 상태 확인용
    
    ```yaml
    30초마다 확인
    3번 실패하면 unhealthy
    start_period 40초
    ```
    
    배포 성공 확인에서 쓰기에는 다소 느림
    
- CD 스크립트에서는 조금 더 짧은 주기로 확인하는 방향
    
    ```yaml
    docker compose healthcheck:
    운영 중 상태 감시
    
    CD health polling:
    방금 배포한 버전이 정상인지 빠르게 확인
    ```
    

|  | 확인 대상 | 실제로 뭘 검증하는가 | 판정 시간 |
| --- | --- | --- | --- |
| BE `/actuator/health` | Spring Boot Actuator | DataSource(=RDS) 커넥션까지 포함 — DataSourceHealthIndicator가 DB 커넥션 validation을 수행하므로, RDS 연결 실패, 잘못된 DB 설정, 네트워크 접근 실패 같은 기본 연결 문제를 배포 직후 감지할 수 있다. 단, DB 스키마 호환성이나 실제 비즈니스 API 동작까지 보장하지는 않는다. | 최대 90초 (3초 간격 폴링) |
| AI `/health` | 설정 필요 |  |  |

BE의 timeout은 90초로 고정한 값이 아니라, 실측 전 보수적 초기값이다. 배포 후 실제 기동 시간을 측정해 조정할 예정이며, 현재 문서에서는 “최대 90초”를 임시 상한으로 둔다.

### rollback 설계

BE/AI는 배포 전 기존 실행 버전을 백업해두고, 새 버전 배포 후 health check를 수행한다. 새 버전이 정상 응답하면 배포 성공으로 판단하고 백업 버전을 정리한다. 실패하면 새 버전을 내리고 백업해둔 기존 버전을 다시 실행한다.

FE는 S3 Versioning을 사용한다. 배포 후 실제 서비스 화면이 최신 빌드 결과를 바라보는지 확인하고, 실패하면 S3에 저장된 이전 `index.html` 버전을 복원한 뒤 CloudFront 캐시를 다시 갱신한다.

따라서 현재 롤백은 “배포 직전 정상 상태로 되돌리는 구조”를 택한다.

</details>


<details><summary><h1>5. 현재 CD 구조의 한계</h1></summary>

1. 배포 중 순간적인 다운타임이 발생한다.
2. EC2 내부에 존재하는 shell 스크립트에 배포 성공/실패 로직이 위임되어 있다.
3. EC2를 스케일 아웃하여 여러 대의 인스턴스로 확장하기 어렵다.
4. 배포 CD Workflows의 동작을 인프라 담당자가 지속적으로 확인하여야 한다.

</details>