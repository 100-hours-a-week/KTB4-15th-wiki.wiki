<h1>CNI 선택과 VPC IP 설계</h1>


## 1. 타 CNI vs VPC CNI, Cilium ENI

### 1-1. 패킷 전달 방식

| 분류 | 방식 | 원리 | 오버헤드 |
| --- | --- | --- | --- |
| 오버레이 | VXLAN / Geneve | Pod 패킷을 UDP로 감쌈 | 헤더 약 50바이트 |
|  | IP-in-IP | IP 패킷을 IP로 감쌈 | 헤더 20바이트 |
| 네이티브 라우팅 | Host-gw / BGP | 노드·라우터가 Pod 대역을 라우팅 | 없음 |
|  | **VPC 네이티브(ENI)** | Pod가 VPC IP를 직접 받음 | 없음 |

| CNI | 기본 방식 | VPC IP 직접 할당 |
| --- | --- | --- |
| Flannel | VXLAN | ✗ |
| Calico | IP-in-IP (VXLAN, BGP 선택) | ✗ |
| Antrea | Geneve | ✗ |
| **Amazon VPC CNI** | VPC 네이티브 | O |
| **Cilium (ENI 모드)** | VPC 네이티브 | O |
- AWS ENI IPAM을 구현한 CNI는 **VPC CNI와 Cilium(ENI 모드)뿐**이다. 다른 CNI는 클라우드별 IPAM을 기본 CNI에 맡기고 정책만 얹는 방식을 택한다.

### 1-2. 캡슐화·디캡슐화 오버헤드

**직접 비용**

- 헤더 추가 → MTU 감소(1500 기준 VXLAN 약 1450) → 큰 전송에서 패킷 수 증가.
- 노드마다 감싸고 푸는 CPU 처리.

**EKS에서의 구조적 문제**

| 문제 | 영향 |
| --- | --- |
| EKS Control Plane(AWS 관리 영역)이 오버레이 Pod IP로 라우팅 불가 | Admission Webhook(Envoy Gateway, External Secrets 등)·metrics-server 동작 불가 → `hostNetwork` 우회 필요 |
| NLB가 Pod IP를 대상으로 못 잡음 | `target-type: ip` 불가 → NodePort 경유 |
| VPC 리소스가 Pod를 노드 IP로 봄 | RDS에서 Pod 식별 불가 |

→ **오버레이 CNI의 문제는 성능보다 EKS 쪽에서 Pod가 보이지 않는 것** 이다. 그래서 VPC 네이티브 방식이 전제다.

### 1-3. 정책 엔진으로만 사용할 때의 문제점

다른 CNI를 VPC CNI 위에 **정책 전용**으로 얹는 구성 (IP·라우팅은 VPC CNI, 정책·관측은 다른 CNI).

| 구성 | 문제 |
| --- | --- |
| VPC CNI + Cilium 체이닝 | CNI 2개 운영. 체이닝 모드에서 Cilium 일부 기능 제한(버전별 확인) |
| VPC CNI + Calico policy-only | **오픈소스판에 DNS(FQDN) 정책·흐름 로그 없음** |

공통 문제:

1. **CNI가 둘이 된다**: EKS가 VPC CNI 애드온을 올릴 때마다 정책 엔진 호환성을 확인해야 한다.
2. **장애 지점이 나뉜다**: "라우팅 문제인지, 정책 문제인지"부터 분리해야 한다.
3. **벤더 종속이 남는다**: IP·라우팅은 여전히 AWS 전용 VPC CNI. 클러스터 이전 시 CNI 구성을 다시 짠다.

---

## 2. VPC IP 고갈 문제

### 2-0. 증상과 원인

- 증상: 새 Pod가 `ContainerCreating`에서 IP 할당 실패. HPA가 늘려도 Pod가 뜨지 않음. 롤링 배포 중 신·구 Pod가 동시에 떠서 일시적으로 IP가 크게 필요.

| 원인 | 내용 |
| --- | --- |
| 서브넷 IP 부족 | 서브넷 CIDR에 남은 IP 없음 |
| **노드당 IP 한도** | 인스턴스 타입별 ENI 수 × ENI당 IP 수 → 서브넷에 IP가 남아도 그 노드엔 못 띄움 |
| Warm Pool 낭비 | 빠른 할당을 위해 노드마다 미리 잡아 둔 IP가 서브넷을 소모 |

**노드당 Pod 수 (Prefix Delegation 없음)**

```
최대 Pod = ENI 수 × (ENI당 IP 슬롯 − 1) + 2
```

- 슬롯 1개는 ENI 자신의 주소(Primary IP)라 Pod에 줄 수 없다. +2는 노드 IP를 그대로 쓰는 Pod.
- 식의 출처: AWS가 EKS AMI의 `maxPods` 기본값을 정하는 공식. `+2`는 VPC CNI 환경에서 노드 IP를 그대로 쓰는(`hostNetwork`) `aws-node`, `kube-proxy`.
- DaemonSet(Cilium, Fluent Bit, node-exporter 등)이 먼저 자리를 차지하므로 앱 자리는 더 적다.

**우리 구성(Cilium ENI + 보조 CIDR Pod 서브넷)의 식**

```
최대 Pod ≈ (ENI 수 − 1) × (ENI당 IP 슬롯 − 1) × (Prefix Delegation이면 16) + hostNetwork Pod 수
```

- eth0은 노드 서브넷(기본 CIDR)에 있어 Pod에 쓰지 않으므로 ENI 1개가 빠진다.

**ENI 부착 방식**: CNI(Cilium Operator)가 AWS API로 ENI 생성 → 노드에 부착(재부팅 없음) → IP·prefix 할당 → Pod에 배정. ENI와 Private IP는 무료. 대신 서브넷 IP와 EC2 API 호출 한도를 소모한다. Operator에 IRSA로 ENI 권한을 준다.

### 2-1. Prefix Delegation

**동작**

1. CNI가 EC2 API로 ENI에 /28 블록을 요청
2. AWS가 서브넷에서 16단위로 정렬된 연속 블록을 찾아 ENI에 부착
3. CNI가 블록 안 IP를 Pod에 배정
4. 블록 안 IP가 전부 비면 블록째 반납

**효과**

|  | 슬롯당 | t3.medium Pod용 IP |
| --- | --- | --- |
| 없음 | 1개 | 3 × 5 × 1 = 15 |
| 사용 | 16개 | 3 × 5 × 16 = 240 |

→ IP가 병목에서 빠지고, 노드당 Pod 수는 **kubelet `maxPods`와 CPU·메모리 requests**가 정한다. IP 할당도 빨라져 급증 대응에 유리하다.

**대가와 대응**

| 대가 | 대응 |
| --- | --- |
| 노드마다 최소 16개씩 잡음 (작은 서브넷에서 낭비) | Pod 전용 큰 서브넷 |
| 연속 /28 블록 필요 → 서브넷이 파편화되면 할당 실패(`InsufficientCidrBlocks`) | **Pod 전용 서브넷**(개별 IP가 섞이지 않음) + 서브넷 CIDR 예약(prefix) |
| 블록이 다 비어야 반납 | 축소 후 IP 회수가 늦을 수 있음을 감안 |

쓰지 않으면: 노드당 Pod 수가 IP 한도에 묶여 노드가 더 필요하다. 이때 kubelet `maxPods`를 IP 한도에 반드시 맞춰야 한다. `maxPods`가 더 크면 Pod가 배치된 뒤 IP를 못 받고 멈추고(ContainerCreating), Pending이 아니라 Cluster Autoscaler가 노드를 늘리지 않는다.

→ **결정: 사용한다.** 

### 2-2. 보조 CIDR

VPC의 기본 CIDR은 바꿀 수 없지만 **보조 CIDR은 추가**할 수 있다.

```
VPC
 ├─ 기본 CIDR 10.20.0.0/16   → 노드, RDS, LB, VPC Endpoint
 └─ 보조 CIDR 100.64.0.0/16  → Pod 전용 서브넷 → CNI가 Pod ENI를 여기에 생성
```

- 추가하면 VPC 라우팅 테이블에 `local` 경로가 자동으로 생겨 VPC 안 리소스와 바로 통신한다.

**→ 결정: 처음부터 보조 CIDR에 Pod 전용 서브넷을 둔다.**

| 근거 | 내용 |
| --- | --- |
| 대역 분리 | 노드·인프라(기본 CIDR)와 Pod(보조 CIDR)가 대역부터 분리 → Flow Logs·SG·장애 분석에서 `100.64.x.x` = Pod로 바로 구분 |
| 기본 CIDR 보존 | Pod 증가가 노드·RDS·LB·Endpoint IP를 잠식하지 않는다 |
| Prefix Delegation과 궁합 | Pod 전용 대역에 개별 IP가 섞이지 않아 `/28` 연속 블록 확보 (파편화 방지) |
| 확장 | Pod 대역 부족 시 보조 CIDR을 하나 더 추가해 서브넷만 늘리면 됨 |
| 운영 중 전환 회피 | 운영 중 Pod 대역을 바꾸면 노드 교체가 필요 → 클러스터 생성 시점에 결정 |

**단점과 대응**

| 단점 | 대응 |
| --- | --- |
| 노드 eth0을 Pod에 못 써서 ENI 1개 분량 손실 | Prefix Delegation으로 상쇄 |
| CIDR 기반 규칙 수정 필요 | 규칙은 **SG 참조 방식**으로 작성 |
| VPC 밖 연결 시 대역 충돌 | **환경별 다른 대역**: prod `100.64.0.0/16`, dev `100.65.0.0/16`. 피어링 시 경로 추가 |
| 설정 지점 증가 | Cilium 서브넷 필터·Pod ENI SG를 Terraform·Helm values로 코드화 |

### 2-3. Pod 전용 서브넷 (노드와 분리)

```
노드
 ├─ eth0 (노드 서브넷 10.20.x.x)    → 노드 전용, Pod에 쓰지 않음
 ├─ eth1 (Pod 서브넷 100.64.x.x)    → Pod용 (노드 기동 시 CNI가 부착)
 └─ eth2 (Pod 서브넷 100.64.x.x)    → Pod 증가 시 추가
```

- ENI는 같은 AZ면 다른 서브넷의 ENI도 붙일 수 있다 → 노드 하나가 노드 서브넷과 Pod 서브넷에 걸친다.
- Pod가 하나라도 뜨는 노드는 **ENI 최소 2개**. ENI는 무료라 비용은 없다.
- 노드 서브넷은 노드당 IP 1개만 쓰므로 작아도 된다.

### 2-4. 결론: VPC 서브넷 구조

원칙:

1. **노드·인프라는 기본 CIDR, Pod는 보조 CIDR의 전용 서브넷** (AZ별).
2. Prefix Delegation 사용, Pod 서브넷에 prefix용 CIDR 예약.
3. Pod ENI에는 전용 SG를 붙이고, RDS 등은 그 SG를 참조해 허용. 서비스별 세부 통제는 NetworkPolicy.
4. Pod 대역이 부족해지면 보조 CIDR 추가(또는 예약 대역에 서브넷 추가).
5. 장기적으로 IPv6 클러스터 검토 (EKS IP 체계는 생성 후 변경 불가 → 새 클러스터 전환).

**prod VPC (AZ: a, c — 현재 V2와 동일)**

| CIDR | 용도 | AZ a | AZ c | 크기 | 비고 |
| --- | --- | --- | --- | --- | --- |
| 기본 `10.20.0.0/16` | public (NAT, 필요 시 공개 LB) | 10.20.1.0/24 | 10.20.2.0/24 | 기존 | NAT Gateway AZ별 1개 (현재 c에만 1개) |
|  | private-db (RDS) | 10.20.11.0/24 | 10.20.12.0/24 | 기존 |  |
|  | private-app (V2 ECS) | 10.20.21.0/24 | 10.20.22.0/24 | 기존 | ECS 종료 후 제거 |
|  | **private-node** (EKS 노드, internal NLB, Interface Endpoint, EKS Control Plane ENI) | 10.20.31.0/24 | 10.20.32.0/24 | /24 (약 250) | 노드당 IP 1개 |
| 보조 `100.64.0.0/16` | **private-pod** (Pod 전용) | **100.64.0.0/18** | **100.64.64.0/18** | /18 (약 16,000) | Prefix Delegation, CIDR 예약 |
|  | 예약 (3번째 AZ, 추가 Pod 서브넷) | 100.64.128.0/17 |  |  | 미사용 |

**dev VPC**: 기본 `10.30.0.0/16`에 같은 구조, 보조 `100.65.0.0/16`에 Pod 서브넷 (`100.65.0.0/18`, `100.65.64.0/18`).

**라우팅**

| 서브넷 | 기본 경로 |
| --- | --- |
| public | IGW |
| private-node, private-pod | 같은 AZ의 NAT Gateway (외부 API·크롤링) |
| private-db | 외부 경로 없음 |
- 보조 CIDR은 VPC `local` 경로에 자동 포함 → Pod ↔ 노드·RDS·Endpoint 통신에 별도 경로 불필요.
- Pod → 인터넷은 노드 IP로 SNAT 후 NAT Gateway (기본 동작).
- AWS API 트래픽은 VPC Endpoint로 (S3 Gateway, SQS·SSM·ECR·STS Interface).

**Cilium 설정 방향**

- IPAM `eni`, native routing
- Pod ENI는 Pod 서브넷에만 생성 (서브넷 태그·필터)
- 첫 ENI(eth0)는 Pod에 사용하지 않음
- Prefix Delegation 활성화, Warm Pool(사전 할당) 조정
- kubelet `maxPods` 명시

**모니터링**

- 서브넷별 사용 IP, 노드별 할당 IP를 Prometheus로 수집 → **80%에서 알림**
- HPA `maxReplicas`, 롤링 `maxSurge`로 동시 증가 상한 관리

```
필요 Pod IP ≈ Σ(워크로드 maxReplicas) × 롤링 여유(1.25~1.5)
            + 노드 수 × 16(Prefix 최소 단위) + 시스템 Pod + 여유
```

---

## 3. VPC CNI vs Cilium ENI

### 3-0. 같은 점

| 항목 | 이유 |
| --- | --- |
| Pod IP 할당 | 둘 다 ENI에서 VPC IP (네이티브) |
| IP 고갈·노드당 Pod 한도 | 둘 다 동일하게 겪음 |
| Prefix Delegation, Pod 서브넷 분리 | 둘 다 같은 방식으로 대응 |
| 성능 | 둘 다 캡슐화 없음, 우리 규모에서 차이 없음 |

### 3-1. 구현 차이

| 역할 | VPC CNI | Cilium ENI |
| --- | --- | --- |
| Pod 통신 | 리눅스 라우팅 (라우팅 테이블 + iptables) | eBPF (맵 조회 후 바로 전달) |
| Service 처리 | kube-proxy (iptables) | eBPF (kube-proxy 대체 가능) |
- 리눅스 라우팅은 커널 일반 경로(라우팅 테이블 조회 → iptables 체인)를 거치고, 규칙이 많을수록 느려진다. eBPF는 인터페이스에 붙은 프로그램이 해시 맵 한 번으로 라우팅·Service·정책을 판단한다.
- Service 수십 개 규모에서는 체감 차이가 없다. kube-proxy 대체는 dev 검증 후 결정한다.

### 3-2. FQDN egress (VTON)

**요구**

- vton-orchestrator는 **사용자 전신 사진을 외부 VTON API로 보낸다**(Outbound). 결과는 VTON이 Webhook으로 돌려준다(Inbound).
- Outbound: 침해 시 임의 목적지로 사진이 유출되지 않도록 **허용 도메인으로만** 나가게 해야 한다. 현재 V2는 모든 Task가 `443 → 0.0.0.0/0`.
- Inbound Webhook은 FQDN 정책 대상이 아니다 → Gateway의 Webhook 전용 리스너(fitting NS만 허용) + 앱 서명 검증 + WAF rate limit으로 보호
- 같은 이유로 chat-ai → LLM API도 대상. 크롤러는 대상이 많고 가변이라 FQDN 미적용(내부 접근 최소화로 통제).

**VPC CNI에서 가능한가**

| VPC CNI 정책 | Auto Mode | 일반 EKS (Managed Node Group) |
| --- | --- | --- |
| 표준 NetworkPolicy | O | O |
| ClusterNetworkPolicy (Admin) | O | O (VPC CNI v1.21.1+) |
| **DNS(FQDN) 정책** | O | **✗** |
- AWS가 2025-12에 발표한 DNS 기반 정책은 Auto Mode 노드 전용이다. 우리는 Auto Mode를 쓰지 않는다 → VPC CNI 단독으로는 불가.

**VPC CNI를 유지하며 할 수 있는 방법**

| 방법 | Pod 단위 | 한계 |
| --- | --- | --- |
| Cilium 체이닝 / Antrea | O | CNI 2개 (1-3 문제) |
| Calico policy-only | O | DNS 정책 유료 |
| Egress 프록시 (Squid·Envoy) + NetworkPolicy로 프록시만 허용 | O | 프록시 HA 운영, 앱 프록시 설정 |
| AWS Network Firewall (도메인 목록) | ✗ | VPC·서브넷 단위, Pod가 노드·NAT IP로 나가 구분 불가 |
| Route 53 Resolver DNS Firewall | ✗ | VPC 단위, IP 직접 접속 시 우회 |

→ 어느 방법이든 구성요소가 하나 더 붙는다. CNI 하나로 해결하는 Cilium ENI 모드를 선택한다.

### 3-3. 관측성·정책 (eBPF)

**정책을 eBPF가 판단하는 방식 (Cilium)**

```
Pod → veth (eBPF 프로그램)
  1. 출발지 Pod의 보안 ID 확인 (IP가 아니라 라벨 조합 기준 → Pod IP가 바뀌어도 정책 유지)
  2. 정책 맵 조회: (상대 ID, 포트) → 허용 / 차단
  3. 허용 → 전달 / 차단 → 버리고 이벤트 기록 → Hubble이 표시
```

| 정책 | VPC CNI | Cilium |
| --- | --- | --- |
| L3/L4 (Pod·NS·포트) | O eBPF (IP·포트 기준) | O eBPF (라벨 ID 기준) |
| 클러스터 전체 정책 | O (ClusterNetworkPolicy) | O (CiliumClusterwideNetworkPolicy) |
| FQDN | ✗ (Auto Mode 전용) | O |
| L7 (HTTP 경로·메서드) | ✗ | O (내장 Envoy 연계) |

**흐름 관측이 필요한 이유**

| 허용 흐름 | 막히면 |
| --- | --- |
| chat-api → chat-ai (SSE) | 채팅 응답 없음·끊김 |
| identity-api → body-image-validator | 전신 사진 업로드 실패 |
| crawler → commerce-api (NS 간) | 가격 동기화 조용히 실패 |
| vton-orchestrator → 외부 VTON API | 피팅 작업 적체 |
| 각 서비스 → RDS (NetworkPolicy로만 통제) | DB 연결 실패 |
| observability → 앱 Pod | 메트릭 누락 |

용도: 정책 설계(실제 흐름 관측 후 허용 목록), 장애 원인 구분(정책 / DNS / 앱 / 외부 API), 변경 검증, 보안 감지, 의존 관계 파악.

| 같은 장애 분석 | VPC CNI | Cilium + Hubble |
| --- | --- | --- |
| 차단 확인 | Pod가 떠 있는 노드의 정책 이벤트 로그 | `hubble observe -n lookddak-chat --verdict DROPPED` |
| 표시 | IP 기준 → Pod 직접 대응 | Pod 이름·NS·라벨·판정 |
| 시점 | 로그 수집 지연 | 실시간 |
| VPC Flow Logs | SG·NACL 판정만. **NetworkPolicy 차단은 노드 안에서 일어나 안 남음** | — |
- Envoy Gateway 액세스 로그는 외부 → 클러스터만 보인다. Pod ↔ Pod, Pod → 외부(egress)는 Hubble이 맡는다.
- 기존 리눅스 도구는 노드·평균 단위 관측이라 서비스 간 꼬리 지연·차단을 놓친다. eBPF는 앱 수정 없이 커널에서 Pod 단위로 관측한다.

### 3-4. 최종 비교 (요구사항 기준)

| 요구사항 | VPC CNI (Auto Mode 미사용) | Cilium ENI |
| --- | --- | --- |
| VPC 네이티브 Pod IP (NLB 직결, Webhook) | O | O |
| 표준 NetworkPolicy (default-deny) | O | O |
| **FQDN egress** (VTON·LLM 외부 전송 통제) | ✗ | O |
| **흐름 관측** (차단 원인 분석) | △ 노드별 IP 로그 | O Hubble |
| **벤더 중립** (클러스터 이전) | ✗ AWS 전용 | O (kubeadm: IPAM만 변경) |

**결론**

> VPC CNI와 Cilium ENI 모드는 둘 다 ENI로 Pod에 VPC IP를 주는 같은 방식이라 IP·성능 차이는 없다. 차이는 정책과 관측이다. 사용자 전신 사진을 외부로 보내는 vton-orchestrator는 허용 도메인으로만 나가야 하는데, VPC CNI의 FQDN 정책은 Auto Mode 전용이고 우리는 이식성 원칙으로 Auto Mode를 쓰지 않는다. 운영에는 Pod 단위 관측이 필요하다. 그래서 FQDN 정책과 Hubble을 CNI 하나로 제공하는 **Cilium ENI 모드**를 선택하고, AWS 관리형 애드온과 지원은 포기한다. AWS 지원이 필요해지면 VPC CNI + Cilium 체이닝으로 전환할 수 있다.
> 

## 참고

- [Amazon EKS introduces enhanced network security policies (AWS, 2025-12)](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-eks-enhanced-network-security-policies)
- [Enhance Amazon EKS network security posture with DNS and admin network policies (AWS Blog)](https://aws.amazon.com/blogs/containers/enhance-amazon-eks-network-security-posture-with-dns-and-admin-network-policies)
- [AWS EKS Networking (VPC CNI, LB Controller) — junho-foodprints](https://junho-foodprints.tistory.com/16)
- [Linux / eBPF / Cilium — dev_0livia](https://velog.io/@dev_0livia/Linux-vs-eBPF)