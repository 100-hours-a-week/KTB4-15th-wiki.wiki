<h1>Redis 아키텍처 설계</h1>
---

## 1. Redis 사용 출처

| 구성 요소 | Redis 기능 | 책임 | 데이터 성격 |
| --- | --- | --- | --- |
| **Snapshot** | String/Hash (누적 본문 + `seq`) | 생성 중 누적 응답 임시 보관, 재연결 복구 | 임시 (완료 후 MySQL이 원본) |
| **Pub/Sub** | Pub/Sub (`token`, `done`, `error`) | 접속 중인 서버 간 실시간 이벤트 중계 | 저장 안 함 |
| **Sorted Set** | `ZINCRBY`, `ZREVRANGE` | 랭킹 점수·조회용 순위 | MySQL 원본(상품·찜·클릭)에서 파생 |
| **Streams** | `XADD`, `XREADGROUP`, `XACK`, `XAUTOCLAIM` | AI 최종 결과의 MySQL 저장 작업 보관·재처리 | **처리 전까지 보관해야 하는 작업** |
- 원본 데이터는 모두 MySQL. Redis는 **응답 경로(Snapshot·Pub/Sub)**, **조회 경로(Sorted Set)**, **저장 작업 경로(Streams)**를 맡는다
- 네 용도 모두 **트래픽에 비례해 부하가 늘어난다** → Redis도 함께 늘어나야 한다
- **Streams만 유실되면 안 되는 데이터**다

---

## 2. ElastiCache를 쓰지 않는 이유

### 2-1. 비용

같은 사양 기준 시간당 On-Demand 가격 (us-east-1 공개 가격, 서울은 도입 전 AWS 계산기로 재확인)

| 구분 | 사양 | 시간당 | 비율 |
| --- | --- | --- | --- |
| EC2 `r7g.large` (K8s 노드) | 2 vCPU / 16 GiB | 약 $0.107 | 1.0 |
| ElastiCache `cache.r7g.large` (Valkey) | 2 vCPU / 13.07 GiB | 약 $0.175 | 약 1.6배 |
| ElastiCache `cache.r7g.large` (Redis OSS) | 2 vCPU / 13.07 GiB | 약 $0.219 | 약 2.0배 |
- **관리형 할증:** 같은 Graviton 사양인데 노드 시간당 1.6~2배, 쓸 수 있는 메모리는 더 적다
- 추가 비용: Streams 영속화용 EBS(gp3) PV. 용량이 작아 노드 비용 대비 미미

### 2-2. 유연하고 빠른 확장

**확장 단계별 비교**

| 단계 | K8s Redis | ElastiCache (노드 기반) |
| --- | --- | --- |
| 자원 준비 | 노드 여유 있으면 Pod 시작 수 초, 새 노드 필요 시 Karpenter 약 1분 안팎 | 새 캐시 노드 생성 보통 10분 이상 |
| 레플리카 동기화 | 데이터 크기에 비례 | 동일 |
| 샤드 추가 시 슬롯 이동 | 데이터 크기에 비례 (`MIGRATE`) | 동일 (온라인 리샤딩도 같은 방식) |
| 확장 트리거 | HPA·KEDA, 원하는 지표 | Auto Scaling(CPU·메모리 위주, cooldown), 예약 확장 |
| 확장 단위 | Pod `requests` 단위로 세밀하게 | 정해진 노드 타입 단위 |
- 랭킹 조회 급증(읽기)은 **레플리카만 추가** → 슬롯 이동이 없어 Pod 확장 속도가 그대로 효과로 이어진다
- 정확한 수치는 부하 테스트로 측정: 트리거 → Pod Pending → 노드 Ready → 동기화 완료 → 클라이언트 반영

### 2-3. 모니터링 편의성

BE의 검증 항목은 대부분 **Redis 내부 지표**다. 이를 앱 지표와 같은 화면에서 봐야 한다.

| 검증 항목 | 필요한 지표 | K8s Redis | ElastiCache |
| --- | --- | --- | --- |
| Stream 적체량, 미확인(Pending) 작업 수, 가장 오래된 대기 작업 지연 | Stream 길이, Consumer Group lag·pending | `redis_exporter`(stream 수집 옵션) → Prometheus | CloudWatch에 Stream·Consumer Group 단위 지표 없음 → exporter를 따로 붙여야 함 |
| 랭킹 조회 지연 p95/p99 | 명령별 지연, slowlog | exporter → Prometheus | 엔진 단위 지연 지표 위주 |
| SSE 재연결 복구, Pub/Sub | 채널·구독 수, 연결 수 | exporter → Prometheus | 일부만 CloudWatch |
| 앱 쪽 지표 (재처리, 중복, 저장 성공률) | 앱 메트릭·트레이스 | 같은 Prometheus·Tempo | 앱은 Prometheus, Redis는 CloudWatch로 **두 곳** |
- K8s Redis는 Redis Pod에 `redis_exporter` 사이드카를 붙이면 기존 Prometheus가 자동 수집한다 → **앱·Redis·Istio·Cilium(Hubble)을 같은 Grafana에서 상관 분석**
- 관측 체계를 그대로 쓰고 CloudWatch 의존을 늘리지 않는다

### 2-4. 그 외

- **이식성:** EKS Control Plane만 쓰고 GKE·kubeadm으로 옮길 수 있다.
- **GitOps:** Redis 버전·설정·대수를 앱과 같이 ArgoCD로 관리

## 3. 구성 방향

### 3-1. 용도별로 구성을 나눈다: Cluster + Sentinel

용도마다 부하 성격과 신뢰성 요구가 다르다.

| 구성 | 담는 것 | 부하 성격 | 필요한 것 | 방식 |
| --- | --- | --- | --- | --- |
| `redis-cache` | Snapshot, Pub/Sub, Sorted Set | **읽기·쓰기 모두 많음** (토큰마다 Snapshot 갱신·이벤트 발행) | 쓰기·메모리 수평 확장(샤딩), 읽기 확장 | **Redis Cluster** |
| `redis-stream` | Streams (채팅 결과 저장 작업) | 채팅 완료 시 1건 적재·처리, 양이 적음 | **영속화(PV) + 고가용성** | **Redis Sentinel** |

| 설정 | redis-cache (Cluster) | redis-stream (Sentinel) |
| --- | --- | --- |
| 영속화 | 없음 (재연결 복구·재계산 가능) | AOF(`appendfsync everysec`) + PV |
| `maxmemory-policy` | `volatile-lru` (TTL 있는 Snapshot부터, TTL 없는 랭킹은 유지) | `noeviction` (작업 키가 밀려나면 안 됨 → 쓰기 거부로 백프레셔) |
| Pub/Sub | **Sharded Pub/Sub**(`SPUBLISH`/`SSUBSCRIBE`, Redis 7+). 일반 `PUBLISH`는 모든 노드로 퍼져 확장해도 처리량이 늘지 않는다 | 사용 안 함 |
| 키 설계 | 같은 채팅의 Snapshot·채널은 해시태그 `{chatId}`로 같은 슬롯 | 제약 없음 (단일 마스터) |
| 장애 조치 | 마스터 과반 투표로 레플리카 승격 | Sentinel 과반(3 중 2) 투표로 레플리카 승격 |
| 클라이언트 접속 | Cluster 모드 (Lettuce cluster topology refresh) | Sentinel 모드 (Sentinel에 현재 마스터 주소 조회) |
| 확장 | 읽기: 레플리카 추가 / 쓰기·메모리: 마스터 추가 + 리샤딩 | 읽기: 레플리카 추가 / 쓰기·메모리: Pod 사양 증가 |
- **Streams에 Sentinel인 이유:** 고가용성은 Cluster도 제공하지만, Streams는 양이 적어 샤딩이 필요 없다. Sentinel은 Redis 2개(마스터+레플리카)와 Sentinel 3개로 끝나 Cluster 최소 6 Pod보다 작고, 단일 마스터라 슬롯 제약·리샤딩이 없다
- **cache에 Cluster인 이유:** Snapshot·Pub/Sub은 생성 토큰마다 쓰기가 발생해 채팅량에 비례해 쓰기가 늘어난다. Sentinel로는 쓰기·메모리 한계를 수평으로 넘을 수 없다
- 한 구성으로 합치면 Streams 기준(`noeviction` + AOF)을 전체에 적용해야 한다 → 메모리 부족 시 SSE 쓰기도 함께 실패
- redis-stream이 단일 마스터 한계(쓰기·메모리)에 닿으면 그때 Cluster로 전환하거나 다른 인프라 아키텍처로 변경한다.(메세지 큐 등)

### 3-2. 구성

**원칙:** 처음부터 크게 잡지 않는다. 최소 구성으로 시작하고, 지표가 기준을 넘으면 수평 확장으로 키운다. Pod 사양(`requests`)은 고정한다 (redis-stream의 쓰기·메모리만 예외로 수직).

**초기 구성**

| 구성 | 구성 내용 | Redis Pod | Sentinel Pod | Redis Pod `requests` (초안) |
| --- | --- | --- | --- | --- |
| redis-cache | Cluster **마스터 3, 레플리카 0** | 3 | — | 250m / 512Mi |
| redis-stream | Sentinel 마스터 1 + 레플리카 1 + PV | 2 | 3 (50m / 64Mi) | 250m / 512Mi |
- **redis-cache 레플리카는 모니터링 후 추가한다.** 레플리카 추가는 슬롯 이동 없이 CR 대수만 바꾸면 된다
    - 레플리카 추가 시점: 랭킹 조회 부하 증가, 또는 마스터 장애 영향이 허용 범위를 넘을 때
- **redis-stream 레플리카 1 + Sentinel 3**: 저장 작업은 유실되면 안 되므로 장애 조치가 필수. Sentinel 3은 오판정 방지를 위한 최소값
- Pod 사양 값은 부하 테스트로 확정

**확장 단계**

| 순서 | 신호 (예시 기준, 부하 테스트로 확정) | 조치 | 비고 |
| --- | --- | --- | --- |
| 1 | 랭킹 조회 증가: CPU 60%↑, 조회 p99 상승 / 마스터 장애 영향이 허용 범위 초과 | redis-cache **레플리카 추가** (마스터당 0 → 1 → 2) | 슬롯 이동 없음, 가장 빠름. Replica Read |
| 2 | SSE 쓰기·메모리 증가: 마스터 메모리 70%↑, 마스터 CPU 60%↑ | redis-cache **마스터 추가** (3 → 4 → …) + 리샤딩 | 슬롯 이동 시간 발생, 행사 전 미리 확장 |
| 3 | Streams 적체: pending·가장 오래된 작업 지연 증가 | **Consumer 확장** (KEDA) | 대부분 Consumer·DB 쪽 문제. DB 한계면 BE 백프레셔 |
| 4 | redis-stream 메모리·CPU 한계 | Pod 사양 증가 → 계속 부족하면 Cluster 전환 | 보관 정책(`MAXLEN`/`XDEL`) 먼저 점검 |

### 3-3. 블랙프라이데이 대응

1. **사전 확장:** 행사 일정은 예측 가능하다. 행사 전 레플리카와 Consumer를 미리 늘리고, 예상 데이터량이 크면 마스터도 늘린다
2. **행사 중:** 확장 단계 기준으로 대응. DB 한계면 BE 백프레셔(신규 요청 제한)
3. **행사 후:** 레플리카·Consumer부터 줄이고, Karpenter가 빈 노드 정리

---

## 참고

- [쿠버네티스에 레디스 캐시 클러스터 구축기 (카카오 기술블로그)](https://tech.kakao.com/posts/491)
- [Auto Scaling Valkey and Redis OSS clusters (AWS)](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoScaling.html)
- [cache.r7g.large 사양·가격 (CloudPrice)](https://cloudprice.net/aws/elasticache/instances/cache.r7g.large), [r7g.large (CloudPrice)](https://cloudprice.net/aws/ec2/instances/r7g.large)

---