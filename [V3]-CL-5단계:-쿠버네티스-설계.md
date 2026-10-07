# 1. Kubernetes 도입 근거

## 1-1. 상황 가정

V3에서는 조직과 배포 단위가 다음과 같이 변화한다고 가정한다.

| 항목 | V2 (현재) | V3 (가정) |
| --- | --- | --- |
| 조직 | 6명 단일 팀 | 제품 개발 팀 5개 + 인프라 팀 1개 |
| 제품 팀 | — | FE(Next.js)<br>대화(SSE 채팅)<br>추천·AI(추천·임베딩)<br>피팅(VTON 비동기·webhook)<br>커머스(찜·랭킹·가격 알림) |
| 배포 단위 | 4개 (FE·BE·AI·크롤러) | 10개 (예: web, chat-api, member-api, wishlist-api, recommend-api, embed-worker, vton-api, vton-worker, price-alert 배치, crawler) |
| 환경 | 운영 + staging | dev / prod |
| 배포 대상 수 | 7개 | 10 × 2 = **20개** |
| 배포 권한 | 레포별 build-role·deploy-role | 같은 방식이면 레포 10개 × 역할 2개 = 20개 이상 |
| 배포 주기 | 거의 동일 | 팀마다 다름 (예: 웹·대화는 하루 여러 번, 크롤러는 월 몇 회) |

## 1-2. 도입 근거

> **팀과 배포 단위가 늘어나면서 발생하는 반복적인 운영 작업과 설정 불일치를 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입한다.**

팀과 배포 대상이 증가함에 따라 각 팀이 **배포·권한·자원·보안 규칙**을 개별적으로 관리하기 어려워진다. 이에 따라 다음 네 가지를 Kubernetes 도입의 주요 근거로 정의한다.

### 1. 팀 경계를 계정이 아닌 Cluster 표준 단위로 구분

현재 가정을 기준으로 20개의 운영 영역이 존재한다.

AWS에서 가장 강력한 격리 단위는 AWS Account이다. 그러나 모든 운영 영역을 AWS Account로 구분하면 계정 수가 증가하고, 이에 따라 관리해야 하는 IAM, 네트워크 및 배포 설정도 함께 증가한다.

Kubernetes에서는 하나의 Cluster를 Namespace로 논리적으로 분리할 수 있다.

```css
EKS Cluster
  ├─ team-a-dev Namespace
  ├─ team-a-prod Namespace
  ├─ team-b-dev Namespace
  └─ team-b-prod Namespace
```

각 Namespace에는 다음과 같은 정책을 개별적으로 설정할 수 있다.

- RBAC
- ResourceQuota(NS별 자원 설정)
- Secret 정책

다만, 강한 격리가 필요한 경우에는 운영 환경 단위의 AWS Account 분리를 함께 고려한다.

### 2. 20개 배포 대상을 GitOps로 관리

V2에서는 각 Application Repository의 GitHub Actions가 AWS에 직접 배포하는 Push 방식을 사용한다.

V3에서는 배포 대상이 20개로 증가하므로 기존 방식을 그대로 유지할 경우 파이프라인, 배포 스크립트 및 AWS 권한도 함께 증가한다.

Kubernetes에서는 Argo CD를 활용하여 Desired State와 Current State를 지속적으로 비교하고, 그 결과를 EKS에 반영한다.

- Argo CD가 Cluster 배포를 담당하도록 하여 배포 책임을 통일한다.

### 3. 팀의 공통 규칙을 API Server에서 강제

기존에는 팀 내부 규칙을 문서화하고 PR 리뷰를 통해 확인한다.

- 팀과 Repository가 많아질수록 실수할 가능성이 증가한다.
- 리뷰어가 규칙 위반을 놓칠 가능성이 증가한다.

Kubernetes API Server에 `Validating Admission Policy`를 설정하면 API Server가 요청을 적용하기 전에 규칙을 검사할 수 있다. 규칙을 위반한 요청은 배포를 거부한다.

- Deployment 설정이 규칙에 맞는지 검사한다.
- 규칙에 대한 공통 검증 지점을 생성한다.

### 4. 개발 팀의 관리 포인트 감소

개발 팀은 `image`, `port`, `replica`와 같은 Application 설정만 관리하고, 복잡한 Kubernetes YAML은 인프라 팀이 Helm Chart로 미리 구성하여 제공한다.

개발 팀이 Kubernetes의 Deployment, Service, Ingress, RBAC 등과 같은 세부 설정을 직접 관리할 필요가 없도록 다음과 같은 형태로 추상화한다.

```yaml
service:
  name: auth
  image: auth:a13f87c
  port: 8080
  minReplicas: 2
  maxReplicas: 5
```

위와 같은 주요 설정 요소만으로 배포할 수 있도록 Helm Chart를 통해 추상화를 제공한다.

- 제품 팀에서는 `values.yaml`만 작성하도록 구성한다.
- 인프라 팀은 Helm Chart를 구성하고 관리한다.

```bash
공통 Helm Chart
  ├─ templates/deployment.yaml
  ├─ templates/service.yaml
  ├─ templates/ingress.yaml
  ├─ templates/hpa.yaml
  └─ values.yaml
```

```yaml
# templates/deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.service.name }}
spec:
  template:
    spec:
      containers:
        - name: {{ .Values.service.name }}
          image: {{ .Values.service.image }}
          ports:
            - containerPort: {{ .Values.service.port }}
```

개발 팀은 Template 전체를 수정하지 않고 `values.yaml`에 필요한 값만 입력한다.
