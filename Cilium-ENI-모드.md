<h1>CNI: Cilium ENI 모드</h1>

> Cilium을 ENI 모드(ENI IPAM + Native Routing)로 사용한다.
> 

---

## 1. 요구사항

| 요구 | 내용 |
| --- | --- |
| **FQDN egress 통제** | 민감 데이터(전신 사진)를 외부로 보내는 vton-orchestrator, LLM을 호출하는 chat-ai를 허용 도메인으로만 제한 |
| **네트워크 흐름 관측** | default-deny 정책 설계·장애 원인 구분·변경 검증·이상 흐름 감지 |
| 벤더 중립 | 클러스터 이전 시 정책·관측 체계 유지 |

## 2. 후보 비교

### 1. VPC CNI

| 역할 | VPC CNI | Cilium ENI 모드 |
| --- | --- | --- |
| Pod IP 할당 | ENI 보조 IP / prefix | 동일 (Cilium Operator가 AWS API로 ENI·IP 확보) |
| Pod 통신 | 리눅스 라우팅 | eBPF |
| NetworkPolicy | 표준만 (eBPF) | 표준 + FQDN·L7 (eBPF) |
| Service 처리 | kube-proxy (iptables) | eBPF (kube-proxy 대체 가능) |
| 관측 | 정책 이벤트 로그, VPC Flow Logs(SG 판정만, NetworkPolicy 차단은 안 보임) | Hubble (Pod 이름·NS·판정, 실시간) |
| 소프트웨어 | AWS 전용 | CNCF 졸업, 어디서나 |
| 관리 | EKS 관리형 애드온, AWS 지원 | 직접 관리, AWS 지원 범위 밖 |
1. **FQDN egress 필요성**: vton-orchestrator는 사용자 전신 사진을 외부 VTON API로 보낸다. 침해 시 임의 목적지로 유출되지 않도록 도메인 허용 목록이 필요하다. VPC CNI로는 불가.
2. **흐름 관측**: VPC CNI에서는 노드마다 흩어진 IP 기준 로그를 Pod에 대응시켜야 하고, VPC Flow Logs에는 NetworkPolicy 차단이 남지 않는다.
3. **벤더 중립** : Envoy Gateway와 같은 원칙. kubeadm 이전 시 IPAM만 바꾸고 정책·Hubble을 유지한다.

### 2. VPC CNI 위에 정책 엔진으로 사용

| CNI | 형태 | 제공 기능 |
| --- | --- | --- |
| **Calico** (policy-only) | VPC CNI가 IP·라우팅, Calico가 정책 | 표준 + Calico 정책(전역 정책, 일부 DNS 기반 정책은 유료판) |
| **Antrea** (NetworkPolicyOnly) | VPC CNI가 IP·라우팅, Antrea가 정책 | 표준 + Antrea 정책, 흐름 관측(Antrea Flow Aggregator) |
| **Cilium** (chaining) | VPC CNI가 IP·라우팅, Cilium이 정책·관측 | 표준 + FQDN egress, Hubble |

**1. CNI가 두 개가 됨**

- VPC CNI가 IP와 라우팅을, Cilium(또는 Calico)이 정책과 관측을 맡습니다.
- 버전도 둘을 같이 맞춰야 합니다. EKS가 VPC CNI 애드온을 올리면 Cilium 체이닝이 그 버전과 호환되는지 매번 확인해야 합니다.
- 장애가 나면 "라우팅 문제(VPC CNI)인지 정책 문제(Cilium)인지"부터 나눠서 봐야 합니다.

**2. 기능 제한**

| 구성 | 제약 |
| --- | --- |
| VPC CNI + Cilium 체이닝 | 체이닝 모드에서는 Cilium 일부 기능이 제한됩니다 |
| VPC CNI + Calico policy-only | **오픈소스판에는 FQDN(DNS) 정책과 흐름 로그가 없습니다** |
| VPC CNI + Antrea policy-only | Antrea 자체 정책으로 FQDN을 지원하지만, policy-only 모드에서의 지원 범위 확인이 필요하고 레퍼런스가 적습니다 |

**3. 벤더 종속이 남음**

- 라우팅과 IP 할당은 여전히 **AWS 전용인 VPC CNI**입니다.
- 클러스터를 옮기면 정책 엔진은 유지돼도 CNI 구성 자체는 다시 짜야 합니다. Cilium ENI 모드는 IPAM만 바꾸면 됩니다.

### 3. 다른 CNI

- 패킷 캡슐화, Un캡슐화 과정에서 리소스가 소모됨

## 3. 흐름 관측이 필요한 이유

| 허용 흐름 | 막히면 |
| --- | --- |
| chat-api → chat-ai (SSE 스트리밍) | 채팅 응답 없음·중간 끊김, 앱 로그엔 timeout만 |
| identity-api → body-image-validator | 전신 사진 업로드 실패 |
| crawler → commerce-api (NS 간) | 가격 동기화 실패 |
| vton-orchestrator → 외부 VTON API | 피팅 작업 적체 |
| 각 서비스 → RDS | DB 연결 실패 |
| observability → 앱 Pod | 메트릭 누락 (장애가 아닌 관측 단절로 보임) |
1. **정책 설계**: default-deny 전에 실제 흐름을 관측해 허용 목록을 만든다.
2. **장애 원인 구분**: 정책 차단 / DNS / 앱 / 외부 API 중 어디인지.
3. **변경 검증**: 정책 수정·서비스 추가 후 의도하지 않은 DROP 확인.
4. **보안 감지**: 평소 없던 외부·NS 간 흐름.
5. **의존 관계 파악**: 서비스 맵 → MSA 분리·ResourceQuota 근거.

| 같은 장애 분석 | VPC CNI | Cilium + Hubble |
| --- | --- | --- |
| 차단 확인 | Pod가 떠 있는 노드의 정책 에이전트 로그 | `hubble observe -n lookddak-chat --verdict DROPPED` |
| 표시 | IP → Pod 직접 대응 | Pod 이름·NS·라벨 |
| 시점 | 로그 수집 지연 | 실시간 |
- Envoy Gateway 액세스 로그는 **외부 → 클러스터** 요청만 보인다. **Pod ↔ Pod, Pod → 외부** 는 Hubble이 맡는다.

## 4. Cilium 모드

Cilium 모드 = **IPAM**(Pod IP 출처) × **라우팅**(노드 간 전달).

| IPAM | Pod IP 출처 | 환경 |
| --- | --- | --- |
| Cluster Pool (기본) | Cilium 관리 대역 | kubeadm 등 |
| Kubernetes | 노드 `podCIDR` | kubeadm |
| Multi-Pool | 워크로드별 대역 | 대역 분리 |
| **ENI** | **AWS ENI의 VPC IP** | AWS |
| Azure | VNet IP | AKS |

| 라우팅 | 방식 |
| --- | --- |
| Tunnel (기본) | VXLAN / Geneve |
| **Native Routing** | 하부 네트워크(VPC)가 Pod IP 라우팅 |

```
Cilium Operator → AWS API로 노드에 ENI 부착, VPC IP 확보 (IRSA로 EC2 ENI 권한)
Cilium Agent    → 확보한 IP를 Pod에 할당, eBPF로 정책·Service·관측 처리
VPC             → Pod IP 그대로 라우팅
```

## 5. 구성

| 항목 | 설정 | 비고 |
| --- | --- | --- |
| IPAM | `ipam.mode: eni` |  |
| 라우팅 | native routing (`routingMode: native`) | 캡슐화 없음 |
| Prefix Delegation | 사용 | 노드당 Pod 수 제한·IP 할당 지연 완화 (검증) |
| kube-proxy 대체 | 검증 후 결정 | 대체 시 EKS kube-proxy 애드온 제거 |
| VPC CNI | **설치하지 않음** | 클러스터 생성 시 기본 애드온(aws-node) 제외 |
| Cilium Operator 권한 | IRSA: ENI 생성·부착, IP 할당 관련 EC2 권한 | 플랫폼 계층 |
| Hubble | Relay + UI, 지표 → Prometheus/Grafana | 흐름 로그 → Loki 검토 |
| 노드 간 암호화 | 사용 안 함 (초기) | 필요 시 WireGuard |
| 설치·버전 | Helm, ArgoCD 관리, 버전 고정 |  |

### 서브넷

- VPC CIDR은 나중에 바꿀 수 없다 → Pod 수 기준으로 크게 잡는다.
    
    ```
    필요 IP ≈ Σ(워크로드 maxReplicas) × 롤링 여유(1.25~1.5) + 노드 수 + 시스템 Pod + 여유
    ```
    
- Prefix Delegation은 /28 단위 → 연속 /28 블록이 남도록 여유를 둔다.

## 6. 정책 소유

| 정책 | 리소스 | 위치 | 소유 |
| --- | --- | --- | --- |
| NS default-deny | 표준 `NetworkPolicy` | 각 `lookddak-*` NS | 인프라 팀 (템플릿) |
| 서비스 간 허용 (ingress) | 표준 `NetworkPolicy` | 각 도메인 NS | 도메인 팀 |
| DB 접근 (egress → RDS 대역) | 표준 `NetworkPolicy` | 각 도메인 NS | 인프라 팀 리뷰 |
| **FQDN egress** | `CiliumNetworkPolicy` (`toFQDNs`) | 대상 워크로드 NS | **인프라 팀** |
| 클러스터 공통 (DNS 허용 등) | `CiliumClusterwideNetworkPolicy` | 클러스터 | 인프라 팀 |
- 도메인 팀 매니페스트에는 **표준 NetworkPolicy만** 둔다. Cilium 전용 리소스는 인프라 팀이 관리한다 (Envoy Gateway 종속 최소화 규칙과 같은 원칙).
- DB 접근: Pod가 노드 ENI의 SG를 공유하므로 RDS SG만으로는 Pod를 구분할 수 없다 → **NetworkPolicy egress로 DB 접근 Pod를 제한**한다.

| 워크로드 | FQDN egress |
| --- | --- |
| vton-orchestrator | 외부 VTON API |
| chat-ai | LLM API |
| crawler | 적용 안 함 (대상이 많고 가변) → 내부 접근 최소화로 통제 |
| 그 외 | 외부 인터넷 차단, VPC Endpoint·내부 Service만 |

## 참고

- [AWS EKS Networking (VPC CNI, LB Controller) — junho-foodprints](https://junho-foodprints.tistory.com/16)