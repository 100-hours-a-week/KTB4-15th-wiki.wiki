## 목차

- [1. Kubernetes 도입 근거](#1-kubernetes-도입-근거)
  - [1-1. 상황 가정](#1-1-상황-가정)
  - [1-2. 도입 근거](#1-2-도입-근거)
  - [1-3. 결론](#1-3-결론)

- [2. K8s 도구 결정](#2-k8s-도구-결정)
  - [2-1. kubeadm VS Amazon EKS](#2-1-kubeadm-vs-amazon-eks)
  - [2-2. Amazon EKS 도입 근거](#2-2-amazon-eks-도입-근거)
  - [2-3. 최종 결정](#2-3-최종-결정)

- [3. K8s Architecture 설계](#3-k8s-architecture-설계)
  - [3-1. 워크로드 분리](#3-1-워크로드-분리)
  - [3-2. 환경·클러스터 경계](#3-2-환경클러스터-경계)
  - [3-3. 요청 흐름 및 라우팅](#3-3-요청-흐름-및-라우팅)
  - [3-4. 워크로드별 K8s 리소스 모델](#3-4-워크로드별-k8s-리소스-모델)
  - [3-5. 트래픽 및 가용성 요구사항](#3-5-트래픽-및-가용성-요구사항)
  - [3-6. 워크로드 실행 표준](#3-6-워크로드-실행-표준)
  - [3-7. Node 및 Scheduling](#3-7-node-및-scheduling)
  - [3-8. 권한 및 Secret](#3-8-권한-및-secret)

- [4. K8s 배포 전략](#4-k8s-배포-전략)
  - [4-1. 기존 CI/CD와 GitOps 책임 분리](#4-1-기존-cicd와-gitops-책임-분리)
  - [4-2. GitOps 저장소 및 환경 구성](#4-2-gitops-저장소-및-환경-구성)


## 1. Kubernetes 도입 근거

### 1-1. 상황 가정

> 본 설계는 **실제 애플리케이션을 마이크로서비스로 재개발하지 않는다.** 현재 FE·BE·AI·Crawler 리포지토리와 실행 이미지를 유지하면서, 동일 이미지를 역할별로 실행하고 ALB 경로 및 Kubernetes Service를 통해 논리적 워크로드를 분리한다.
> 

V3에서는 코드와 리포지토리 구조는 유지하되, 인프라의 배포·확장·권한·장애 경계를 다음과 같이 세분화한다고 가정한다.

| 항목 | V2 (현재) | V3 (설계) |
| --- | --- | --- |
| 조직·운영 경계 | 6명 단일 팀 | 현재 팀 구조는 유지하되, Web·Identity·Commerce·Chat·Fitting의 도메인별 운영 책임을 가정 |
| Application Repository | FE·BE·AI·Crawler | **기존 FE·BE·AI·Crawler 리포지토리 유지** |
| 이미지 | FE·BE·AI·Crawler 이미지 | 기존 이미지를 재사용하고, 환경변수와 실행 명령으로 워크로드 역할 구분 |
| Kubernetes 워크로드 | 사용하지 않음 | 10개 논리 워크로드 |
| 환경 | 운영 + staging | **dev EKS Cluster / prod EKS Cluster 분리** |
| Namespace | 사용하지 않음 | 각 Cluster에 도메인 Namespace 5개와 플랫폼 Namespace 구성 |
| 배포 대상 | FE·BE·AI·Crawler 중심 | 10개 워크로드 × 2개 환경 = **20개 배포 대상** |
| CI/CD 책임 | GitHub Actions가 이미지 생성과 AWS 배포를 함께 수행 | GitHub Actions는 테스트·이미지 생성·ECR Push, Argo CD는 EKS 배포 담당 |
| AWS 권한 | Repository별 build-role·deploy-role | CI는 ECR Push 권한만 사용하고, 실행 중 AWS 권한은 워크로드별 ServiceAccount와 EKS Pod Identity로 분리 |
| 확장 기준 | ECS Service의 CPU·메모리 중심 | API는 CPU·RPS·SSE 연결 수, Worker는 SQS backlog, CronJob은 일정 기준으로 독립 관리 |

### 1-2. 도입 근거

> **코드를 실제 마이크로서비스로 재개발하지 않더라도, 논리적 워크로드와 환경이 증가하면서 발생하는 반복적인 배포·권한·자원·보안 설정을 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입한다.**
> 

V3에서는 Repository 수가 크게 증가하지 않지만, 하나의 이미지를 여러 실행 역할로 배포하면서 관리해야 할 워크로드가 10개, dev/prod를 합하면 20개로 증가한다. 기존 ECS 배포 방식을 워크로드마다 개별 구성하면 배포 설정, IAM 권한, Auto Scaling, Health Check와 네트워크 정책이 반복된다.

이에 따라 다음 네 가지를 Kubernetes 도입의 주요 근거로 정의한다.

#### 1. 환경과 워크로드의 운영을 표준화

V3에서는 기존 FE·BE·AI·Crawler 실행 단위를 여러 논리적 워크로드로 구분하고, 이를 dev와 prod 환경에서 운영한다고 가정한다. 이에 따라 환경과 워크로드별로 배포 권한, 자원 사용량, 네트워크 통신 및 설정을 구분할 수 있는 공통 관리 기준이 필요하다.

기존 ECS 구조에서도 Service와 IAM Role을 개별적으로 구성하여 경계를 만들 수 있다. 그러나 워크로드와 환경이 증가하면 각 서비스마다 권한, Auto Scaling, 네트워크 및 배포 설정을 별도로 관리해야 하므로 설정이 반복되고 서비스별 기준이 달라질 가능성이 커진다.

Kubernetes에서는 Cluster, Namespace, Label, ServiceAccount와 같은 표준 리소스를 사용하여 환경과 워크로드의 운영 경계를 표현할 수 있다. 또한 이러한 경계에 RBAC, ResourceQuota, NetworkPolicy 등의 정책을 연결할 수 있으므로, 워크로드마다 서로 다른 방식으로 설정하지 않고 공통된 형식으로 관리할 수 있다.

이를 통해 다음과 같은 운영 요구사항을 일관된 Kubernetes 리소스로 표현할 수 있다.

- 개발 환경의 변경이 운영 환경에 미치는 영향을 제한한다.
- 특정 워크로드의 과도한 자원 사용이 다른 워크로드에 미치는 영향을 제한한다.
- 워크로드 사이에 필요한 통신만 허용한다.
- 사용자와 CI/CD의 배포 가능 범위를 구분한다.
- 애플리케이션이 필요한 설정과 Secret에만 접근하도록 제한한다.

### 2. 20개 배포 대상을 GitOps로 일관되게 관리

V2에서는 각 Application Repository의 GitHub Actions가 테스트·이미지 생성뿐 아니라 AWS 배포까지 직접 수행한다.

V3에서는 Repository는 그대로 유지되지만, 동일 이미지를 역할과 환경에 따라 여러 Deployment로 운영하므로 배포 대상은 20개로 증가한다. GitHub Actions가 모든 Kubernetes 배포까지 직접 수행하면 Repository마다 Cluster 접근 권한과 배포 스크립트가 반복되고, 실제 Cluster 상태와 Git의 선언 상태가 달라질 수 있다.

따라서 책임을 다음과 같이 분리한다.

```
Application Repository
→ GitHub Actions
→ Test·Build·ECR Push
→ GitOps Repository의 image digest 갱신

GitOps Repository
→ Argo CD
→ Desired State와 Current State 비교
→ dev/prod EKS Cluster 반영
```

- GitHub Actions는 애플리케이션 CI와 이미지 공급을 담당한다.
- Argo CD는 GitOps Repository에 선언된 Kubernetes 상태를 각 EKS Cluster에 반영한다.
- dev에서 검증한 이미지 digest를 prod 설정으로 승격하여 동일한 산출물이 배포되도록 한다.
- Git 변경 이력으로 누가 어떤 워크로드 설정을 변경했는지 추적하고, Git의 이전 상태로 복구할 수 있도록 한다.

### 3. 공통 실행·보안 규칙을 Kubernetes API Server에서 강제

워크로드가 20개로 증가하면 replica, resource request·limit, Probe, 허용 Registry, 보안 설정 등의 규칙을 문서와 PR 리뷰만으로 일관되게 유지하기 어렵다.

Kubernetes API Server의 `ValidatingAdmissionPolicy`를 사용하면 리소스가 Cluster에 저장되기 전에 공통 규칙을 검사하고, 기준을 충족하지 못하는 배포를 거부할 수 있다.

다음과 같은 항목들을 검증 할 수 있다.

- 모든 장기 실행 Deployment에 `resources.requests`와 `resources.limits`가 존재하는지 검사한다.
- 온라인 API에 `readinessProbe`와 `livenessProbe`가 존재하는지 검사한다.
- 컨테이너가 승인된 ECR Registry의 digest 기반 이미지만 사용하는지 검사한다.
- 필수 label이 존재하는지 검사한다.
- prod에서 임의의 `latest` Tag와 수동으로 생성한 비표준 리소스를 차단한다.

이를 통해 동일한 BE·AI 이미지를 여러 역할로 배포하더라도 각 워크로드가 공통 실행 기준을 지키도록 강제한다.

### 4. 개발 팀의 관리 포인트 감소

개발 팀은 애플리케이션 이미지와 실행 역할, 포트, replica 범위 등 서비스 동작에 필요한 값만 관리한다. Deployment, Service, Ingress, HPA, PDB, ServiceAccount와 같은 반복적인 Kubernetes 리소스는 인프라 팀이 공통 Helm Chart로 제공한다.

```yaml
service:
  name: chat-api
  image:
    repository: <account-id>.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-be
    digest: sha256:a13f87c...
  runtimeRole: chat-api
  port: 8080

replica:
  min: 2
  max: 10

autoscaling:
  metrics:
    - cpu
    - rps

routing:
  paths:
    - /api/v1/chat-rooms
```

제품 팀은 공통 Template 전체를 수정하지 않고, GitOps Repository의 환경별 `values.yaml`에서 필요한 값만 변경한다.

```
공통 Helm Chart
├─ templates/deployment.yaml
├─ templates/service.yaml
├─ templates/ingress.yaml
├─ templates/hpa.yaml
├─ templates/pdb.yaml
├─ templates/serviceaccount.yaml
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
    metadata:
      labels:
        app: {{ .Values.service.name }}
        runtime-role: {{ .Values.service.runtimeRole }}
    spec:
      serviceAccountName: {{ .Values.service.name }}
      containers:
        - name: {{ .Values.service.name }}
          image: "{{ .Values.service.image.repository }}@{{ .Values.service.image.digest }}"
          env:
            - name: LOOKDDAK_RUNTIME_ROLE
              value: {{ .Values.service.runtimeRole | quote }}
          ports:
            - containerPort: {{ .Values.service.port }}
```

이 구조를 통해 다음 항목을 공통화한다.

- Deployment·Service·Ingress의 기본 구조
- 최소 replica와 HPA 설정 형식
- Resource request·limit 입력 형식
- Probe와 PDB 기본 정책
- ServiceAccount와 Pod Identity 연결 방식
- 공통 Label, Log, Metric 수집 규칙

개발 팀은 애플리케이션 동작에 필요한 값에 집중하고, 인프라 팀은 공통 Chart와 Cluster 정책을 통해 전체 워크로드의 운영 기준을 일관되게 관리한다.

Helm Charts

Helm Values Files

## 1-3. 결론

V3에서 Kubernetes를 도입하는 이유는 실제 MSA 전환 자체가 아니다. 현재 FE·BE·AI·Crawler 코드와 이미지를 유지하더라도, 이를 10개의 논리적 워크로드와 dev/prod 환경으로 분리하면 관리해야 할 배포 대상과 정책이 증가한다.

Kubernetes는 다음 항목을 공통 플랫폼으로 제공한다.

1. dev/prod Cluster와 도메인 Namespace를 통한 환경·운영 경계 정의
2. Argo CD를 통한 20개 배포 대상의 선언적 상태 관리
3. Admission Policy를 통한 공통 실행·보안 규칙 강제
4. Helm Chart를 통한 반복 설정의 추상화와 개발 팀의 관리 포인트 감소

따라서 V3의 Kubernetes 도입 목적은 다음과 같이 정리한다.

> **현재 애플리케이션 구조를 즉시 MSA로 재개발하지 않고도, 역할별로 증가한 워크로드의 배포·확장·권한·보안 정책을 표준화하고 향후 실제 서비스 분리에 대비할 수 있는 공통 운영 기반을 구축한다.**
> 

## 2. K8s 도구 결정

### 2-1. kubeadm VS Amazon EKS

kubeadm과 Amazon EKS의 핵심 차이는 **Kubernetes Control Plane의 구축·고가용성·장애 복구·업그레이드를 누가 책임지는가**이다.

#### i. 관리 범위 비교

| 비교 항목 | kubeadm | Amazon EKS |
| --- | --- | --- |
| Control Plane 구축 | 사용자가 직접 구축 | AWS가 구축·관리 |
| API Server·etcd 고가용성 | 사용자가 직접 구성 | AWS가 Multi-AZ로 구성 |
| Control Plane Load Balancer | 사용자가 직접 구성 | AWS가 관리형 Endpoint 제공 |
| 장애 감지·인스턴스 교체 | 사용자가 직접 처리 | AWS가 자동 감지·교체 |
| etcd 백업·복구 | 사용자 책임 | AWS 관리 영역 |
| Kubernetes 버전 업그레이드 | 구성요소별로 직접 수행 | EKS API를 통해 관리형 업그레이드 |
| Worker Node | 사용자 책임 | MNG·Karpenter·Auto Mode 중 선택 |
| AWS IAM 연동 | 별도 OIDC·IAM 연동 구성 필요 | EKS Pod Identity·IRSA(IAM Roles for ServiceAccount) 지원 |
| AWS LB·스토리지 연동 | Controller·CSI Driver 직접 구성 | EKS Add-on 또는 Auto Mode로 관리 가능 |
| Control Plane 설정 자유도 | 높음 | AWS가 허용하는 범위로 제한 |

```
Amazon EKS 기본 사용
├─ Control Plane: AWS 관리
└─ Worker Node·Application: 사용자 관리

Amazon EKS + EKS Auto Mode
├─ Control Plane: AWS 관리
├─ Worker Node 수명주기: AWS 관리
└─ Application·Pod 설정: 사용자 관리
```

#### ii. kubeadm

`kubeadm`은 Kubernetes Cluster를 생성하는 도구이며, Control Plane을 대신 운영해 주는 관리형 서비스가 아니다.

**장점**

- API Server, Scheduler, Controller Manager, etcd를 직접 구성할 수 있다.
- Kubernetes 인증서, Admission 설정, CNI 등 Control Plane 수준의 제어 범위가 넓다.
- On-premise, Multi-cloud 등 특정 Cloud에 종속되지 않는 구성이 가능하다.
- EKS Cluster 이용료가 발생하지 않는다.

**단점**

- etcd 백업·복구와 데이터 정합성에 대한 책임을 직접 부담한다.
- Kubernetes 인증서 갱신과 버전 업그레이드를 직접 수행해야 한다.
- Control Plane과 Node 장애를 감지하고 교체하는 자동화가 필요하다.
- AWS Load Balancer, EBS, VPC CNI, IAM 등 AWS 연동 기능을 별도로 구성해야 한다.
- dev와 prod에 Cluster를 각각 구성하면 Control Plane 운영 대상도 환경별로 증가한다.

kubeadm 자체에는 Cluster 이용료가 없지만, 고가용성 구성을 위한 Control Plane EC2, Load Balancer, 스토리지와 운영 인력 비용은 별도로 발생한다. 따라서 kubeadm이 반드시 EKS보다 저렴하다고 볼 수는 없다.

#### iii. Amazon EKS

Amazon EKS는 AWS가 Kubernetes Control Plane을 관리하는 서비스이다.

EKS는 Cluster별로 최소 2개의 API Server와 3개의 etcd 인스턴스를 3개 가용 영역에 분산한다. 비정상 Control Plane 인스턴스를 감지하면 필요한 경우 다른 가용 영역에서 교체한다.

https://docs.aws.amazon.com/eks/latest/userguide/eks-architecture.html

https://docs.aws.amazon.com/eks/latest/best-practices/control-plane.html

**장점**

- Control Plane의 고가용성 구성을 직접 설계하지 않아도 된다.
- API Server·etcd 장애 감지와 인스턴스 교체를 AWS가 담당한다.
- Control Plane Load Balancer와 Kubernetes API Endpoint가 기본 제공된다.
- EKS Pod Identity를 통해 Pod별 AWS IAM 권한을 관리할 수 있다.
- ECR, ALB, EBS, Secrets Manager, CloudWatch 등 현재 사용 중인 AWS 서비스와 연동하기 쉽다.
- EKS Auto Mode를 사용하면 Node 공급·패치·교체와 주요 Add-on 관리까지 AWS에 위임할 수 있다.

**단점**

- Cluster별 EKS Control Plane 이용료가 발생한다.
- EKS Pod Identity, ALB, EBS 등 AWS 전용 연동을 사용할수록 AWS 종속성이 증가한다.
- Control Plane 내부 구성요소를 직접 수정할 수 없다.
- AWS가 관리하는 Control Plane 내부 인스턴스에 직접 접근할 수 없다.

### 2-2. Amazon EKS 도입 근거

#### 1. Cluster 운영보다 플랫폼 표준화에 집중한다.

V3에서 Kubernetes를 도입하는 주목적은 10개 논리적 워크로드와 dev/prod 환경에서 반복되는 설정을 표준화하는 것이다.

```
인프라 팀
├─ 공통 Helm Chart 관리
├─ Argo CD와 GitOps 배포 체계 구성
├─ Validating Admission Policy(cluster 등록 전 배포 검사) 구성
├─ Namespace·RBAC·NetworkPolicy 관리
├─ ResourceQuota와 기본 Resource 정책 관리
├─ HPA·PDB·Probe 표준 관리
├─ Secret과 Pod Identity 관리
└─ 관측·장애 대응 체계 구성
```

kubeadm을 선택하면 여기에 다음 운영 업무가 추가된다.

```
추가 Cluster 운영 업무
├─ Control Plane EC2 관리
├─ API Server Load Balancer 관리
├─ etcd 백업·복구
├─ 인증서 갱신
├─ Control Plane 장애 대응
├─ Kubernetes 구성요소별 업그레이드
└─ AWS 연동 Controller 관리
```

이는 “반복적인 운영 업무를 줄이고 공통 플랫폼을 만들기 위해 Kubernetes를 도입한다”는 V3의 목적과 모순되는 부분이 생긴다. EKS를 사용하면 Control Plane 운영을 AWS에 위임하고, 인프라 팀은 애플리케이션 팀이 실제로 사용할 배포·보안·관측 표준에 집중할 수 있다.

> 따라서 EKS의 핵심 가치는 Kubernetes 설치 편의성이 아니라, 제한된 인프라 인력을 Control Plane 유지보수 대신 서비스 운영 표준화에 투입할 수 있다.
> 

#### 2. Cluster의 고가용성과 장애 복구를 직접 구현할 필요가 없다

V3에서는 dev와 prod를 별도 Cluster로 운영한다.

kubeadm으로 두 Cluster를 모두 고가용성으로 구성하면 각 Cluster마다 Control Plane Node, etcd, Load Balancer와 백업·복구 체계가 필요하다.

```
kubeadm 기준

dev Cluster
├─ Control Plane Node 최소 3개
└─ Control Plane Load Balancer

prod Cluster
├─ Control Plane Node 최소 3개
└─ Control Plane Load Balancer
```

EKS는 Cluster 모두 동일한 관리형 Control Plane 구조를 제공한다. 이에 따라 인프라 팀이 환경마다 다음 항목을 별도로 설계하지 않아도 된다.

- API Server 이중화
- Control Plane Load Balancing
- Control Plane 장애 감지와 교체
- Control Plane 인스턴스 보안 패치

현재 팀은 Control Plane을 특별하게 수정해야 하는 요구사항이 없으므로, kubeadm의 높은 자유도보다 EKS의 관리형 고가용성이 더 실질적인 이점이 될 수 있다.

#### 3. 기존 AWS 서비스와 연동하고 보안 정책을 구성하기 용이하다

현재 ALB, ECR, RDS, S3, SQS와 같은 AWS 서비스를 중심으로 V2가 운영중이다. 따라서 Kubernetes를 도입할 때에도 기존 AWS 서비스와의 연결을 안정적으로 유지하고, 워크로드별 접근 권한과 보안 정책을 일관되게 관리할 수 있어야 한다.

Amazon EKS는 Kubernetes 리소스와 AWS 서비스를 연결할 수 있는 관리형 기능과 공식 연동 방식을 제공한다.

| Kubernetes 영역 | 연동 가능한 AWS 기능 |
| --- | --- |
| 외부 트래픽 진입 | ALB·NLB |
| 컨테이너 이미지 | ECR |
| Pod의 AWS 접근 권한 | IAM Role·**EKS Pod Identity** |
| Secret 관리 | AWS Secrets Manager |
| 영구 스토리지 | EBS |
| 비동기 작업 | SQS |
| 로그·Metric·감사 | CloudWatch·CloudTrail |
| 사용자 Cluster 접근 | AWS IAM·EKS Access Entry·Kubernetes RBAC |

이를 통해 향후 보안 설계에서 다음과 같은 정책을 구성할 수 있다.

- Pod에 장기 Access Key를 저장하지 않고 임시 IAM 자격증명을 사용한다.
- 워크로드가 필요한 AWS 리소스에만 접근하도록 최소 권한을 적용한다.
- 사용자와 CI/CD의 Cluster 접근 권한을 AWS IAM과 Kubernetes RBAC으로 구분한다.
- Secret을 Git이나 컨테이너 이미지에 저장하지 않고 외부 Secret 저장소에서 전달한다.

kubeadm으로 구축한 Kubernetes에서도 AWS Controller, CSI Driver, OIDC Provider 등을 직접 구성하면 동일한 연동이 가능하다. 하지만 각 구성요소의 설치, IAM 권한, 인증서, 버전 호환성과 업그레이드를 사용자가 관리해야 한다.

반면 **EKS는 AWS IAM과 Kubernetes를 연결하는 공식 기능과 관리형 연동 방식을 제공하므로, 현재와 같이 AWS 서비스를 중심으로 구성된 환경에서 보안 설정과 운영 책임을 단순화**할 수 있다.

### 2-3. 최종 결정

| 판단 기준 | 현재 프로젝트 상황 | 선택 |
| --- | --- | --- |
| Cloud 환경 | AWS 중심 | EKS 적합 |
| Control Plane 커스터마이징 | 특별한 요구 없음 | kubeadm 필요성 낮음 |
| 인프라 인력 | 제한적 | 관리형 서비스 필요 |
| 환경 | dev/prod Cluster 운영 | Control Plane 반복 운영 최소화 필요 |
| AWS 권한 | 워크로드별 S3·SQS·Secret 접근 | EKS Pod Identity 적합 |
| 운영 목표 | Helm·GitOps·보안·관측 표준화 | EKS 적합 |
| Multi-cloud 요구 | 현재 없음 | AWS 종속성 수용 가능 |

따라서 V3에서는 kubeadm 대신 Amazon EKS를 선택한다.

> **현재 프로젝트의 핵심 과제는 10개 논리적 워크로드의 배포·권한·자원·보안 정책을 표준화하는 것이다. Amazon EKS를 사용하여 Control Plane 운영을 AWS에 위임하고, 인프라 팀은 Helm·GitOps·Admission Policy·Pod Identity·관측 체계와 같은 애플리케이션 운영 표준에 집중한다.**
> 

## 3. K8s architecture 설계

| ECS | EKS/Kubernetes | 역할 |
| --- | --- | --- |
| ECS Cluster | EKS Cluster | 워크로드가 실행되는 전체 환경 |
| ECS Service | Deployment + Service | 실행 개수 유지 + 네트워크 접근점 |
| Task Definition | Pod Template | 이미지, CPU, 메모리, 환경변수 정의 |
| ECS Task | Pod | 실제 실행 단위 |
| Container | Container | 애플리케이션 프로세스 |
| Target Group | Service와 ALB 대상 설정 | 트래픽 전달 대상 |
| Service Auto Scaling | HPA | 실행 단위 수 조절 |
| Capacity Provider | Auto Mode/Karpenter/Node Group | 컴퓨트 용량 공급 |


> 본 설계는 **실제 애플리케이션을 마이크로서비스로 재개발하지 않는다**. 현재 FE·BE·AI 리포지토리와 실행 이미지를 유지하면서, 애플리케이션의 기능을 논리적 서비스 단위로 분류한다. EKS에서는 각 논리적 서비스를 별도의 Deployment, Service 및 운영 정책으로 구성하여 향후 실제 MSA 전환을 수용할 수 있는 인프라를 설계한다.
> 

<img width="2048" height="700" alt="image" src="https://github.com/user-attachments/assets/0e4e531c-53e8-4e8a-9bc0-9eddc4ab04b2" />


### 3-1. 워크로드 분리

| 계층 | 논리적 워크로드 | 포함 기능 | 외부 경로 |
| --- | --- | --- | --- |
| FE | `web-bff` | 전체 Next.js UI, SSR, 인증 BFF | `/*`, `/bff/*` |
| BE | `identity-api` | 인증, 회원, 프로필, 전신 이미지 검증 | `/api/v1/auth/*`, `/api/v1/members/*`, `/api/v1/full-body-image/*` |
| BE | `chat-api` | 채팅방, 메시지, 추천 결과, 채팅 SSE | `/api/v1/chat-rooms/*` |
| BE | `commerce-api` | 상품, 랭킹, 찜, 가격 동기화 | `/api/v1/products/*`, `/api/v1/wishlists/*` |
| BE | `fitting-api` | 피팅 후보, 피팅 작업, 결과, 피팅 알림 | `/api/v1/fitting-*`, `/api/v1/notifications/*` |
| BE | `fitting-worker` | Outbox 발행, SQS 결과 소비 | 외부 경로 없음 |
| AI | `chat-ai` | 상품 추천 및 채팅 생성 | 외부 노출 없음 |
| AI | `vton-ai` | 가상 피팅 생성 | 외부 노출 없음 |
| AI | `body-image-validator` | 전신 사진 검증, 사람·자세 검출, 배경 제거 |  |
| Crawler | `price-crawler` | 주기적 크롤러 작업으로 인한 상품 가격 갱신 |  |

#### 워크로드 분리 기준

현재 FE·BE·AI·Crawler 리포지토리와 이미지는 유지하되, 다음 운영 특성이 명확하게 다른 경우에만 별도 Kubernetes 워크로드로 분리한다.

1. 실행을 시작시키는 조건이 다른가
    - HTTP 요청
    - SSE·Streaming 연결
    - SQS 메시지
    - Webhook
    - 정기 실행 일정
    
2. **확장 여부를 판단하는 지표가 다른가**
    - 일반 API: RPS, CPU, 응답시간
    - SSE API: 활성 연결 수, RPS
    - AI Streaming: 동시 생성 수, 처리시간
    - Queue Worker: SQS backlog, 가장 오래된 메시지의 대기시간
    - 이미지 처리: 동시 검증 수, CPU·메모리·GPU 사용량
    - CronJob: Pod 수 확장이 아니라 실행 일정과 작업 완료시간
    
3. **장애가 발생했을 때 다른 기능과 분리할 필요가 있는가**
    - AI 생성 지연이 일반 API 응답에 영향을 주지 않아야 한다.
    - Queue 적체가 사용자 요청 처리에 영향을 주지 않아야 한다.
    - 이미지 처리의 높은 CPU·메모리 사용량이 인증·회원 API에 영향을 주지 않아야 한다.
    
4. **배포·종료·재시도 방식이 다른가**
    - API는 무중단 Rolling Update가 필요하다.
    - SSE는 연결 종료와 Drain을 고려해야 한다.
    - Worker는 처리 중인 메시지를 완료하거나 Visibility Timeout을 고려해야 한다.
    - CronJob은 중복 실행 방지와 실패 작업 재실행 정책이 필요하다.
    
5. **현재 코드의 결합도가 분리를 허용하는가**
    - 서로 같은 Service·Repository·Transaction을 강하게 공유하는 기능은 하나로 묶는다.
    - 분리했을 때 새로운 동기 API 호출이나 데이터 복제가 필요한 경우에는 현재 단계에서 분리하지 않는다.

#### i. FE — 하나로 유지

> “채팅·피팅·찜 화면에서 **무거운 작업을 FE 서버가 수행하지 않고, 브라우저가 각 BE API를 호출**하는 구조이므로 **FE를 기능별로 나눠도 서버 부하나 장애를 유의미하게 분리하기 어렵다”**
> 

```
사용자
  │
  │ 화면 요청
  ▼
web Deployment
├─ Pod 1: 전체 Next.js
├─ Pod 2: 전체 Next.js
└─ Pod 3: 전체 Next.js
        │
        ├─ 회원 요청 → identity-api
        ├─ 채팅 요청 → chat-api
        ├─ 상품 요청 → commerce-api
        └─ 피팅 요청 → fitting-api
```

근거는 다음과 같다.

1. **모든 FE 기능이 하나의 Next.js 런타임으로 빌드**된다.
    
    ```tsx
    output: "standalone"
    ```
    
    - standalone 서버 하나로 실행되는 구조
    - 기능 폴더가 나뉜 것은 코드 구조상의 모듈화이지 배포 단위 분리가 아님
    
2. **무거운 기능별 처리는 FE가 아니라 BE·AI에서 수행한다**
    - FE 관점에서 채팅, 피팅, 찜은 모두 비슷한 작업
        
        https://github.com/100-hours-a-week/KTB4-15th-FE/blob/develop/src/features/fitting/api/fitting-job.ts
        
        *무거운 이미지 생성은 AI와 worker가 담당
        
    - 채팅 SSE는 `chat-api`, 가상 피팅 생성은 `vton-ai`, 비동기 처리는 `fitting-worker`가 담당

1. **기능별로 FE 서버를 독립 확장해야 할 지표가 없다**
    
    차이는 다 BE, AI 계층에 존재한다.
    

#### ii. BE ① `identity-api`

```
/api/v1/auth/*             → identity-api
/api/v1/members/*          → identity-api
/api/v1/full-body-image/*  → identity-api
```

```
identity-api
├─ 회원가입·로그인
├─ 토큰 갱신·로그아웃
├─ 회원 정보
├─ 신체·스타일 프로필
└─ 전신 이미지 검증
```

1. **Auth가 Member와 Profile을 직접 사용**
    - 회원가입은 Member를 생성하고, 로그인 결과를 만들 때 Profile 완료 여부를 조회
2. **전신 이미지 검증 결과가 프로필 생성에 직접 사용됨**
    
    `MemberProfileService`는 `FullBodyImageValidationRepository`를 직접 조회하고 검증 결과를 프로필 생성·수정 과정에서 사용한다.
    
    따라서 이미지 검증을 fitting 쪽에 넣는 것보다 현재는 사용자 프로필 수명주기에 포함하는 편이 자연스럽다.
    
    https://github.com/100-hours-a-week/KTB4-15th-BE/blob/develop/src/main/java/com/ktb/lookddak/domain/member/service/MemberProfileService.java
    
    https://github.com/100-hours-a-week/KTB4-15th-BE/blob/develop/src/main/java/com/ktb/lookddak/domain/image/service/FullBodyImageValidationService.java
    

#### iii. BE ② `chat-api`

```
/api/v1/chat-rooms/* → chat-api
```

1. **트래픽 형태가 다른 API와 다르다.**
    - 채팅은 일반적인 짧은 HTTP 요청 외에도 장시간 유지되는 SSE 연결을 사용
        - 요청이 오래 유지됨
        - 동시 연결 수가 중요함
        - ALB idle timeout 고려 필요
        - CPU 이외에 활성 연결 수가 용량 근거가 됨
        
        https://github.com/100-hours-a-week/KTB4-15th-BE/blob/develop/src/main/java/com/ktb/lookddak/domain/chat/controller/ChatController.java
        
    
    *부하 특성이 다르므로 별도 Deployment로 분리하여 HPA와 리소스 값을 다르게 지정할 근거가 된다(다른 지표 및 replica 수 적용)
    

#### iv. BE ③ `commerce-api`

```
/api/v1/products/*   → commerce-api
/api/v1/wishlists/*  → commerce-api
```

```
인터넷 ALB
├─ /api/v1/products/*
└─ /api/v1/wishlists/*

클러스터 내부 DNS
└─ http://commerce-api/api/v1/internal/products
```

*상품, 상품 랭킹, 구매 링크 클릭, 찜, 내부 가격 동기화 API 등

1. **상품과 찜의 양방향 의존 관계**
    
    `WishlistService`는 Product를 조회하여 찜을 만들고, `ProductService`는 Wishlist 데이터를 사용해 찜 랭킹을 계산한다.
    
    따라서 Product와 Wishlist를 서로 다른 논리 서비스로 나누면 현재 코드에서는 서비스 간 동기 호출 또는 데이터 복제가 필요하다.
    
    https://github.com/100-hours-a-week/KTB4-15th-BE/blob/develop/src/main/java/com/ktb/lookddak/domain/wishlist/service/WishlistService.java
    
    https://github.com/100-hours-a-week/KTB4-15th-BE/blob/develop/src/main/java/com/ktb/lookddak/domain/product/service/ProductService.java
    
2. **랭킹은 상품 클릭 수와 찜 데이터를 조회한 결과**
    
    *별도의 랭킹 저장소나 독립적인 파이프라인이 없음(Redis 도입할 확률이 높으나, 어떻게 활용될지 아직 모름)
    

#### v. BE ④ `fitting-api`

```
/api/v1/fitting-candidates/* → fitting-api
/api/v1/fitting-jobs/*       → fitting-api
/api/v1/fitting-results/*    → fitting-api
/api/v1/notifications/*      → fitting-api
```

1. **독립적인 비동기 작업 수명주기**
    
    가상 피팅은 단순한 HTTP 요청·응답이 아니라 다음 과정으로 구성
    
    ```
    피팅 요청 생성
    → DB와 Outbox 기록
    → SQS 요청 발행
    → AI 처리
    → SQS 결과 수신
    → 결과 DB 저장
    → 사용자 알림
    ```
    
    회원·상품 API와 장애 형태 및 확장 기준이 다르므로 별도 워크로드 근거
    

1. **현재 알림은 fitting만 존재**
    
    *추후 알림이 추가된다면 알림 서버 분리 고려
    

#### vi. BE ⑤ `fitting-worker`

```
fitting-worker Deployment
├─ Outbox 조회
├─ SQS 요청 발행
├─ SQS 결과 소비
├─ 결과 DB 반영
└─ 재시도 처리
```

외부 API를 받지 않고 다음 작업만 수행한다.

***API와 Worker를 나누는 근거**

API는 HTTP 요청량에 따라 확장하지만, Worker는 **SQS backlog와 작업 처리시간**에 따라 확장해야 한다.

같은 Deployment로 두면,

- API 요청이 증가해 Pod가 늘어날 때 SQS Consumer도 같이 증가
- SQS backlog 때문에 Pod를 늘리면 불필요한 HTTP 서버도 같이 증가
- Worker 장애가 사용자 API 자원에 영향을 줌

```
fitting-api Deployment
├─ FITTING_OUTBOX_ENABLED=false
└─ FITTING_RESULT_CONSUMER_ENABLED=false

fitting-worker Deployment
├─ FITTING_OUTBOX_ENABLED=true
└─ FITTING_RESULT_CONSUMER_ENABLED=true
```

```yaml
사용자
  ↓ POST /fitting-jobs
  
Spring fitting-api
  ↓ 작업·Outbox DB 저장
  
Spring fitting-worker
  ↓ 요청 SQS 발행
  
vton-orchestrator
  ↓ 외부 VTON API 호출
  
Runware GPU 추론
  ↓ Webhook
  
vton-orchestrator
  ↓ 결과 SQS 발행
  
Spring fitting-worker
  ↓ BE DB 결과 반영
  
fitting-api
  ↓ 조회 또는 SSE
사용자
```

#### vii. AI 서비스 — chat & fitting & body image validation으로 분리

| 워크로드 | 역할 | 처리 방식 | 확장 기준 |
| --- | --- | --- | --- |
| `chat-ai` | 채팅, 상품 검색·추천, LLM 스트리밍 | 내부 HTTP streaming | 동시 채팅 생성 수 |
| `vton-orchestrator` | 피팅 Queue 소비, 외부 VTON 요청, Webhook, 후처리, 결과 발행 | SQS + Webhook | Queue backlog, 처리시간 |
| `body-image-validator` | 전신 사진 검증, 사람·자세 검출, 배경 제거 | 내부 HTTP | 동시 이미지 검증 수 |
1. **Chat VS Fitting 두 서비스의 경계가 명확하다.**
    
    
    | 항목 | chat-ai | fitting-ai |
    | --- | --- | --- |
    | 처리 형태 | 스트리밍·대화형 | 비동기 장시간 작업 |
    | 결과 전달 | SSE 토큰 스트림 | SQS 결과 메시지 |
    | 주요 확장 기준 | 동시 생성 요청 | 큐 길이·처리시간 |
    | 지연 요구 | 즉각적인 첫 응답 중요 | 일정 대기 허용 |
    | GPU 가능성 | 모델에 따라 다름 | 상대적으로 높음 |

1. **전신 이미지 검증은 호출 시점, 처리 방식이 다르다.**
    
    
    | 항목 | body-image-validator | vton-orchestrator |
    | --- | --- | --- |
    | 요청 방식 | HTTP | SQS + Webhook |
    | 처리 결과 | 즉시 성공·실패 응답 | 나중에 결과 발행 |
    | Service | 내부 ClusterIP 필요 | Webhook용 Service 필요 |
    | 확장 기준 | 동시 이미지 검증 수 | Queue backlog |
    | 장애 시 | 업로드·프로필 설정 실패 | 피팅 작업 지연 |
    | 재시도 | 사용자가 다시 요청 | Queue 기반 자동 재시도 |

1. 전신 사진 검증에 모델 및 라이브러리 사용
    - 사람 검출 모델
    - MediaPipe Pose
    - rembg
    - ONNX Runtime
    - 선택적으로 GPU 전처리
    
    ```
    body-image-validator
    → 직접 이미지 검출·배경 제거 실행
    → CPU/GPU와 메모리 사용
    
    vton-orchestrator
    → 외부 API와 SQS 조율
    → 네트워크·Queue·DB 중심
    ```
    
    https://github.com/100-hours-a-week/KTB4-15th-AI/blob/develop/app/body_image_validation/worker.py
    

#### 최종 워크로드 구조

| 계층 | 워크로드 | K8s 리소스 | 외부 진입점 | 실행·처리 형태 | 주요 용량·확장 트리거 | 별도 워크로드로 분리한 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| FE | `web-bff` | Deployment + Service | Public ALB | Next.js HTTP·SSR | RPS, CPU, 응답시간 | 전체 화면이 하나의 Next.js 런타임으로 빌드되고 기능별 독립 확장 지표가 없으므로 하나로 유지 |
| BE | `identity-api` | Deployment + Service | Public ALB | 일반 HTTP, 이미지 업로드 요청 | RPS, CPU, 인증·프로필 응답시간 | Auth·Member·Profile의 데이터와 처리 흐름이 강하게 결합되어 있어 함께 확장하는 것이 적절 |
| BE | `chat-api` | Deployment + Service | Public ALB | HTTP + 장시간 SSE | RPS, 활성 SSE 연결 수, 연결 지속시간 | 일반 API와 달리 장시간 연결을 유지하므로 별도 Replica·자원·종료 정책 필요 |
| BE | `commerce-api` | Deployment + Service | Public ALB + 내부 호출 | 일반 HTTP, 조회 중심 | RPS, CPU, DB 응답시간, Cache 적중률 | Product·Wishlist·Ranking이 같은 데이터를 강하게 공유하며 현재는 독립 파이프라인이 없음 |
| BE | `fitting-api` | Deployment + Service | Public ALB | HTTP + 알림 SSE | RPS, 활성 SSE 연결 수, 응답시간 | 사용자 요청 접수·상태·결과 조회는 빠른 응답과 가용성이 중요하므로 Queue 처리와 분리 |
| BE | `fitting-worker` | Deployment | 없음 | Outbox Polling + SQS Consumer | Outbox 미발행 건수, SQS backlog, 가장 오래된 메시지 대기시간 | 사용자 HTTP 트래픽이 아니라 비동기 작업량에 따라 확장해야 하며, Queue 적체가 API 자원에 영향을 주지 않아야 함 |
| AI | `chat-ai` | Deployment + ClusterIP Service | 내부 전용 | 내부 HTTP Streaming | 동시 생성 수, 첫 응답시간, 처리시간 | 대화형 Streaming 처리로 빠른 첫 응답과 동시 생성 용량이 중요 |
| AI | `vton-orchestrator` | Deployment + Service | Webhook만 허용 | SQS + 외부 API + Webhook | SQS backlog, 작업 처리시간, 외부 API 동시 요청 수 | 장시간 비동기 작업을 조율하며 채팅·이미지 검증과 실행 및 재시도 방식이 다름 |
| AI | `body-image-validator` | Deployment + ClusterIP Service | 내부 전용 | 동기 HTTP 이미지 처리 | 동시 이미지 검증 수, CPU·메모리·GPU 사용량, 검증시간 | 모델 실행과 배경 제거가 높은 연산 자원을 사용하므로 인증 API 및 VTON 조율 작업과 자원 경계를 분리 |
| Crawler | `price-crawler` | CronJob | 없음 | 매일 04시 정기 배치 | 실행 일정, 완료시간, 성공 상품 비율 | 상시 요청 서버가 아니라 정해진 시간에 시작·종료되는 작업이므로 Deployment와 분리 |

#### Service 분리 기준 및 Deployment-Service 매핑

Kubernetes Service는 모든 워크로드에 생성하지 않고, **다른 시스템으로부터 네트워크 요청을 받아야 하는 워크로드에만 생성**한다. Service는 변경되는 Pod IP 대신 고정된 Cluster DNS와 가상 IP를 제공하고, Label Selector를 통해 해당 워크로드의 Pod로 요청을 분산한다.

각 논리적 워크로드는 독립적인 확장·배포 단위이므로, 네트워크 요청을 받는 워크로드에는 고유한 Service와 Label Selector를 부여한다. 이를 통해 ALB와 내부 워크로드가 요청을 정확한 Deployment로 전달할 수 있다.

반면 SQS를 직접 조회하는 Worker나 정해진 일정에 실행되는 CronJob은 다른 시스템이 해당 Pod로 직접 요청을 보낼 필요가 없으므로 Service를 생성하지 않는다.

| 워크로드 | Service | Service 접근 범위 | Service가 필요한 이유 |
| --- | --- | --- | --- |
| `web-bff` | `web-bff` | ALB를 통한 외부 접근 | Next.js HTTP·SSR 요청 수신 |
| `identity-api` | `identity-api` | ALB를 통한 외부 접근 | 인증·회원·프로필 API 요청 수신 |
| `chat-api` | `chat-api` | ALB를 통한 외부 접근 | 채팅 HTTP와 SSE 연결 수신 |
| `commerce-api` | `commerce-api` | 외부 ALB + 클러스터 내부 | 상품·찜 API와 Crawler의 내부 가격 갱신 요청 수신 |
| `fitting-api` | `fitting-api` | ALB를 통한 외부 접근 | 피팅 요청·상태·결과·알림 API 수신 |
| `fitting-worker` | 생성하지 않음 | 해당 없음 | DB Outbox와 SQS를 직접 조회하며 인바운드 요청을 받지 않음 |
| `chat-ai` | `chat-ai` | Cluster 내부 전용 | `chat-api`의 Streaming 요청 수신 |
| `vton-orchestrator` | `vton-orchestrator` | Webhook 경로만 외부 허용 | 외부 VTON API의 완료 Webhook 수신 |
| `body-image-validator` | `body-image-validator` | Cluster 내부 전용 | `identity-api`의 전신 이미지 검증 요청 수신 |
| `price-crawler` | 생성하지 않음 | 해당 없음 | CronJob 일정에 따라 실행되고 완료된 후 종료됨 |

모든 애플리케이션 Service는 `ClusterIP` 타입을 사용한다. `ClusterIP`는 변경되는 Pod IP 대신 안정적인 Cluster 내부 DNS와 가상 IP를 제공하고, 요청을 해당 워크로드의 Pod로 분산한다. 

외부 요청은 Service를 직접 노출하지 않고 공유 Public ALB와 Ingress의 경로 규칙을 통해 `ClusterIP` Service로 전달하므로, Node의 포트를 개방하는 `NodePort`나 워크로드마다 별도 Load Balancer를 생성하는 `LoadBalancer` 타입이 필요하지 않다. 내부 전용 Service는 Ingress에 연결하지 않아 Cluster 내부에서만 접근하도록 구분한다.

https://kubernetes.io/docs/concepts/services-networking/service/

#### **구현 방식 — BE와 협의 필요**

동일한 BE 이미지를 여러 워크로드에서 사용하되, 각 Deployment에 `LOOKDDAK_RUNTIME_ROLE` 환경변수를 설정하여 실행 역할을 구분한다. Spring Boot 애플리케이션은 Pod가 시작될 때 이 값을 확인하고, 해당 역할에 필요한 Controller, Event Listener, Scheduler 및 Queue Consumer만 Bean으로 등록한다. 

예를 들어 `LOOKDDAK_RUNTIME_ROLE=chat-api`인 Pod에는 채팅 API를 처리하는 `ChatController`와 채팅 관련 Listener만 활성화하고, 회원·상품·가상 피팅 Controller는 등록하지 않는다. 반면 `LOOKDDAK_RUNTIME_ROLE=fitting-worker`인 Pod에는 사용자 요청을 처리하는 Controller를 등록하지 않고, Outbox 발행과 SQS 결과 소비를 담당하는 Worker 컴포넌트만 활성화한다.

HTTP 요청은 먼저 ALB의 경로 기반 라우팅을 통해 담당 Kubernetes Service로 전달된다. 예를 들어 `/api/v1/chat-rooms/**` 요청은 `chat-api` Service로, `/api/v1/products/**`와 `/api/v1/wishlists/**` 요청은 `commerce-api` Service로 전달된다. Service는 요청을 해당 역할로 실행 중인 Pod에 전달하고, Pod 내부의 Spring MVC는 활성화된 Controller 중 요청 URL의 `@RequestMapping`과 일치하는 메서드를 실행한다. 따라서 특정 URL의 요청은 ALB 단계에서 담당 워크로드로 분리되고, Spring 단계에서 해당 URL을 처리하도록 등록된 Controller만 최종적으로 실행된다.

`LOOKDDAK_RUNTIME_ROLE`은 요청이 들어올 때마다 Controller를 선택하는 값이 아니다. 이 값은 **Pod가 시작될 때 어떤 Controller와 Worker를 애플리케이션에 등록할지 결정하는 실행 설정**이다. 이후 요청이 들어오면 Spring MVC가 이미 등록된 Controller를 대상으로 URL을 매칭한다. 따라서 `/api/v1/members/**` 요청이 잘못된 라우팅으로 `chat-api` Pod에 도착하더라도, 해당 Pod에는 회원 Controller가 등록되어 있지 않으므로 요청을 정상적으로 처리할 수 없다.

**외부 라우팅 표**

| ALB 경로 | 대상 Kubernetes Service | 역할 |
| --- | --- | --- |
| `/*` | `web-bff` | 전체 Next.js 화면과 SSR |
| `/bff/*` | `web-bff` | 인증 갱신·로그아웃 BFF |
| `/api/v1/auth/*` | `identity-api` | 회원가입·로그인·토큰 |
| `/api/v1/members/*` | `identity-api` | 회원 및 프로필 |
| `/api/v1/full-body-image/*` | `identity-api` | 전신 이미지 검증 요청 접수 |
| `/api/v1/chat-rooms/*` | `chat-api` | 채팅·추천·SSE |
| `/api/v1/products/*` | `commerce-api` | 상품·랭킹·구매 링크 |
| `/api/v1/wishlists/*` | `commerce-api` | 찜 관리 |
| `/api/v1/fitting-candidates/*` | `fitting-api` | 피팅 후보 상품 |
| `/api/v1/fitting-jobs/*` | `fitting-api` | 피팅 요청·상태·임시 결과 |
| `/api/v1/fitting-results/*` | `fitting-api` | 피팅 결과 관리 |
| `/api/v1/notifications/*` | `fitting-api` | 피팅 알림·알림 SSE |
| VTON Webhook 전용 경로 | `vton-orchestrator` | 외부 VTON 처리 결과 수신 |

AWS Load Balancer Controller는 Ingress 또는 Gateway에 선언된 경로별로 ALB 규칙을 생성하고 서로 다른 Kubernetes Service로 요청을 전달한다.

### 3-2. 환경·클러스터 경계

```
환경 경계     → EKS Cluster
도메인 경계   → Namespace
실행 단위     → Deployment
네트워크 단위 → Service
AWS 권한 단위 → ServiceAccount + Pod Identity
```

#### i. Dev-Prod는 EKS Clsuter 단위로 분리

**Dev Cluster 도입 근거**

- V3에서 새로 도입되는 Kubernetes 동작을 검증
    
    https://docs.aws.amazon.com/eks/latest/best-practices/scale-workloads.html
    
- 현재 V2 dev(ECS)는 Deployment 및 Pod 기반 rolling update, probe, HPA 동작과 같은 K8s 특성들을 검증 불가

**Cluster별로 구분하는 근거**

- Cluster를 구분하지 않으면(NS로 구분) 같은 Control Plane을 사용 — Control plane의 장애에 영향을 받음
- 추가로 설치하는 VPC CNI, CoreDNS, kube-proxy와 같은 구성요소들은 보통 클러스터 단위로 동작 → 하나의 클러스터로 갈 경우 Dev, prod 구분이 어려움
- Dev와 Prod 구성 차이
    - Node 최소·최대 수
    - Pod 최소 replica
    - 데이터 규모
    - 로그 보존 기간
    - 모니터링 보존 기간
    - RDS·Redis 인스턴스 크기
    - HPA max replica

#### ii. Namespace 구분 — 도메인별 NS

각 환경 클러스터에 다음 NS를 둔다.

```
EKS Cluster
├─ lookddak-web
├─ lookddak-identity
├─ lookddak-chat
├─ lookddak-commerce
├─ lookddak-fitting
├─ platform-system
└─ observability
```

| Namespace | 포함 워크로드 | 묶는 근거 |
| --- | --- | --- |
| `lookddak-web` | `web-bff` | 하나의 Next.js 실행 단위 |
| `lookddak-identity` | `identity-api`, `body-image-validator` | 프로필과 전신 이미지 검증이 하나의 처리 흐름 |
| `lookddak-chat` | `chat-api`, `chat-ai` | 채팅 요청과 AI Streaming이 하나의 처리 흐름 |
| `lookddak-commerce` | `commerce-api` | 상품·랭킹·찜 데이터 결합 |
| `lookddak-fitting` | `fitting-api`, `fitting-worker`, `vton-orchestrator` | 하나의 비동기 가상 피팅 수명주기 |
| `platform-system` | 클러스터 공통 Controller | 인프라 팀만 관리 |
| `observability` | Prometheus, Grafana, Loki 등 | 애플리케이션과 다른 권한·저장소 정책 |

Kubernetes에서 Namespace는 단순한 폴더가 아니라 RBAC, ResourceQuota, LimitRange, NetworkPolicy 등 여러 정책이 적용되는 논리적 관리 경계다. 따라서 코드 Repository나 기술 직군보다 **같은 권한·자원·네트워크·장애 정책을 적용할 워크로드**를 기준으로 나누는 것이 적합하다

https://kubernetes.io/docs/concepts/security/multi-tenancy/

https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/

근거는 다음과 같다.

1. **관련 워크로드에 같은 운영 정책을 적용할 수 있다**
    - 하나의 도메인 기능은 관련된 워크로드가 다 정상적으로 동작하여야 한다. 따라서 같은 정책을 공유하는 것이 기능 동작 검증에 용이하다.
    
    ex. chatting
    
    - 채팅 기능 담당자의 접근 권한
    - 채팅 도메인의 ResourceQuota
    - `chat-api → chat-ai` 네트워크 허용
    - 공통 장애 알림
    - 채팅 기능 배포 상태
    - 채팅 관련 Secret과 설정
    - 채팅 장애 시 복구 우선순위

1. **관련 서비스 통신을 같은 경계에 둘 수 있다**
    - 같은 NS에 있는 service는 짧은 DNS 이름으로 호출 가능
        
        ```
        lookddak-chat Namespace
        ├─ chat-api
        └─ chat-ai
        ```
        

1. **도메인 별로 자원 예산 분배 가능**
    
    ```
    lookddak-chat ResourceQuota
    ├─ chat-api
    └─ chat-ai
    ```
    
    *두 워크로드는 서로 연결된 확장 관계를 가진다.
    
    ```
    채팅 요청 증가
      ↓
    chat-api 부하 증가
      ↓
    chat-ai 생성 작업 증가
    ```
    
    `chat-api`만 확장되고 `chat-ai`가 확장되지 않으면 AI 요청 대기가 증가한다. 반대로 `chat-ai`만 과도하게 확장되면 채팅 도메인이 클러스터의 CPU·메모리·GPU를 지나치게 사용할 수 있다.
    
    따라서 워크로드별 고정 예산보다 **채팅 기능 전체에 자원 예산을 부여하는 것이 적합하다.**
    

1. **NetworkPolicy를 실제 서비스 호출 흐름과 일치시킬 수 있다**
    
    K8s는 별도의 NetworkPolicy가 없다면 일반적으로 Pod 간 통신이 허용된다. 도메인별 Namespace에는 기본 차단 정책을 적용하고, 실제 애플리케이션 호출 흐름에 필요한 통신만 허용한다.
    
    https://kubernetes.io/docs/concepts/services-networking/network-policies/
    
    https://kubernetes.io/docs/concepts/security/security-checklist/
    

***팀별 NS가 적합하지 않은 이유**

- 하나의 사용자 기능이 여러 NS에 분산
    
    ```
    fe
    └─ web-bff
    
    be
    └─ chat-api
    
    ai
    └─ chat-ai
    ```
    
    *채팅 기능이 위와 같이 FE, BE, AI NS에 분산
    

- ResourceQuota가 실제 부하 경계와 불일치
- Network Policy 복잡해짐

***워크로드별 NS가 적합하지 않은 이유**

- 현재 워크로드들이 완전히 독립적이지 않음
- 동일한 정책 반복 관리해야함

### 3-3. 요청 흐름 및 라우팅

#### 1. 환경별 Public ALB

```
Dev
Route 53
→ Dev Public ALB
→ lookddak-dev EKS Cluster

Prod
Route 53
→ Prod Public ALB
→ lookddak-prod EKS Cluster
```

- 현재 외부 트래픽은 모두 HTTP·HTTPS이며, 하나의 ALB가 호스트와 경로를 기준으로 여러 Kubernetes Service에 요청을 전달 할 수 있다.
- 같은 host에서 **경로 기반 분기 구조**에 적합
    
    ```
    https://<service-domain>/
    https://<service-domain>/bff/*
    https://<service-domain>/api/v1/*
    https://<service-domain>/webhooks/*
    ```
    

#### 2. Ingress 사용해 ALB 구성

```
Ingress
  ↓
EKS의 AWS Load Balancing 기능
  ↓
ALB Listener·Rule·Target Group 생성
```

*Gateway API VS Ingress

- **Ingress**: 단순한 방식. 호스트·경로 기반 라우팅에 적합
- **Gateway API**: Ingress를 개선한 최신 방식. 역할 분리, 여러 프로토콜, 복잡한 라우팅 정책에 더 적합

현재 필요한 것은 `/api/v1/chat-rooms/*`, `/api/v1/products/*`처럼 **URL 경로에 따라 Service를 나누는 기본 라우팅이다.**

| EKS 운영 방식 | Ingress | Gateway API |
| --- | --- | --- |
| EKS Auto Mode 내장 기능 | 지원 | 현재 미지원 |
| Managed Node Group + AWS Load Balancer Controller 직접 운영 | 지원 | 지원 |

Ingress는 Auto Mode와 Managed Node Group 양쪽에서 사용할 수 있음

```
Public ALB
├─ lookddak-web Ingress
│  ├─ /* → web-bff
│  └─ /bff/* → web-bff
│
├─ lookddak-identity Ingress
│  ├─ /api/v1/auth/* → identity-api
│  ├─ /api/v1/members/* → identity-api
│  └─ /api/v1/full-body-image/* → identity-api
│
├─ lookddak-chat Ingress
│  └─ /api/v1/chat-rooms/* → chat-api
│
├─ lookddak-commerce Ingress
│  ├─ /api/v1/products/* → commerce-api
│  └─ /api/v1/wishlists/* → commerce-api
│
└─ lookddak-fitting Ingress
   ├─ /api/v1/fitting-candidates/* → fitting-api
   ├─ /api/v1/fitting-jobs/* → fitting-api
   ├─ /api/v1/fitting-results/* → fitting-api
   ├─ /api/v1/notifications/* → fitting-api
   └─ /webhooks/vton/* → vton-orchestrator
```

공유 ALB의 전체 경로 정책은 인프라 팀이 관리하고, 각 제품 도메인은 자신의 Namespace에 있는 Service만 변경할 수 있도록 한다.

#### 3. 외부 Service와 내부 Service 구분

- 외부 요청 받는 service — Ingress 경로에 연결
- 내부 전용 service — Ingress에 연결X
    - 내부 동기 통신은 Kubernetes Service DNS를 사용

#### 4. 가상 피팅은 SQS 기반 비동기 경로를 사용 유지

- 가상 피팅은 즉시 응답을 완료하는 HTTP 요청이 아니라 외부 VTON 처리 완료까지 기다려야 하는 장시간 작업

### 3-4. 워크로드별 K8s 리소스 모델

#### i. 리소스 선택 기준

| 판단 질문 | 선택할 리소스 |
| --- | --- |
| 프로세스가 계속 실행되며 요청이나 메시지를 기다리는가? | `Deployment` |
| 한 번 실행해서 작업을 완료하고 종료하는가? | `Job` |
| 정해진 시각마다 Job을 반복 실행하는가? | `CronJob` |
| Pod마다 고정된 이름·순서·영구 볼륨이 필요한가? | `StatefulSet` |
| 모든 Node 또는 특정 종류의 Node마다 하나씩 실행해야 하는가? | `DaemonSet` |

https://kubernetes.io/docs/concepts/workloads/controllers/deployment/

https://kubernetes.io/docs/concepts/workloads/controllers/job/

https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/

#### ii. 최종 리소스 구성

| Namespace | 워크로드 | Kubernetes 리소스 | 선택 근거 |
| --- | --- | --- | --- |
| `lookddak-web` | `web-bff` | `Deployment` | Next.js 서버가 계속 실행되며 HTTP·SSR 요청을 처리 |
| `lookddak-identity` | `identity-api` | `Deployment` | 인증·회원·이미지 검증 요청을 지속적으로 처리 |
| `lookddak-identity` | `body-image-validator` | `Deployment` | 내부 HTTP 요청을 기다리며 이미지 검증 수행 |
| `lookddak-chat` | `chat-api` | `Deployment` | HTTP와 장시간 SSE 연결을 지속적으로 처리 |
| `lookddak-chat` | `chat-ai` | `Deployment` | 내부 HTTP Streaming 요청을 지속적으로 처리 |
| `lookddak-commerce` | `commerce-api` | `Deployment` | 상품·랭킹·찜 요청을 지속적으로 처리 |
| `lookddak-commerce` | `price-crawler` | `CronJob` | 매일 오전 4시에 시작하여 가격 갱신 후 종료 |
| `lookddak-fitting` | `fitting-api` | `Deployment`  | 피팅 요청·상태 조회·알림 SSE를 지속적으로 처리 |
| `lookddak-fitting` | `fitting-worker` | `Deployment` | Outbox와 SQS 메시지를 계속 감시하고 처리 |
| `lookddak-fitting` | `vton-orchestrator` | `Deployment` | SQS를 계속 소비하면서 외부 VTON Webhook도 수신 |

Crawler 워크로드를 제외한 나머지를 모두 Deployment로 실행한다. 모두 종료 시점이 정해져 있지 않고, 계속 실행되며 요청을 기다리는 형식이기 때문

1. **Pod 장애 시 자동으로 새 Pod를 생성한다**
    
    Pod나 Node에 장애가 발생하면 Deployment가 목표 replica 수를 맞추기 위해 대체 Pod를 생성한다.
    
2. **여러 Pod를 동일한 실행 단위로 취급할 수 있다**
    
    위 워크로드의 데이터는 RDS·Redis·S3 등에 저장되고, 특정 Pod 자체에 영구적으로 보관되지 않는다. 따라서 정상 상태인 어느 Pod로 요청이 전달되어도 같은 기능을 수행할 수 있다.
    
3. **Rolling Update가 가능하다**
    
    Deployment는 새 버전 Pod를 생성하면서 기존 버전 Pod를 점진적으로 줄이는 Rolling Update를 지원한다. 지속적으로 요청을 받는 API와 FE에 적합하다.
    
4. **워크로드별로 독립적인 확장이 가능하다**
    
    `chat-api`, `chat-ai`, `body-image-validator`처럼 부하 특성이 다른 워크로드를 각각 독립적으로 확장할 수 있다. Kubernetes HPA는 Deployment replica를 CPU·메모리·사용자 정의 지표에 따라 조절할 수 있다.
    

Crawler는 매일 오전 4시 정해진 시각에 맞추어 실행되어 완료되는 작업이므로 Cronjob으로 실행한다.

### 3-5. 트래픽 및 가용성 요구사항

V3에서는 새로운 SLI/SLO를 처음부터 정의하지 않고, 기존의 V1 SLI/SLO 설계를 기본 기준으로 사용한다.

서비스의 핵심 사용자 여정인 회원가입·채팅 추천·가상 피팅이 V3에서도 동일하기 때문이다. 단, V1의 측정 지점을 V3 워크로드 구조에 맞게 나눈다.

#### i. V1 SLI/SLO에서 차용할 항목

| 차용 항목 | 기존 기준 | V3 적용 방식 | 근거 |
| --- | --- | --- | --- |
| 핵심 API 가용성 | 99.9% | 사용자 대상 API 전체 및 도메인별 적용 | 회원·상품·채팅·피팅 요청 실패는 핵심 사용자 여정을 중단시킴 |
| 일반 API 응답시간 | p95 0.5초 이하 | 일반 JSON API에 적용 | 서버에서 이미 1초 이상 소비하면 네트워크·렌더링을 포함한 사용자 체감시간은 더 길어짐 |
| 일반 API 꼬리 지연 | p99 1초 이하 | 일반 JSON API에 적용 | p95만 보면 나머지 5%의 지나친 지연이 가려질 수 있음 |
| 채팅 응답 성공 | 95% | 7초 안에 첫 유효 응답이 시작되고 `done`으로 정상 종료 | SSE 연결 성공만으로는 사용자가 실제 답변을 받았다고 볼 수 없음 |
| 채팅 정상 종료율 | 99% | 접수된 채팅 중 `done`으로 종료된 비율 | 첫 응답 후 중간에 끊기는 문제를 별도로 확인하기 위함 |
| 가상 피팅 성공 | 95% | `fittingJobId` 단위로 제한 시간 내 `COMPLETED` | 여러 HTTP 요청이 아니라 사용자 피팅 작업 한 건을 기준으로 측정해야 함 |
| 예외 처리 | 테스트·헬스체크 제외 | 부하테스트·E2E·Probe 제외 | 실제 사용자 요청이 아니므로 사용자 SLO를 왜곡함 |
| 장애 포함 원칙 | 배포·외부 AI 장애 포함 | 그대로 적용 | 사용자는 장애 원인이 배포인지 외부 공급자인지 구분하지 못함 |

#### ii. V3에서 요구하는 SLO

| 대상 워크로드 | 요구사항 | V3 SLO |
| --- | --- | --- |
| `web-bff` | 사용자가 서비스에 정상적으로 진입할 수 있어야 함 | 가용성 99.9% |
| `identity-api` | 가입·로그인·프로필 요청을 정상 처리해야 함 | 가용성 99.9%, p95 0.5초, p99 1초 |
| `commerce-api` | 상품·랭킹·찜 요청을 정상 처리해야 함 | 가용성 99.9%, p95 0.5초, p99 1초 |
| `chat-api` | 채팅 요청 접수와 SSE 연결을 안정적으로 제공해야 함 | API 가용성 99.9% |
| `chat-api` + `chat-ai` | 실제 AI 답변이 제한 시간 안에 시작되고 완료되어야 함 | 7초 내 첫 응답 및 정상 종료 95%, `done` 종료율 99% |
| `fitting-api` | 피팅 요청 접수·상태·결과 조회가 정상 동작해야 함 | API 가용성 99.9%, 일반 요청 p95 0.5초, p99 1초 |
| `fitting-worker` + `vton-orchestrator` | 접수한 피팅 작업이 결과 이미지 생성까지 완료되어야 함 | 제한 시간 `T` 내 완료 95% |
| `body-image-validator` | 전신 이미지 검증 요청을 실패 없이 처리해야 함 | `identity-api` 가용성에 포함, 일반 API 지연 SLO에서는 제외 |
| `price-crawler` | 정기 가격 갱신을 완료해야 함 | 갱신 완료시간과 성공 상품 비율은 크롤링 실측 후 결정 |

> 일반 사용자 API는 99.9% 가용성과 `p95 0.5초·p99 1초` 응답시간을 만족해야 한다. 채팅과 가상 피팅처럼 장시간 처리되는 기능은 HTTP 응답시간이 아니라 사용자 작업이 실제 결과까지 완료됐는지를 기준으로 측정한다.
> 
- 모든 요청은 가용성 99.9%를 유지하되, 외부 AI 호출까지 포함한 장시간 작업에는 더 큰 실패 및 지연 여유를 둔다.

| 목표 | 근거 | 근거 수준 |
| --- | --- | --- |
| 핵심 API 가용성 99.9% | V1 SLI/SLO에서 확정한 내부 목표. 온보딩 4단계를 각각 99%로 잡으면 전체 성공률이 약 96.1%까지 떨어지지만, 각각 99.9%라면 약 99.6%가 됨 | 내부 설계 근거 |
| `web-bff` 99.9% | 모든 사용자 여정의 진입점이므로 핵심 API와 같은 수준을 적용 | V3에서 추가한 설계 목표 |
| p95 0.5초·p99 1초 | 일반 JSON API의 서버 응답시간 목표. 브라우저 렌더링·네트워크 시간을 고려해 서버 구간을 0.5초로 제한 | 외부 UX 기준 참고 + 내부 가정 |
| 채팅 7초·95% | V1 개발 환경에서 첫 응답이 약 4~6초였고, 외부 AI 편차를 고려해 7초로 설정 | 소규모 실측 기반 잠정 목표 |
| 채팅 `done` 99% | 첫 응답 후 중간에 끊기는 문제를 별도로 감시하기 위한 값 | 내부 운영 목표 |
| 피팅 `T` 이내 95% | 외부 VTON API와 비동기 처리의 지연·실패 가능성을 고려한 V1 초기 목표 | 비율은 가정, `T`는 미정 |
| 크롤러 | V1에는 없던 기능이며 현재 실행시간·성공률 데이터가 없음 | 실측 후 결정 |

### 3-6. 워크로드 실행 표준

V3의 replica와 HPA 범위는 현재 운영 트래픽이 아니라 V2에서 정의한 다음 성장 시나리오를 기준으로 한다.

| 항목 | V2 정의값 | V3 적용 |
| --- | --- | --- |
| MAU | 1,000,000명 | 서비스 규모 가정 |
| DAU | 200,000명 | 일간 사용자 규모 |
| 사용자당 API 호출 | 평균 41.8125회/일 | 부하 테스트 사용자 시나리오의 총 호출 수 |
| 일일 API 호출 | 8,362,500회 | 평균 RPS 산정 기준 |
| 평균 RPS | 약 96 RPS | 평시 부하 |
| Peak 배수 | 5배 | 출퇴근·점심·저녁 집중 |
| 계절성 배수 | 1.4배 | 이벤트·계절성 트래픽 |
| 설계 Peak | 672 RPS | 현재 목표 부하 |
| 연간 성장률 | 30% | 확장 검증 목표 |
| 1년 후 Peak | 약 874 RPS | `672 × 1.3` |
| DB 예상 Peak | 464 QPS | 사용자 여정 기반 계산 |
| DB 보수 Peak | 545 QPS | 보수 시나리오 |
| VTON Peak | 67건/초 | V2 문서에 정의된 별도 Peak |

> “운영 Deployment는 **가용성을 위해 최소 2개의 Pod로 시작**한다. 리소스는 기존 ECS 사양을 기준으로 보수적인 초깃값을 부여하고, **워크로드 특성에 맞는 확장 지표**를 설정한다. 이후 EKS-dev에서 예상 Peak 트래픽으로 부하 테스트하여 Pod 1개의 안전 처리량을 측정하고, 그 결과로 HPA의 최대 Pod 수를 확정한다.”
> 

```
1. 가용성을 기준으로 최소 Pod 수 결정
2. 기존 ECS 사양을 기준으로 초기 resources 설정
3. 워크로드 특성에 맞는 확장 지표 설정
4. EKS-dev에서 예상 Peak 부하 테스트
5. Pod 1개의 안전 처리량을 기준으로 최대 Pod 수 확정
```

MAU·DAU와 전체 RPS만으로는 Pod 수를 바로 결정할 수 없다. 같은 RPS라도 일반 조회, SSE, AI 생성, 이미지 검증은 Pod가 소비하는 자원이 다르기 때문이다.

https://docs.aws.amazon.com/eks/latest/best-practices/node_and_workload_efficiency.html

#### i. 최소 replica

Prod에서 지속적으로 실행되는 모든 Deployment는 `minReplicas: 2`로 시작한다.

| 워크로드 | Prod 최소 replica | 이유 |
| --- | --- | --- |
| `web-bff` | 2 | Pod 하나가 종료돼도 서비스 화면 제공 |
| `identity-api` | 2 | 로그인·회원 기능 단일 장애점 방지 |
| `chat-api` | 2 | 채팅 API·SSE 단일 장애점 방지 |
| `commerce-api` | 2 | 상품·랭킹·찜 단일 장애점 방지 |
| `fitting-api` | 2 | 피팅 요청·조회·알림 단일 장애점 방지 |
| `fitting-worker` | 2 | Outbox·SQS 결과 처리가 한 Pod 장애로 중단되지 않도록 구성 |
| `chat-ai` | 2 | 한 Pod 장애 시에도 채팅 생성 유지 |
| `vton-orchestrator` | 2 | SQS 소비와 Webhook 수신 유지 |
| `body-image-validator` | 2 | 전신 이미지 검증 단일 장애점 방지 |
| `price-crawler` | 실행 시 1 | 중복 가격 갱신 방지를 위해 한 번만 실행 |

Pod가 하나뿐이면 해당 Pod 종료 시 대체 Pod가 준비될 때까지 서비스가 중단되므로 이를 방지하기 위해 최소 2개의 pod를 유지한다.

https://docs.aws.amazon.com/eks/latest/best-practices/application.html

두 Pod가 같은 Node에 배치되면 Node 장애로 함께 중단될 수 있으므로 서로 다른 Node와 가능하면 서로 다른 AZ에 배치한다.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway

  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
```

https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/

- `podAntiAffinity`: 특정 Pod끼리 같은 위치에 두지 않는 방식
- `Topology Spread Constraints`: 각 Node·AZ의 **Pod 개수 차이**를 기준으로 균등하게 분산하는 방식

`Topology Spread Constraints`가 를 활용해 **AZ 분산은 강제하고 Node 분산은 우선하도록 설정한다.**

#### ii. 초기 CPU 및 Memory

Kubernetes에서 `request`는 Pod 배치 시 확보하는 자원이고, `limit`은 컨테이너가 사용할 수 있는 최대 자원이다.

- CPU limit을 넘으면 throttling이 발생한다.
- Memory limit을 넘으면 OOMKill이 발생할 수 있다.
- HPA의 CPU 사용률은 CPU request를 기준으로 계산되므로 request가 지나치게 작거나 크면 확장 판단도 부정확해진다.

현재는 워크로드별 부하 테스트 결과가 없으므로 기존 V2 ECS 컨테이너 사양을 상한 기준으로 사용한다.

| 워크로드 | CPU request | CPU limit | Memory request | Memory limit |
| --- | --- | --- | --- | --- |
| `web-bff` | 250m | 500m | 384Mi | 1Gi |
| Spring 기반 API·Worker | 500m | 1 | 1Gi | 2Gi |
| `chat-ai` | 500m | 1 | 1Gi | 2Gi |
| `vton-orchestrator` | 500m | 1 | 1Gi | 2Gi |
| `body-image-validator` | 1 | 1 | 2Gi | 2Gi |
| `price-crawler` | 250m | 1 | 512Mi | 1Gi |

```yaml
Spring 기반
├─ identity-api
├─ chat-api
├─ commerce-api
├─ fitting-api
└─ fitting-worker
```

이 값은 최종 운영 사양이 아니라 **EKS-dev 부하 테스트를 시작하기 위한 초기값**이다.

특히 현재는 같은 Spring·AI 이미지를 여러 Deployment로 실행하므로, 경로를 분리했다고 JVM이나 Python 런타임의 기본 메모리가 자동으로 줄어드는 것은 아니다. 따라서 처음에는 기존 컨테이너 한도를 유지하고, 측정 결과에 따라 줄이는 방식을 선택한다.

#### iii. Probe 정책

Kubernetes는 컨테이너 상태를 Startup Probe, Liveness Probe, Readiness Probe로 구분한다.

| 항목 | Startup Probe | Liveness Probe | Readiness Probe |
| --- | --- | --- | --- |
| 목적 | 애플리케이션 시작 완료 확인 | 재시작이 필요한 비정상 상태 확인 | 신규 요청을 받을 준비 상태 확인 |
| 실패 시 | 컨테이너 재시작 | 컨테이너 재시작 | Service 트래픽 대상에서 제외 |
| 실행 시점 | 컨테이너 시작 시, 성공할 때까지 | Startup 성공 후 주기적으로 실행 | Startup 성공 후 주기적으로 실행 |
| 주요 적용 대상 | 모델 로딩 등 시작이 느린 앱 | Deadlock·Hang 가능성이 있는 앱 | HTTP·SSE 요청을 받는 앱 |
| 서비스 적용 | `body-image-validator` | 장기 실행 API·Worker | Service가 있는 API·AI |

| Probe | 적용 기준 | 실패 시 동작 |
| --- | --- | --- |
| `readinessProbe` | HTTP·SSE 요청을 받는 Pod | Service 대상에서 제외 |
| `livenessProbe` | 장시간 실행되며 교착·응답 불능 가능성이 있는 Pod | 컨테이너 재시작 |
| `startupProbe` | 모델 로딩 등으로 시작시간이 길거나 불규칙한 Pod | 시작 제한시간 초과 시 재시작 |

Startup Probe는 시작이 느린 애플리케이션에만 배치한다.

https://kubernetes.io/docs/concepts/workloads/pods/probes/

https://docs.aws.amazon.com/eks/latest/best-practices/application.html

**워크로드별 적용**

| 워크로드 | Startup | Readiness | Liveness | 근거 |
| --- | --- | --- | --- | --- |
| `web-bff` | X | O | O | HTTP·SSR 요청 처리 |
| `identity-api` | 조건부 | O | O | 외부 HTTP 요청 처리 |
| `commerce-api` | 조건부 | O | O | 외부·내부 HTTP 요청 처리 |
| `chat-api` | 조건부 | O | O | HTTP·SSE 연결 처리 |
| `fitting-api` | 조건부 | O | O | HTTP·SSE 연결 처리 |
| `fitting-worker` | X | X | O | Service 없이 SQS·Outbox 작업 소비 |
| `chat-ai` | X | O | O | 내부 Streaming 요청 처리 |
| `vton-orchestrator` | X | O | O | Webhook 요청과 SQS 작업 처리 |
| `body-image-validator` | O | O | O | 이미지 라이브러리·모델 초기화 가능 |
| `price-crawler` | X | X | X | 실행 후 종료되는 CronJob |

Spring API의 Startup Probe는 EKS-dev에서 시작시간 p99가 30초를 초과하거나 시작시간 편차가 큰 경우에만 추가한다.

`fitting-worker`는 Service가 없어 Readiness 실패로 트래픽을 차단할 대상이 없으므로 Liveness만 적용한다. `price-crawler`는 Probe 대신 종료 코드, `backoffLimit`, 마지막 성공 시각으로 실행 성공 여부를 판단한다.

**Endpoint와 외부 의존성**

| 런타임 | Liveness | Readiness |
| --- | --- | --- |
| Spring Boot | `/actuator/health/liveness` | `/actuator/health/readiness` |
| Next.js·Python | `/health/live` | `/health/ready` |

SSE URL 자체는 Probe하지 않고 별도의 짧은 HTTP Health Endpoint를 사용한다.

Probe에는 RDS, SQS, 외부 LLM, Modal, 외부 VTON API 상태를 포함하지 않는다. 공유 외부 시스템 장애를 Probe 실패로 처리하면 모든 Pod가 동시에 제외되거나 재시작되어 장애가 확대될 수 있기 때문이다. Probe는 애플리케이션 프로세스, HTTP 서버, Event Loop·Worker Thread, 로컬 모델 초기화처럼 해당 Pod 자체의 상태만 확인한다.

#### iv. 워크로드별 확장 기준

모든 워크로드를 CPU 하나로 확장하지 않고, 실제 포화 상태를 가장 잘 나타내는 지표를 사용한다.

| 워크로드 | HPA 스케일링 지표 | 선택 근거 |
| --- | --- | --- |
| `web-bff` | CPU 사용률 | SSR 렌더링이 CPU 작업에 영향을 받음 |
| `identity-api` | CPU + RPS | 일반 HTTP 요청 중심 |
| `commerce-api` | CPU + RPS | 상품·랭킹·찜 요청량과 함께 부하 증가 |
| `chat-api` | 활성 SSE 연결 수 + RPS | 연결이 오래 유지되므로 CPU만으로 부하 판단 불가 |
| `chat-ai` | 동시 AI 생성 요청 수 | 외부 AI 응답 대기 중 CPU가 낮을 수 있음 |
| `fitting-api` | RPS + 활성 SSE 연결 수 | 요청 접수와 알림 연결을 함께 처리 |
| `fitting-worker` | SQS backlog·메시지 대기시간 | 미처리 작업 수가 실제 포화 상태를 나타냄 |
| `vton-orchestrator` | SQS backlog·메시지 대기시간 | 외부 VTON 작업이 큐에 누적되는지 확인 |
| `body-image-validator` | CPU + 동시 검증 수 | 이미지·모델 연산량에 따라 부하 증가 |
| `price-crawler` | HPA 없음 | 정해진 시각에 한 번 실행하고 종료 |

*SQS Backlog — Worker가 처리하지 못하고 큐에 쌓여 있는 메시지, 대기 작업의 양

Kubernetes HPA는 CPU·메모리뿐 아니라 사용자 정의 지표와 외부 지표를 사용할 수 있으며, 여러 지표를 지정하면 가장 많은 replica를 요구하는 결과를 선택한다.

https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/

#### v. HPA 초기 정책

| 항목 | 초기 설정 | 근거 |
| --- | --- | --- |
| `minReplicas` | 2 | 단일 Pod 장애점 방지 |
| CPU 목표 | 70% | V2 Target Tracking 기준 차용 |
| `maxReplicas` | 부하 테스트 후 결정 | Pod 1개의 처리량이 아직 확인되지 않음 |
| Scale-up | 빠르게 허용 | Peak 트래픽에서 지연·오류 방지 |
| Scale-down 안정화 | 15분 | 트래픽 변동에 따른 반복적인 Pod 증감 방지 |
| Worker 확장 | SQS 지표 기반 | CPU가 아닌 Queue 적체가 병목을 나타냄 |

HPA는 현재 부하와 목표 부하를 비교해서 Pod 수를 비례 조정한다.

```yaml
필요한 Pod 수
= 현재 Pod 수
× 현재 지표
÷ 목표 지표

//ex.
현재 pod 수: 4
현재 CPU 사용률: 90%
목표 CPU 사용률: 60%

4 × 90 ÷ 60 = 6 // pod를 2개 더 늘린다
```

https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#algorithm-details

#### vi. 부하테스트 기반 최대 replica 결정

| 테스트 | 부하 |
| --- | --- |
| 평시 테스트 | 96 RPS |
| 현재 Peak 테스트 | 672 RPS |
| 연 30% 성장 테스트 | 약 874 RPS |
| DB 보수 부하 | 545 QPS |
| VTON Queue 입력 | 67건/초 |

V3는 다음 트래픽을 충족할 수 있어야 한다.

전체 672·874 RPS를 각 API 경로에 사용자 시나리오 비율대로 발생시키고, **워크로드별 Pod 1개의 안전 처리량을 측정**한다.

- EKS Dev 구축 시 HPA를 일시적으로 미적용 or `minReplicas: 1 & maxReplicas: 1` 로 고정 후 워크로드에 트래픽을 높여서 확인

안전 처리량은 다음 조건을 만족하는 최대 처리량이다.

- 일반 API p95 0.5초 이하
- 일반 API p99 1초 이하
- 요구 가용성 충족
- OOMKill 없음
- 과도한 CPU throttling 없음
- DB Connection Pool 대기 급증 없음

안전 처리량을 계산 후, 최대 replica를 계산한다.

```yaml
maxReplicas
= ceil(
    워크로드별 Peak 요청량
    ÷ Pod 1개의 안전 처리량
  ) + 1
```

`+1`은 Peak 상황에서 Pod 하나가 중단돼도 요청을 처리하기 위한 여분이다.

```yaml
//ex.
commerce-api Peak     = 240 RPS
Pod 1개 안전 처리량   = 40 RPS

maxReplicas
= ceil(240 ÷ 40) + 1
= 7
```

#### vii. 최종 실행 표준

| 구분 | 결정 |
| --- | --- |
| Prod 최소 replica | 모든 Deployment 2개 |
| CronJob | 실행 시 1개, 중복 실행 금지 |
| 초기 resources | 기존 ECS 사양을 기준으로 보수적으로 설정 |
| API 확장 | CPU·RPS·활성 연결 수 |
| AI 확장 | 동시 처리 수 |
| Worker 확장 | SQS backlog·메시지 대기시간 |
| 현재 용량 검증 | 672 RPS |
| 성장 용량 검증 | 874 RPS |
| 최대 replica | EKS-dev 부하 테스트 후 계산 |
| Pod 배치 | 서로 다른 Node·AZ로 분산 |

### 3-7. Node 및 Scheduling

> ”V3에서는 **EKS Auto Mode가 Pod의 요청 자원을 기준으로 Node를 자동 공급·회수**하도록 한다. Node Pool은 처음부터 세분화하지 않고 `system`과 `general-purpose` 두 개로 시작한다. 모든 애플리케이션 Pod는 `general-purpose`에 배치하고, 동일 워크로드의 Pod는 서로 다른 Node와 AZ에 분산한다. AI 전용 Node Pool은 부하 테스트에서 자원 경합이나 GPU 필요성이 확인될 때 추가한다.”
> 

#### i. Node 공급 방식

EKS에서 Pod를 실행하려면 Worker Node가 필요하다. 차이는 **Node를 어떤 기준으로 생성하고, 누가 Node 관리 도구를 운영하는가**이다.

| 비교 항목 | Managed Node Group | Karpenter | EKS Auto Mode |
| --- | --- | --- | --- |
| Node 생성 방식 | 미리 정한 Node Group을 ASG로 확장·축소 | Pending Pod의 자원 요구사항에 맞는 EC2를 동적으로 생성 | Karpenter 기반으로 필요한 EC2를 AWS가 동적으로 생성 |
| 주요 설정 | 인스턴스 유형, 최소·최대 Node 수 | NodePool, 인스턴스 조건, Spot 정책 | NodePool, NodeClass, 허용 인스턴스 조건 |
| 운영 책임 | AWS가 Node Group을 관리하고, 사용자가 Cluster Autoscaler와 용량 정책 관리 | 사용자가 Karpenter 설치·IAM·업그레이드·장애 대응 | AWS가 Karpenter, Node, CNI, Load Balancing, Storage 등을 관리 |
| 비용 최적화 | 정해진 Node Group 범위에서 확장하므로 유휴 자원이 생길 수 있음 | 다양한 인스턴스와 Spot을 선택하고 불필요한 Node를 통합 가능 | Karpenter 방식의 Node 선택·통합을 AWS가 관리 |
| 제어 범위 | 높음 | 가장 높음 | 상대적으로 낮음 |
| Node 접근 | OS·AMI 선택 및 SSM 접근 가능 | Custom AMI 등 세부 설정 가능 | Bottlerocket 기반, SSH·SSM 직접 접근 불가 |
| 추가 비용 | EC2 비용 | EC2 비용 | EC2 비용 + Auto Mode 관리 수수료 |
| 적합한 경우 | 필요한 Node 사양이 고정적이고 직접 제어가 필요한 경우 | Kubernetes 운영 경험이 있고 세밀한 비용·Node 정책이 필요한 경우 | 운영 인력이 적고 Node와 Add-on 관리를 AWS에 위임하려는 경우 |

```yaml
Managed Node Group
→ 미리 만든 Node Group의 크기를 조절

Karpenter
→ Pod 요구사항을 보고 필요한 Node를 직접 선택·생성
→ Karpenter 자체는 사용자가 운영

EKS Auto Mode
→ Pod 요구사항을 보고 필요한 Node를 선택·생성
→ Karpenter와 주요 Cluster 구성요소를 AWS가 운영
```

Node 공급 방식으로 **EKS Auto Mode**를 사용한다.

```yaml
트래픽 증가
→ HPA가 Pod replica 증가
→ 기존 Node에 배치할 자원 부족
→ Pod가 Pending 상태
→ EKS Auto Mode가 Pod의 requests와 배치 조건 확인
→ 조건을 충족하는 EC2 Node 자동 생성
→ 새 Node에 Pod 배치
```

반대로 Pod가 감소하여 Node가 비면 EKS Auto Mode가 Pod를 다른 Node로 재배치하고 불필요한 Node를 제거한다.

EKS Auto Mode는 Karpenter 기반 Node Auto Scaling뿐 아니라 Node OS, 보안 패치, 로드밸런서, Pod 네트워크, EBS CSI 등의 구성요소를 AWS가 관리한다.

https://docs.aws.amazon.com/eks/latest/userguide/automode.html

LookDDak은 평균 96 RPS와 Peak 672 RPS의 차이가 크고, 이후 874 RPS까지 검증할 예정이다. 따라서 고정된 Node 수를 계속 유지하는 방식보다 Pod 수요에 따라 Node가 증감하는 방식이 적합하다.

단, Auto Mode에는 관리 비용이 추가되고 Node에 SSH·SSM으로 직접 접근할 수 없다. 따라서 Node 내부를 직접 변경해야 하는 요구가 생긴다면 Managed Node Group 또는 직접 관리하는 Karpenter를 다시 검토한다.

**Node 수는 고정하지 않는다.**

최소 Pod와 각 Pod의 resource request에 따라 필요한 Node가 자동으로 생성하는 방식을 사용한다. 

```yaml
Node가 수용해야 하는 최소 자원
= Σ(워크로드별 minReplicas × Pod resource requests)
+ Kubernetes 및 플랫폼 구성요소 자원
```

최대 Node 용량은 앞 단계의 HPA의 `maxRepicas`를 결정한 후 계산한다.

```yaml
Node Pool 최대 자원
= Σ(워크로드별 maxReplicas × Pod resource requests)
+ 시스템 여유 자원
```

#### ii. Node Pool 구분

최초 구성은 두 개의 Node Pool만 사용한다.

```yaml
general-purpose
   ├─ web-bff
   ├─ identity-api
   ├─ chat-api
   ├─ commerce-api
   ├─ fitting-api
   ├─ fitting-worker
   ├─ chat-ai
   ├─ vton-orchestrator
   ├─ body-image-validator
   ├─ price-crawler
   ├─ Argo CD
   └─ Prometheus, Grafana, Loki
```

EKS Auto Mode는 기본적으로 `system`과 `general-purpose` Node Pool을 제공한다.

- `system`: `CriticalAddonsOnly` Taint가 적용되어 클러스터 핵심 Add-on을 배치한다.
- `general-purpose`: 일반 애플리케이션을 실행하며 C·M·R 계열, 5세대 이상, AMD64 On-Demand 인스턴스를 사용한다.
    
    https://docs.aws.amazon.com/eks/latest/userguide/set-builtin-node-pools.html
    

**처음부터 AI 전용 Node Pool을 생성하지 않는다.**

| 워크로드 | 주요 처리 |
| --- | --- |
| `chat-ai` | 외부 LLM 호출과 Streaming |
| `vton-orchestrator` | SQS 소비와 외부 VTON API 조율 |
| `body-image-validator` | 로컬 이미지 검증·배경 제거 |

현재 AI 워크로드는 위와 같은데, `chat-ai`와 `vton-orchestrator`는 직접 대규모 모델을 추론하기보다 외부 서비스를 호출하는 오케스트레이션 성격이 강하므로 GPU Node가 필요하지 않다.

V3에서도 AI 모델의 GPU 추론은 EKS 내부가 아니라 외부 서버리스 GPU 플랫폼인 Modal에서 수행한다. EKS의 `chat-ai`와 `vton-orchestrator`는 Modal 호출, Streaming, SQS 메시지 처리 및 결과 전달을 담당하는 오케스트레이션 워크로드이므로 EKS GPU Node가 필요하지 않다. 

`body-image-validator`도 현재 CPU 기반으로 실행하므로 초기에는 모든 AI 워크로드를 `general-purpose` Node Pool에 배치한다. 추후 GPU 추론을 EKS 내부로 이전하거나 CPU·메모리 자원 경합이 확인될 때만 별도 AI Node Pool을 검토한다.

워크로드는 모두 On-Demand Node에서 실행한다.

| Node Pool | 역할 | 구매 방식 |
| --- | --- | --- |
| `system` | CoreDNS 등 클러스터 핵심 구성요소 | On-Demand |
| `general-purpose` | LookDDak의 모든 애플리케이션 Pod | On-Demand |

#### iii. Pod 배치 정책

| Kubernetes 기능 | 역할 |
| --- | --- |
| `nodeSelector` | 특정 label이 있는 Node에 Pod 배치 |
| Node Affinity | 특정 Node를 필수 또는 우선 선택 |
| Taint/Toleration | 허용된 Pod만 특정 Node에 배치 |
| Pod Anti-Affinity | 같은 워크로드 Pod끼리 서로 다른 Node에 배치 |
| Topology Spread Constraints | Pod를 Node와 AZ에 균등하게 분산 |
| PriorityClass | 자원이 부족할 때 중요한 Pod를 우선 배치 |
1. **기본 배치**
    
    
    | 워크로드 | Node Pool | 용량 방식 |
    | --- | --- | --- |
    | Kubernetes 핵심 Add-on | `system` | On-Demand |
    | 모든 LookDDak Deployment | `general-purpose` | On-Demand |
    | `price-crawler` | `general-purpose` | On-Demand, 추후 Spot 검토 |
    | Argo CD·관측 도구 | `general-purpose` | On-Demand |
    
    현재 애플리케이션 이미지와 AI 라이브러리는 AMD64 환경을 기준으로 검증됐으므로 Pod와 Node Pool은 `amd64`로 시작한다.
    

1. **동일 워크로드 Pod를 AZ에 분산**
    
    모든 Deployment는 최소 2개의 Pod를 사용하므로 두 Pod가 같은 Node나 AZ에 몰리지 않게 한다.
    
    ```yaml
    topologySpreadConstraints:
      - maxSkew: 1
        minDomains: 2
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app.kubernetes.io/name: commerce-api
    
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app.kubernetes.io/name: commerce-api
    ```
    
    | 분산 단위 | 정책 | 이유 |
    | --- | --- | --- |
    | AZ | `DoNotSchedule` | 두 Pod가 같은 AZ에 몰려 AZ 장애로 동시에 중단되는 것을 방지 |
    | Node | `ScheduleAnyway` | 서로 다른 Node를 우선하되 일시적인 용량 부족으로 전체 배포가 막히는 것은 방지 |
    | `maxSkew` | 1 | AZ·Node별 동일 워크로드 Pod 수 차이를 1 이내로 유지 |
    | `minDomains` | 2 | 최소 두 AZ를 분산 기준으로 사용 |
    
    *LookDDak은 HPA에 따라 동일 워크로드의 replica가 2개 이상으로 증가하므로, 같은 Pod의 배치를 절대적으로 분리하는 Pod Anti-Affinity보다 AZ·Node별 Pod 수를 균등하게 조정할 수 있는 Topology Spread Constraints를 사용한다. 
    
    Node 기준 Anti-Affinity까지 동시에 적용할 경우 같은 워크로드의 Pod는 반드시 서로 다른 Node에서 실행돼야 하므로 현재 트래픽 구조에 따라 Node 수를 과도하게 늘릴 위험성이 존재한다.
    

1. **PriorityClass**
    
    Node 확장이 완료되기 전 자원이 부족한 순간에는 사용자 요청을 처리하는 Pod를 Worker와 Batch보다 우선한다.
    
    | PriorityClass | 적용 워크로드 | 상대 우선순위 |
    | --- | --- | --- |
    | `lookddak-online` | `web-bff`, 모든 API, `chat-ai`, `vton-orchestrator`, `body-image-validator` | 높음 |
    | `lookddak-worker` | `fitting-worker` | 중간 |
    | `lookddak-batch` | `price-crawler` | 낮음 |
    
    Crawler는 중단 후 다시 실행할 수 있고, `fitting-worker`는 SQS가 작업을 보존한다. 반면 API Pod가 실행되지 않으면 사용자 요청이 즉시 실패하므로 API와 실시간 처리 워크로드에 더 높은 우선순위를 부여한다.
    
    https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/
    

#### iv. PDB 및 Node 교체

*PDB: `PodDisruptionBudget`의 약자로, Node 점검·교체·축소처럼 Kubernetes가 계획적으로 Pod를 이동시킬 때, 동시에 중단할 수 있는 Pod 수를 제한하는 정책

EKS Auto Mode의 Node 교체·축소 과정에서 동일 워크로드의 Pod가 동시에 중단되지 않도록, 각 Deployment에 PDB를 추가한다.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 1
```

Auto Mode가 Node를 통합하거나 교체할 때 동시에 두 Pod를 종료하지 않도록 하기 위해서 1로 지정한다.

#### v. 최종 Node 및 Scheduling 설계

| 구분 | 결정 |
| --- | --- |
| Node 공급 | EKS Auto Mode |
| Node 수 | 고정하지 않고 Pod requests에 따라 자동 증감 |
| 기본 Node Pool | `system`, `general-purpose` |
| AI 전용 Pool | 초기에는 만들지 않음 |
| GPU Node | 사용하지 않음 |
| CPU 아키텍처 | AMD64 |
| Prod 용량 방식 | On-Demand |
| Spot | 안정성 검증 후 Batch·Worker부터 검토 |
| 애플리케이션 배치 | 모두 `general-purpose` |
| AZ 분산 | 최소 2개 AZ, `DoNotSchedule` |
| Node 분산 | `ScheduleAnyway` |
| Pod Anti-Affinity | 중복 적용하지 않음 |
| Pod 우선순위 | Online → Worker → Batch |
| Node Pool 최대 용량 | HPA `maxReplicas`와 비용 검증 후 설정 |

```yaml
결정해야 하는 항목
├─ Pod 최소·최대 수
├─ Pod별 CPU·Memory requests
├─ 사용할 AZ
├─ On-Demand·Spot 여부
├─ AMD64·ARM64
└─ NodePool이 공급할 수 있는 전체 자원 상한

EKS Auto Mode가 결정
├─ 필요한 Node 수
├─ 적절한 EC2 인스턴스 크기
├─ Node 생성 시점
└─ 유휴 Node 제거 시점
```

최소 Node 수는 Pod의 `requests` 합계가 최소 Node 용량을 결정하며, 어떤 조합의 Node를 사용할지도 Auto Mode가 Pod의 request, AZ 분산 조건, 사용 가능한 EC2 용량 등을 보고 결정한다.

현재 설계에서는 운영 Deployment를 최소 2 Pods로 두고 다음처럼 AZ 분산을 강제한다. 따라서 최소 2개 AZ에 Pod를 분산해야 하므로, 애플리케이션을 실행하는 Node도 결과적으로 최소 2개 AZ에 공급된다.

### 3-8. 권한 및 Secret

#### i. 사용자 및 CI/CD 접근 권한

1. **사람의 EKS 접근**
    
    IAM 사용자나 `aws-auth` ConfigMap을 직접 관리하지 않고, IAM Role을 **EKS Access Entry**로 등록한 뒤 Kubernetes RBAC와 연결한다.
    
    AWS는 Access Entry를 통해 IAM 주체를 EKS에 인증하고, Kubernetes RBAC로 권한을 부여할 수 있도록 지원한다.
    
    https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html
    
    https://kubernetes.io/docs/reference/access-authn-authz/rbac/
    
    | 접근 주체 | dev 클러스터 | prod 클러스터 |
    | --- | --- | --- |
    | 클라우드 담당자 | 전체 관리 | 전체 관리 |
    | FE·BE·AI 개발자 | 관련 Namespace 조회, 로그 확인 | 조회·로그 확인만 |
    | Argo CD | 애플리케이션 리소스 변경 | 애플리케이션 리소스 변경 |
    | GitHub Actions | 접근하지 않음 | 접근하지 않음 |
    
    개발자의 기본 권한에서는 다음 작업을 제외한다.
    
    - Secret `get/list/watch`
    - `pods/exec`
    - `pods/portforward`
    - RoleBinding 및 ServiceAccount 변경
    - 운영 Deployment 직접 수정
    
    Kubernetes의 기본 `view` 역할은 Secret 읽기를 포함하지 않지만, `edit` 역할은 Secret 접근과 ServiceAccount 사용을 통해 권한 상승이 가능하다. 따라서 개발자에게 광범위한 `edit` 권한을 주지 않고, 조회·로그 확인용 Role을 별도로 정의한다.
    
    https://kubernetes.io/docs/concepts/security/rbac-good-practices/
    
    **운영 환경 변경은 사람이 직접 `kubectl apply` 하는 방식이 아니라 Argo CD를 통해 수행**한다. 
    

1. **Github Actions 권한**
    
    GitHub Actions에는 AWS Access Key를 저장하지 않고, GitHub OIDC로 임시 IAM Role 발급하는 인증 방식을 유지한다.
    
    - ECR 로그인
    - 지정된 ECR Repository에 이미지 push
    - 필요한 경우 이미지 태그·Digest 조회
    - 배포 저장소의 이미지 태그 변경
    
    GitHub Actions에는 EKS Access Entry와 `kubectl` 권한을 주지 않는다.
    
    ```yaml
    GitHub Actions
      1. 테스트 및 이미지 빌드
      2. OIDC로 임시 AWS 권한 발급
      3. ECR 이미지 Push
      4. 배포 저장소 이미지 태그 변경
      5. Argo CD가 EKS에 반영
    ```
    

#### ii. 워크로드별 ServiceAccount 및 AWS IAM

Namespace에 하나의 공용 IAM Role을 부여하지 않고, **워크로드마다 별도의 ServiceAccount**를 만든다. 

*NS별로 권한을 부여하면 한 NS에 여러 워크로드가 섞여있는 경우 세 워크로드가 권한을 모두 갖게 된다.

```yaml
ex. 
lookddak-fitting
├─ fitting-api
├─ fitting-worker
└─ vton-orchestrator
```

| 워크로드 | 필요한 AWS 권한 예시 |
| --- | --- |
| `fitting-api` | S3 이미지 업로드·조회 |
| `fitting-worker` | SQS 요청 전송·결과 수신 |
| `vton-orchestrator` | SQS 소비·전송, S3 조회, Secret 조회 |

위와 같이 같은 NS라도 워크로드별로 필요한 NS 권한은 다르다.

따라서 다음과 같은 구조를 취한다.

```yaml
Deployment/Job
  → 전용 Kubernetes ServiceAccount
  → EKS Pod Identity Association
  → 전용 IAM Role
  → 허용된 AWS 리소스만 접근
```

*EKS Pod Identity Association — 특정 Kubernetes ServiceAccount를 특정 AWS IAM Role과 연결하는 AWS 측 설정

| 워크로드 | ServiceAccount | 필요한 AWS 권한 |
| --- | --- | --- |
| `web-bff` | `web-bff-sa` | 자체 Secret 조회, 필요 시 최소 S3 접근 |
| `identity-api` | `identity-api-sa` | 자체 Secret 조회, 전신 이미지 S3 경로 접근 |
| `commerce-api` | `commerce-api-sa` | DB Secret 조회 |
| `chat-api` | `chat-api-sa` | DB 등 자체 Secret 조회 |
| `chat-ai` | `chat-ai-sa` | 외부 LLM API Key 조회 |
| `fitting-api` | `fitting-api-sa` | DB 등 자체 Secret 조회 |
| `fitting-worker` | `fitting-worker-sa` | 요청 SQS 전송, 응답 SQS 소비, 자체 Secret 조회 |
| `vton-orchestrator` | `vton-orchestrator-sa` | 요청 SQS 소비, 응답 SQS 전송, VTON API Secret 조회 |
| `body-image-validator` | `body-image-validator-sa` | 필요한 AI API Secret만 조회 |
| `price-crawler` | `price-crawler-sa` | 원칙적으로 AWS 권한 없음 |

구체적으로 SQS 권한도 queue별, 동작별로 분리한다.

- `fitting-worker`
    - Request Queue: `sqs:SendMessage`
    - Response Queue: `ReceiveMessage`, `DeleteMessage`, `ChangeMessageVisibility`, `GetQueueAttributes`
    
- `vton-orchestrator`
    - Request Queue: `ReceiveMessage`, `DeleteMessage`, `ChangeMessageVisibility`, `GetQueueAttributes`
    - Response Queue: `sqs:SendMessage`
    

이렇게 해야 `vton-orchestrator`가 침해되더라도 Commerce나 Identity Secret 권한까지 읽거나 다른 SQS Queue를 조작할 수 없다. Pod마다 필요한 권한만 부여하는 최소 권한 원칙을 유지한다.

https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html

IAM Policy는 다음 기준을 적용한다.

- `Resource: "*"` 사용 최소화
- SQS Queue ARN, Secret ARN, S3 Bucket 및 Prefix를 구체적으로 지정
- 고객 관리형 KMS Key를 사용하면 해당 Key의 `kms:Decrypt`만 허용
- 애플리케이션이 Node IAM Role의 권한을 사용하지 않도록 구성

#### iii. 시크릿 관리기법 전환(Secret Manager VS Vault)

현재 서비스의 Secret 종류는 다음과 같다.

| Secret | 특성 | 필요한 기능 |
| --- | --- | --- |
| DB 계정·비밀번호 | 장기 정적 자격 증명 | 저장, 주기적 Rotation |
| JWT 서명키 | 애플리케이션 공용 암호키 | 버전 관리, 중첩 Rotation |
| LLM API Key | 외부 제공자가 발급한 정적 값 | 저장, 수동 Rotation |
| VTON API Key | 외부 제공자가 발급한 정적 값 | 저장, 수동 Rotation |
| Webhook 검증 Secret | 외부 제공자와 공유하는 정적 값 | 저장, 중첩 Rotation |
| AWS 접근 권한 | 임시 자격 증명 | EKS Pod Identity로 해결 |
| DB Endpoint·SQS URL 등 | Secret이 아닌 설정값 | Parameter Store 또는 ConfigMap |

현재 LookDDak의 Secret은 대부분 외부 제공자가 발급한 **정적 API Key 또는 애플리케이션 암호키**다. Vault의 가장 큰 강점인 **동적 자격 증명이 당장 필요한 대상은 DB 계정 정도**다.

**Secret Manager VS Vault**

| 비교 기준 | AWS Secrets Manager | HashiCorp Vault |
| --- | --- | --- |
| 기본 성격 | AWS 관리형 Secret 저장소 | 독립적인 Secret 관리 플랫폼 |
| 적합한 범위 | AWS 중심 워크로드 | 멀티클라우드·온프레미스·복수 플랫폼 |
| 정적 Secret 저장 | 지원 | KV Secrets Engine으로 지원 |
| 동적 DB 계정 | DB Rotation 중심 | 워크로드별 단기 DB 계정을 동적으로 생성·회수 가능 |
| AWS 임시 권한 | Pod Identity·IAM과 직접 연동 | AWS Secrets Engine으로 임시 자격 증명 발급 가능 |
| Kubernetes 인증 | Pod Identity + IAM | Kubernetes ServiceAccount로 Vault 로그인 |
| Pod 전달 | ASCP + Secrets Store CSI | Vault Agent Injector 또는 Vault CSI Provider |
| 고가용성 | AWS가 관리 | Vault 서버·Raft Quorum·Load Balancer를 팀이 관리 |
| 백업·복구 | AWS가 서비스 내구성 관리, Multi-Region 복제 지원 | Raft Snapshot, 복구 절차 및 DR 구성을 팀이 관리 |
| 감사 로그 | CloudTrail에 API 호출 기록 | Audit Device를 직접 구성·보관 |
| Rotation | AWS 서비스 연동 또는 Lambda 기반 | Lease와 Secrets Engine 기반의 동적 Rotation에 강점 |
| 비용 구조 | Secret 수와 API 호출량 기준 | Community는 라이선스 비용이 없지만 서버·스토리지·LB·운영 비용 발생 |
| 장애 영향 | AWS 관리형 서비스 의존 | Vault가 중단되면 Secret을 새로 읽는 Pod와 신규 배포에 영향 |

https://developer.hashicorp.com/vault/docs/internals/high-availability

https://developer.hashicorp.com/vault/docs/concepts/integrated-storage

- 현재 구조는 여러 워크로드가 같은 BE 이미지와 DB 구조를 공유하므로 워크로드별 동적 DB 계정이 필요하지 않아 Vault가 부적합하다고 판단한다.
- Vault는 Multi-cloud와 같은 AWS 외부 GPU 환경, 다른 클라우드를 사용할 경우 Vault의 플랫폼 독립성이 유리해질 수 있다.

따라서 현재는 Vault의 장점을 챙길 수 있는 구조보다는 Secret Manger만으로 충분히 시크릿 관리를 해결할 수 있을 것으로 보인다.

```yaml
AWS 임시 권한
→ EKS Pod Identity

Secret 저장·Rotation
→ Secrets Manager

감사
→ CloudTrail

Pod 전달
→ ASCP + Secrets Store CSI Driver
```

다만 모든 값을 Secret Manager로 관리하지는 않고, 비교적 덜 민감한 값은 ConfigMap을 사용해 관리한다.

| 정보 | 저장 위치 |
| --- | --- |
| DB 비밀번호 | Secrets Manager |
| JWT 서명키 | Secrets Manager |
| OAuth Client Secret | Secrets Manager |
| LLM·VTON API Key | Secrets Manager |
| Webhook 검증 Secret | Secrets Manager |
| DB Endpoint·Port | ConfigMap |
| S3 Bucket 이름 | ConfigMap |
| SQS Queue URL | ConfigMap |
| 외부 API Base URL | ConfigMap |
| Timeout·Feature Flag | ConfigMap |
| AWS Access Key | 저장하지 않고 Pod Identity 사용 |

#### iv. Secret의 Pod 전달 방식

```yaml
Secrets Manager
  → 워크로드별 EKS Pod Identity
  → ASCP
  → Secrets Store CSI Driver
  → Pod 내부 메모리 볼륨에 파일 마운트
```

AWS는 **ASCP(AWS Secrets and Configuration Provider)와 Secrets Store CSI Driver**를 이용해 Secrets Manager 또는 Parameter Store 값을 EKS Pod에 파일로 마운트하는 방식을 지원한다. Pod Identity와 IAM Policy를 이용하면 각 Pod가 자신의 Secret만 조회하도록 제한할 수 있다.

https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html

- Secrets Store CSI Driver — K8s community에 서 관리하는 표준 plugin. 외부 시크릿 서비스들의 데이터를 K8s 파일 시스템 볼륨 형태로 변환해 pod에 직접 꽂아줌
- ASCP — AWS가 제공하는 전용 plugin으로, CSI Driver가 보낸 요청을 받아, 파드의 IAM 권한(IRSA 또는 EKS Pod Identity)을 이용해 **AWS Secrets Manager**나 **Systems Manager Parameter Store**에 안전하게 접근한 뒤 실제 데이터를 가져옴

다음의 기본 정책을 따른다.

- Secret은 환경변수보다 파일로 마운트한다.
- Secrets Manager 값을 Kubernetes Secret으로 복제하지 않는다.
- 각 워크로드는 자기 Secret만 마운트한다.
- GitOps 저장소에는 비밀번호나 API Key의 실제 값을 저장하지 않고, “외부 Secret 저장소에서 어떤 Secret을 가져올 것인지”에 대한 참조 정보만 저장한다.

#### v. Rotation·감사·GitOps 노출 방지

1. Rotation
    
    
    | Secret | 적용 정책 |
    | --- | --- |
    | DB 비밀번호 | 30일, 연결 재생성 검증 후 자동 Rotation |
    | LLM·VTON API Key | 제공자 지원 범위에서 최대 90일 수동 Rotation |
    | OAuth Secret | 제공자 정책에 따라 교체 |
    | JWT 서명키 | 현재 키와 이전 키를 함께 검증하는 중첩 Rotation |
    | Webhook Secret | 제공자가 지원하면 기존·신규 키를 일정 기간 함께 허용 |
    | 유출 의심 Secret | 주기와 관계없이 즉시 교체 |
    
    *RDS Secret을 제외한 나머지는 담당 파트가 다 있으므로 자동 rotation을 적용시키지 않는다
    

1. 감사
    - `GetSecretValue`
    - `PutSecretValue`
    - `RotateSecret`
    - `DeleteSecret`
    - `AccessDenied`
    - 비정상적인 대량 조회
    
    를 CloudTrail과 CloudWatch에서 감시한다. Secrets Manager API 호출은 CloudTrail 관리 이벤트로 기록된다.
    
    https://docs.aws.amazon.com/secretsmanager/latest/userguide/monitoring-cloudtrail.html
    

1. GitOps 노출 방지
    - Helm `values.yaml`에 Secret 값을 저장하지 않는다.
    - Base64로 인코딩한 Kubernetes Secret도 Git에 저장하지 않는다.
    - ArgoCD에는 Secret 값 조회 권한을 주지 않는다.
    - Git에는 Secret의 이름, 경로, 마운트 위치만 저장한다.
    - GitHub Secret Scanning 또는 `gitleaks`로 PR을 검사한다.
    - Secret이 발견된 커밋은 값을 지우는 것으로 끝내지 않고 즉시 Rotation한다.
    - 하나의 Secret에는 하나의 Source of Truth만 둔다.

## 4. K8s 배포 전략

<img width="2048" height="750" alt="image" src="https://github.com/user-attachments/assets/b656005f-366c-4607-b28c-32fc2c585a3c" />

*GitOps — “Git이 배포 상태의 기준이 된다”

<aside>
📌

ArgoCD의 역할

---

```yaml
Target State
= Git에 선언된 원하는 상태

Live State
= 현재 EKS에 실제로 적용된 상태

Sync
= Live State를 Target State와 같게 만드는 작업
```

Git의 원하는 상태와 실제 클러스터 상태를 지속해서 비교하고, 차이가 있으면 `OutOfSync`로 표시하거나 자동으로 수정

*실제 Pod를 만드는 것은 K8s의 Deployment controller 및 schedular

</aside>

#### 현재 CI/CD 구조

| 저장소 | PR CI | dev 배포 | prod 배포 | 현재 배포 대상 |
| --- | --- | --- | --- | --- |
| FE | 테스트·Docker Build | `develop`, `hotfix/**` | `main` | ECS Service |
| BE | 테스트·Docker Build | `develop`, `hotfix/**` | `main` | ECS Service |
| AI | 테스트·Docker Build | `develop`, `hotfix/**` | `main` | ECS Service |
| Crawler | 테스트·Docker Build | `develop`, `hotfix/**` | `main` | ECS Task Definition |
| CLOUD | Terraform Plan | 없음 | `main` | AWS 인프라 |

```yaml
main/develop Push
→ Docker Build 및 테스트
→ GitHub OIDC로 AWS Build Role 획득
→ ECR Push
→ 이미지 태그를 Digest로 조회
→ ECS Task Definition 생성
→ ECS Service 갱신
→ 배포 완료 또는 Circuit Breaker Rollback 확인
```

### 4-1. 기존 CI/CD와 GitOps 책임 분리

> 
> 
> 
> 기존 GitHub Actions의 테스트·Docker Build·ECR Push 구조는 유지한다.
> 
> ECS·SSM 배포 단계는 제거하고, ECR Image Digest를 GitOps 저장소에 반영하는 단계로 교체한다.
> 
> **EKS의 실제 변경은 Argo CD만 수행한다.**
> 

#### 배포 흐름

```yaml
애플리케이션 저장소
FE · BE · AI · Crawler
        │
        │ GitHub Actions
        ▼
테스트 및 Docker Build
        │
        ▼
ECR Image Push
        │
        ▼
Image Digest 조회
        │
        ▼
GitOps 저장소 변경 요청
        │
        │ Argo CD가 감지
        ▼
EKS Deployment·CronJob 변경
        │
        ▼
Kubernetes Rolling Update
```

https://argo-cd.readthedocs.io/en/stable/user-guide/ci_automation/

#### 구성요소 별 책임

| 구성요소 | V3 책임 |
| --- | --- |
| FE·BE·AI·Crawler GitHub Actions | 테스트, Docker Build, ECR Push, Digest 확인, GitOps 변경 요청 |
| CLOUD GitHub Actions | Terraform 검증·Plan·Apply |
| **GitOps 저장소** | EKS에 배포할 Kubernetes 목표 상태 보관 |
| **Argo CD** | GitOps 저장소와 EKS 상태 비교·동기화 |
| **Kubernetes** | Rolling Update, Replica 유지, Pod 복구 |
| Terraform | EKS, VPC, IAM, ECR, SQS 등 AWS 인프라 |

#### 유지하는 부분

- PR CI
    - BE: Gradle Test 및 Docker Build
    - FE: Unit Test, Playwright, Next.js Build
    - AI: Pytest·Lint 및 Docker Build
    - Crawler: Docker Test Stage

- Github OIDC 인증
    
    ```yaml
    GitHub Actions Build Role
    ├─ ECR 로그인
    ├─ 지정 Repository Image Push
    └─ ECR Image Digest 조회
    ```
    
    V2에서 Deploy role만 제거한다.
    

#### 변동되는 부분

```yaml
추가 대상
├─ ECR Image Digest 조회
├─ GitOps 저장소의 images.yaml 변경
└─ GitOps 변경 Commit 또는 PR 생성
```

GitHub Actions가 EKS까지 직접 배포하면 GitHub Actions와 Argo CD가 모두 Kubernetes 리소스를 변경하는 두 개의 배포 주체가 생긴다. Kubernetes 리소스는 하나의 관리 방법으로 일관되게 관리한다.

#### 워크로드 반영방식

실제 MSA로 코드를 분리하지 않으므로 하나의 BE Image가 여러 논리 워크로드에 사용된다. GitHub Actions는 논리 워크로드별로 이미지를 여러 번 Build하지 않는다.

```yaml
BE Image
├─ identity-api
├─ commerce-api
├─ chat-api
├─ fitting-api
└─ fitting-worker

AI Image
├─ chat-ai
├─ body-image-validator
└─ vton-orchestrator

FE Image
└─ web-bff

Crawler Image
└─ price-crawler
```

```yaml
BE Repository Commit
→ BE Image 1회 Build
→ ECR Push
→ BE Image Digest 1개 생성
→ GitOps의 images.be.digest 변경
```

**각 워크로드는 같은 Digest를 사용하되, Helm values에서 `runtimeRole`, 실행 명령, 환경변수, Resource, Probe를 다르게 지정**한다.

이 방식은 현재 Repository와 Image를 유지한다는 설계 원칙에 맞고, 동일 Commit에서 나온 논리 워크로드들이 서로 다른 버전으로 실행되는 문제도 방지한다.

### 4-2. GitOps 저장소 및 환경 구성

#### 1. GitOps Repo 생성

애플리케이션 저장소나 CLOUD 저장소에 Kubernetes Manifest를 함께 두지 않는다. 

```
KTB4-15th-GITOPS: EKS 내부 Kubernetes 목표 상태
```

https://argo-cd.readthedocs.io/en/stable/user-guide/ci_automation/

FE·BE·AI·Crawler 저장소에 각자 Manifest를 두면 다음 문제가 생긴다.

- 공통 Helm 표준이 저장소마다 복제됨
- Namespace 단위 전체 구성을 한곳에서 보기 어려움
- 하나의 BE Image가 여러 Namespace에 사용되는 관계를 관리하기 어려움
- dev에서 검증한 전체 배포 상태를 prod로 승격하기 어려움
- 애플리케이션 개발자가 Kubernetes 권한·NetworkPolicy까지 임의로 변경할 수 있음

LookDDak은 **실제 Repository 기준과 논리적 워크로드 기준이 다르기 때문에**, Kubernetes 배포 상태를 애플리케이션 Repository에 분산시키는 방식이 특히 맞지 않는다.
****

*GitOps Repo 구조

```yaml
KTB4-15th-GITOPS
│
├─ charts/                                  # 여러 환경·워크로드가 재사용하는 Helm Chart
│  │
│  ├─ lookddak-workload/                    # 워크로드 하나를 배포하는 공통 Chart
│  │  ├─ Chart.yaml                         # Chart 이름·버전·의존성
│  │  ├─ values.yaml                        # 워크로드 기본값
│  │  └─ templates/
│  │     ├─ deployment.yaml                 # 지속 실행 API·Worker
│  │     ├─ cronjob.yaml                    # price-crawler
│  │     ├─ service.yaml                    # ClusterIP Service
│  │     ├─ hpa.yaml                        # 워크로드별 Auto Scaling
│  │     ├─ pdb.yaml                        # 자발적 중단을 한 번에 1개로 제한
│  │     ├─ serviceaccount.yaml             # 워크로드별 Pod Identity
│  │     └─ secret-provider-class.yaml       # 외부 Secret 마운트 설정
│  │
│  └─ lookddak-domain/                      # Namespace 공통 정책용 Chart
│     ├─ Chart.yaml
│     ├─ values.yaml
│     └─ templates/
│        ├─ resource-quota.yaml              # 도메인 전체 자원 상한
│        ├─ limit-range.yaml                 # 기본 request·limit 정책
│        └─ network-policy.yaml              # 기본 차단 및 도메인 통신 정책
│
├─ environments/                            # 환경별 애플리케이션 Desired State
│  │
│  ├─ dev/                                  # EKS-dev 설정
│  │  ├─ images.yaml                        # Dev에서 사용할 공통 이미지 태그
│  │  │
│  │  └─ domains/                           # Namespace·도메인별 그룹
│  │     │
│  │     ├─ web/
│  │     │  ├─ domain.yaml                  # lookddak-web 공통 정책
│  │     │  └─ workloads/
│  │     │     └─ web-bff.yaml              # web-bff 배포 설정
│  │     │
│  │     ├─ identity/
│  │     │  ├─ domain.yaml                  # lookddak-identity 공통 정책
│  │     │  └─ workloads/
│  │     │     ├─ identity-api.yaml
│  │     │     └─ body-image-validator.yaml
│  │     │
│  │     ├─ commerce/
│  │     │  ├─ domain.yaml                  # lookddak-commerce 공통 정책
│  │     │  └─ workloads/
│  │     │     ├─ commerce-api.yaml
│  │     │     └─ price-crawler.yaml
│  │     │
│  │     ├─ chat/
│  │     │  ├─ domain.yaml                  # lookddak-chat 공통 정책
│  │     │  └─ workloads/
│  │     │     ├─ chat-api.yaml
│  │     │     └─ chat-ai.yaml
│  │     │
│  │     └─ fitting/
│  │        ├─ domain.yaml                  # lookddak-fitting 공통 정책
│  │        └─ workloads/
│  │           ├─ fitting-api.yaml
│  │           ├─ fitting-worker.yaml
│  │           └─ vton-orchestrator.yaml
│  │
│  └─ prod/                                 # EKS-prod 설정
│     ├─ images.yaml                        # Prod에서 사용할 승인된 이미지 태그
│     └─ domains/
│        ├─ web/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     └─ web-bff.yaml
│        ├─ identity/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ identity-api.yaml
│        │     └─ body-image-validator.yaml
│        ├─ commerce/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ commerce-api.yaml
│        │     └─ price-crawler.yaml
│        ├─ chat/
│        │  ├─ domain.yaml
│        │  └─ workloads/
│        │     ├─ chat-api.yaml
│        │     └─ chat-ai.yaml
│        └─ fitting/
│           ├─ domain.yaml
│           └─ workloads/
│              ├─ fitting-api.yaml
│              ├─ fitting-worker.yaml
│              └─ vton-orchestrator.yaml
│
├─ platform/                                # 특정 애플리케이션이 아닌 클러스터 공통 구성
│  ├─ dev/
│  │  ├─ observability/                     # Prometheus·Grafana·Loki
│  │  ├─ secrets-store-csi/                 # Secret CSI Driver 및 AWS Provider
│  │  └─ ingress/                           # 공유 ALB·Ingress 공통 설정
│  └─ prod/
│     ├─ observability/
│     ├─ secrets-store-csi/
│     └─ ingress/
│
└─ argocd/                                  # Argo CD가 무엇을 어디에 배포할지 정의
   ├─ projects/                             # Namespace·Repository 접근 범위
   ├─ dev/                                  # Dev Application·ApplicationSet
   └─ prod/                                 # Prod Application·ApplicationSet
```

https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/