# LOOK DDAK 프론트엔드 기술 스택 선정 및 검토

## 1. 문서 정보

| 항목 | 내용 |
|---|---|
| 문서명 | LOOK DDAK 프론트엔드 기술 스택 선정 및 검토 |
| 문서 상태 | Draft v0.1 |
| 작성일 | 2026-09-01 |
| 대상 범위 | 프론트엔드 애플리케이션 및 개발 도구 |
| 관련 문서 | `요구사항_명세서_재설계.md`, `기능_명세서_초안.md`, `Figma_기반_요구사항_명세서.md` |

이 문서는 LOOK DDAK의 프론트엔드 기술 후보를 비교하고, 현재 요구사항과 팀 개발 환경에 적합한 권고안을 제시하기 위해 작성한다. 기술의 단순 나열이 아니라 선택 이유, 대안, 위험 요소 및 재검토 조건을 함께 기록한다.

---

## 2. 결론 요약

### 2.1 권고 기술 스택

| 영역 | 권고 기술 | 선정 상태 | 핵심 선정 이유 |
|---|---|---|---|
| 언어 | TypeScript | 권고 | API·도메인 모델의 타입 안정성과 리팩터링 안전성 |
| UI 라이브러리 | React | 권고 | 팀 친숙도, 생태계, 복잡한 상호작용 구현 적합성 |
| 빌드 도구 | Vite | 권고 | Spring 백엔드와 분리된 SPA 구조, 단순한 운영 구성, 빠른 개발 환경 |
| 라우팅 | React Router | 권고 | SPA 라우팅에 충분한 기능과 높은 생태계 안정성 |
| 일반 HTTP 통신 | ky | 권고 | Fetch 표준 기반, 간결한 API, 공통 hook·timeout·retry 구성 |
| AI 응답 스트리밍 | Native Fetch Stream | 권고 | POST body와 커스텀 헤더를 사용하면서 응답 스트림 처리 가능 |
| 서버 상태 | TanStack Query | 권고 | 캐시, 재조회, mutation, 낙관적 업데이트, 폴링 관리 |
| 전역 클라이언트 상태 | Zustand | 제한적 사용 권고 | 작성 중 입력, 패널 상태 등 순수 클라이언트 상태를 간결하게 관리 |
| 폼 상태 | React Hook Form | 권고 | 렌더링 부담이 적고 복잡한 폼과 서버 오류 연결에 적합 |
| 런타임 검증 | Zod | 권고 | TypeScript 타입 추론과 선언적 입력 검증 |
| 스타일링 | Tailwind CSS + CSS Variables | 권고 | 모바일 중심 커스텀 UI의 빠른 구현과 디자인 토큰 관리 |
| 단위·컴포넌트 테스트 | Vitest + Testing Library | 권고 | Vite와 자연스러운 통합, 사용자 관점 컴포넌트 테스트 |
| E2E 테스트 | Playwright | 권고 | 실제 브라우저 기반 핵심 사용자 흐름 검증 |
| 컴포넌트 문서화 | Storybook | 선택 도입 | 공통 컴포넌트와 예외 상태를 앱과 분리해 개발·검토 |

### 2.2 권고 구성

```text
React + Vite + TypeScript
├─ React Router               URL 및 화면 전환
├─ TanStack Query             서버 상태
├─ Zustand                    전역 클라이언트 상태
├─ React Hook Form + Zod      폼 상태 및 검증
├─ ky                         일반 REST 요청
├─ Native Fetch Stream        AI 답변 스트리밍
├─ Tailwind CSS               UI 스타일
├─ Vitest + Testing Library   단위·컴포넌트 테스트
├─ Playwright                 E2E 테스트
└─ Storybook                  핵심 공통 컴포넌트 문서화
```

---

## 3. 프로젝트 특성 및 기술적 요구

### 3.1 제품 특성

- 모바일을 기본 화면으로 제공한다.
- 넓은 화면에서도 약 430px 내외의 모바일 애플리케이션 영역을 가운데 유지하고 좌우에 브랜드·프로모션 영역을 배치한다.
- 로그인 후 사용하는 대화형 쇼핑 기능이 서비스의 중심이다.
- AI 분석 및 추천 응답을 단방향 스트리밍으로 제공할 가능성이 높다.
- 대화, 추천 조건, 상품, 찜, VTON 작업 등 다수의 비동기 서버 상태가 존재한다.
- 사용자 사진 업로드와 AI 생성 이미지 조회가 포함된다.
- VTON 생성은 화면을 벗어나도 계속될 수 있는 장시간 비동기 작업이다.
- V2에서 Web Push, 대화 검색, 가격 하락 및 피팅 완료 알림을 제공할 예정이다.

### 3.2 프론트엔드 핵심 요구

- 메시지 중복 전송 방지 및 실패 후 복구
- 대화별 메시지 순서와 상태 분리
- 화면 이동 후 작성 중 메시지, 조건, 스크롤 위치 복원
- 찜 등록·해제의 즉각적인 UI 반영과 실패 시 롤백
- 이미지 형식·크기·해상도 검증 및 업로드 취소
- VTON 작업 상태의 폴링 또는 이벤트 기반 갱신
- 모바일 키보드, safe area 및 동적 viewport 대응
- API 요청·응답 타입의 백엔드 계약 일치
- 인증 만료, 네트워크 단절, 외부 이미지 실패 처리

### 3.3 기술 선정 평가 기준

| 기준 | 가중치 | 설명 |
|---|---:|---|
| 요구사항 적합성 | 30% | 채팅, 스트리밍, 이미지, 비동기 작업 구현 적합성 |
| 팀 생산성 | 25% | 팀 친숙도, 학습 비용, 구현 속도 |
| 유지보수성 | 20% | 역할 분리, 타입 안정성, 테스트 편의성 |
| 운영 복잡도 | 15% | 배포 대상 수, 서버 요구사항, 장애 지점 |
| 생태계·확장성 | 10% | 문서, 도구, 라이브러리 연동 및 향후 확장 |

점수는 `1점(부적합)`부터 `5점(매우 적합)`까지의 상대 평가이며, 프로젝트 조건이 변경되면 다시 산정한다.

---

## 4. 애플리케이션 프레임워크 및 빌드 도구

### 4.1 후보 비교

| 후보 | 장점 | 단점 | 적합한 경우 | 평가 |
|---|---|---|---|---:|
| React + Vite | 구조가 단순하고 개발 서버가 빠름, Spring API와 책임 분리가 명확함, 정적 배포 가능 | SSR·SSG·BFF를 직접 제공하지 않음, 라우팅 등 별도 선택 필요 | 로그인 중심 SPA, 독립 Spring 백엔드 | **4.7/5** |
| Next.js | SSR·SSG, 서버 컴포넌트, 파일 기반 라우팅, 메타데이터·이미지 최적화 지원 | Node 런타임과 캐시·서버/클라이언트 경계가 추가됨, Spring과 서버 책임이 일부 중복될 수 있음 | 공개 상품 SEO, 콘텐츠 페이지, 프론트 BFF 필요 | **3.8/5** |
| Vue + Nuxt | 템플릿 문법이 친숙하고 반응성 모델이 명확함, SSR·SSG 지원 | React 기반 팀이라면 재학습과 컴포넌트 생태계 변경 필요 | 팀의 Vue 숙련도가 React보다 높을 때 | **3.4/5** |

### 4.2 선정: React + Vite + TypeScript

현재 서비스는 공개 콘텐츠 탐색보다 로그인 후 AI 대화, 추천, 찜, VTON 상호작용이 중심이다. Spring 백엔드가 인증, API 및 비즈니스 로직을 담당하므로 프론트엔드에 별도의 Node 렌더링 서버를 두지 않아도 MVP 요구사항을 충족할 수 있다.

React + Vite를 선택하면 다음과 같은 이점이 있다.

- Spring Boot와 프론트엔드의 배포·책임 경계가 단순하다.
- 정적 리소스를 CDN, 오브젝트 스토리지 또는 Spring 앞단 웹 서버에 배포할 수 있다.
- 서버 컴포넌트와 클라이언트 컴포넌트의 경계를 추가로 관리하지 않아도 된다.
- 채팅과 VTON처럼 클라이언트 상호작용이 많은 화면을 SPA 구조로 일관되게 개발할 수 있다.
- TypeScript, Vitest, Storybook 등 프론트엔드 도구와 자연스럽게 연동된다.

### 4.3 Next.js를 선택하지 않는 이유

Next.js가 나쁜 선택이라서 제외하는 것이 아니라, 현재 단계에서는 Next.js의 핵심 이점인 SSR·SSG·서버 컴포넌트·BFF가 필수 요구가 아니기 때문이다. 사용하지 않을 서버 기능을 위해 렌더링 방식, 캐시, Node 배포 환경 및 서버/클라이언트 경계를 추가하면 MVP 복잡도만 증가할 수 있다.

### 4.4 Next.js 재검토 조건

다음 중 하나가 핵심 요구사항으로 확정되면 Next.js를 다시 비교한다.

- 상품 상세와 스타일 콘텐츠의 검색엔진 노출이 핵심 유입 경로가 됨
- 상품별 Open Graph 및 동적 메타데이터 생성이 대규모로 필요함
- 프론트엔드 전용 BFF 또는 서버 측 쿠키 중계가 필요함
- 초기 HTML 생성이 성능 목표 달성에 필수적임
- 공개 페이지 비중이 로그인 후 애플리케이션보다 커짐

---

## 5. 라우팅

### 5.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| React Router | 널리 사용되며 중첩 라우팅, loader, 오류 경계 등 충분한 기능 제공 | 완전한 타입 안전 라우팅은 별도 설계 필요 | **4.5/5** |
| TanStack Router | 검색 파라미터와 경로의 강한 타입 안정성 | 팀 학습 비용과 상대적으로 작은 사용 경험 | **4.0/5** |
| 직접 구현 | 의존성이 적음 | 중첩 화면, 뒤로 가기, 오류 처리, 접근 제어를 반복 구현 | **1.8/5** |

### 5.2 선정: React Router

현재 라우트는 로그인, 프로필, 쇼핑 에이전트, 대화 상세, 찜, 피팅 결과, 마이페이지 등 일반적인 SPA 구조다. React Router가 필요한 기능을 충분히 제공하고 팀 합류자의 학습 부담도 낮다.

다음 상태는 가능하면 전역 store가 아니라 URL에 둔다.

- 현재 대화 ID
- 검색어와 필터
- 현재 탭
- 선택한 상품 또는 피팅 결과 ID

URL에 존재해야 새로고침, 뒤로 가기 및 링크 공유 시 같은 화면을 복원할 수 있다.

---

## 6. 서버 상태 관리

### 6.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| TanStack Query | 캐시, stale 관리, mutation, 낙관적 업데이트, 폴링, 무효화 기능이 풍부함 | Query Key와 캐시 정책을 팀 규칙으로 정해야 함 | **4.8/5** |
| SWR | API가 단순하고 조회 중심 화면에 가벼움 | 복잡한 mutation과 세밀한 캐시 제어에서는 별도 코드가 늘 수 있음 | **3.8/5** |
| RTK Query | Redux Toolkit과 통합이 강하고 API 계층을 중앙화하기 좋음 | Redux를 함께 도입해야 이점이 커지며 현재 규모에는 무거울 수 있음 | **3.6/5** |

### 6.2 선정: TanStack Query

이 프로젝트의 핵심 상태는 사용자가 소유하지 않고 서버가 원본을 소유한다.

- 채팅방과 메시지
- 상품과 추천 결과
- 찜 목록
- 회원 프로필
- VTON 작업과 결과
- 알림 및 랭킹

이 데이터에는 캐시, 최신성, 재시도, 중복 요청 방지, mutation 후 관련 화면 갱신이 필요하다. 범용 전역 상태 도구로 이를 직접 구현하기보다 TanStack Query의 서버 상태 생명주기를 사용하는 것이 유지보수에 유리하다.

### 6.3 사용 원칙

- 서버에서 다시 조회할 수 있는 데이터는 원칙적으로 Zustand에 복제하지 않는다.
- Query Key는 도메인 단위 factory로 관리한다.
- 사용자 메시지 전송과 VTON 생성처럼 부수 효과가 있는 POST는 자동 재시도하지 않는다.
- 찜은 낙관적 업데이트 후 실패 시 이전 캐시로 롤백한다.
- 추가 페이지 조회 실패 시 이미 조회한 목록을 제거하지 않는다.
- VTON 진행 상태는 MVP에서 폴링으로 시작하고 필요 시 SSE로 전환한다.

```ts
const queryKeys = {
  conversations: {
    all: ['conversations'] as const,
    detail: (id: string) => ['conversations', id] as const,
    messages: (id: string) => ['conversations', id, 'messages'] as const,
  },
  wishlist: {
    all: ['wishlist'] as const,
  },
};
```

---

## 7. 전역 클라이언트 상태 관리

### 7.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| Zustand | API가 작고 Provider 없이 사용 가능, selector 기반 구독이 간단함 | 설계 규칙이 없으면 하나의 거대한 store가 될 수 있음 | **4.6/5** |
| Redux Toolkit | 상태 변경 규칙, DevTools, middleware와 팀 규약이 강함 | 코드와 개념이 늘며 서버 상태까지 중복 관리할 위험 | **3.7/5** |
| Jotai | 작은 atom 단위로 상태를 조합하기 좋음 | 팀이 atom 모델에 익숙하지 않으면 상태 흐름 파악이 어려움 | **3.8/5** |

### 7.2 선정: Zustand

Zustand는 다음과 같은 순수 클라이언트 상태에 제한하여 사용한다.

- 대화 목록 패널의 열림·닫힘
- 채팅방별 작성 중 메시지
- 임시 추천 조건
- 복원할 스크롤 위치
- 전역 바텀시트 또는 모달 상태

### 7.3 사용하지 않을 대상

- API로 조회한 대화 목록
- 저장 완료된 메시지
- 상품과 찜 목록
- 서버가 관리하는 VTON 상태
- React Hook Form 내부의 입력 상태
- URL로 표현할 수 있는 현재 대화 ID와 필터

store는 도메인 또는 책임 단위로 나누고 하나의 `useAppStore`에 모든 상태를 모으지 않는다. 영속화가 필요한 경우에도 사진, 토큰, 서버 응답 전체를 브라우저 저장소에 저장하지 않는다.

### 7.4 Redux Toolkit 재검토 조건

- 프론트엔드 팀 규모가 커지고 강제할 상태 변경 규칙이 필요함
- 복잡한 middleware와 이벤트 로깅이 핵심 요구가 됨
- 오프라인 mutation queue처럼 중앙 집중형 상태 처리가 필요함

---

## 8. HTTP 클라이언트

### 8.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| ky | Fetch 표준 기반, 간결한 JSON API, hook·timeout·retry 제공, 원본 Response 접근 가능 | 업로드 진행률과 복잡한 인터셉터 사례는 추가 구현 필요 | **4.5/5** |
| Axios | 인터셉터, 익숙한 API, 업로드 진행률 등 풍부한 사용 사례 | Fetch와 다른 추상화이며 스트림에서는 별도 접근이 필요할 수 있음 | **4.1/5** |
| Native Fetch | 추가 의존성 없음, 스트림과 AbortSignal 등 웹 표준 직접 사용 | 오류, timeout, retry, 공통 헤더 처리를 반복 구현하기 쉬움 | **4.0/5** |

### 8.2 선정: 일반 API는 ky, AI 스트리밍은 Native Fetch

ky는 일반적인 JSON REST 요청에서 반복되는 공통 설정을 줄이면서 Fetch 표준을 유지한다. 인증 쿠키, 요청 ID, 오류 변환, timeout 등은 공통 인스턴스로 관리한다.

```ts
export const api = ky.create({
  prefixUrl: import.meta.env.VITE_API_URL,
  credentials: 'include',
  timeout: 10_000,
  retry: {
    limit: 1,
    methods: ['get'],
  },
});
```

AI 스트리밍은 일반 요청과 생명주기가 다르다. 연결 시간이 길고 청크를 직접 읽어야 하므로 Native Fetch를 사용하거나 timeout과 retry가 제거된 별도 ky 인스턴스를 사용한다. 구현 명확성을 위해 초기 권고안은 Native Fetch다.

### 8.3 주의사항

- 메시지 전송, 찜 변경, 피팅 생성 등 POST·DELETE에 자동 retry를 적용하지 않는다.
- retry가 필요하면 멱등 키와 백엔드 중복 방지 정책을 먼저 확정한다.
- 인증이 쿠키 기반이면 Spring의 CORS와 credential 정책을 함께 설정한다.
- 401 응답 시 여러 요청이 동시에 토큰 재발급을 수행하지 않도록 단일 갱신 흐름을 설계한다.
- 업로드 진행률이 제품 요구사항이 되면 XHR 또는 업로드 전용 구현을 추가 검토한다.

---

## 9. 단방향 스트리밍 방식

### 9.1 후보 비교

| 후보 | 장점 | 단점 | 적합한 기능 | 평가 |
|---|---|---|---|---:|
| Fetch Stream | POST body·커스텀 헤더 사용 가능, 동일 응답에서 스트림 수신 | 청크 파싱, 재연결, 이벤트 ID를 직접 구현 | AI 채팅 응답 | **4.7/5** |
| SSE/EventSource | 표준 이벤트 형식, 자동 재연결, 이벤트 ID 지원 | 기본 EventSource는 GET 중심이며 요청 body와 헤더 제약 | 작업 완료·지속 이벤트 | **4.2/5** |
| WebSocket | 완전한 양방향 통신과 낮은 지연 | 연결·재연결·스케일링·프로토콜 설계가 복잡 | 실시간 양방향 협업 | **2.8/5** |

### 9.2 선정

- AI 답변: `POST + Fetch Stream`
- VTON 작업 상태: MVP는 폴링, 필요 시 SSE
- V2 알림: 화면 내 실시간 알림은 SSE 후보, 브라우저 종료 후 알림은 Web Push
- WebSocket: 현재 요구사항에서는 도입하지 않음

AI 요청은 사용자 메시지와 추천 조건을 POST body로 전달해야 하므로 Fetch Stream이 단순하다.

```text
POST /api/conversations/{conversationId}/messages:stream
Content-Type: application/json
Accept: text/event-stream 또는 application/x-ndjson

{
  "requestId": "...",
  "message": "출근할 때 입을 셔츠를 추천해줘"
}
```

스트림 포맷은 임의의 텍스트 청크보다 `SSE framing` 또는 `NDJSON` 중 하나를 백엔드와 합의한다. 네트워크 청크 하나가 JSON 객체 하나와 일치한다고 가정해서는 안 된다.

### 9.3 PoC 검증 항목

- 한글이 여러 byte 청크로 분리되어도 정상 디코딩되는가
- 이벤트 한 개가 여러 네트워크 청크로 나뉘어도 파싱되는가
- 여러 이벤트가 한 청크에 들어와도 파싱되는가
- 사용자가 중단하면 `AbortController`로 서버 작업까지 취소되는가
- 화면 이동 후 스트림 상태를 어떻게 처리하는가
- 중복 `requestId`가 들어오면 서버가 한 번만 처리하는가
- 프록시와 배포 환경에서 응답 버퍼링 없이 전달되는가

---

## 10. 폼 상태 및 런타임 검증

### 10.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| React Hook Form + Zod | 비제어 입력 중심, 렌더링 부담이 적음, 타입 추론과 schema 검증 가능 | 동적 조건이 매우 복잡하면 schema 구성이 어려울 수 있음 | **4.8/5** |
| Formik + Yup | 오래된 사용 사례와 자료가 많음 | 제어 입력 중심 사용 시 큰 폼의 렌더링 부담, TypeScript 추론이 상대적으로 약함 | **3.4/5** |
| TanStack Form + Valibot | 타입 중심 설계와 유연한 폼 API, 작은 검증 번들 구성 가능 | 팀 학습 비용과 현재 친숙도가 낮을 수 있음 | **3.9/5** |

### 10.2 선정: React Hook Form + Zod

- 팀이 이미 익숙해 초기 생산성이 높다.
- 로그인, 프로필, 추천 조건, 이미지 입력에 같은 패턴을 적용할 수 있다.
- Zod schema에서 TypeScript 타입을 추론할 수 있다.
- 필드 오류와 Spring validation 오류를 연결하기 쉽다.
- 파일 크기와 형식, 문자열 길이, 숫자 범위를 런타임에 검증할 수 있다.

### 10.3 역할 구분

- 프론트엔드 검증: 빠른 사용자 피드백과 불필요한 요청 방지
- Spring 검증: 보안과 데이터 정합성을 위한 최종 검증
- OpenAPI 생성 타입: 백엔드 요청·응답 계약
- Zod schema: 사용자 입력과 신뢰할 수 없는 런타임 데이터 경계

프론트 Zod 검증을 서버 검증의 대체 수단으로 사용하지 않는다.

---

## 11. 스타일링 및 반응형 레이아웃

### 11.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| Tailwind CSS + CSS Variables | UI 구현 속도가 빠르고 토큰 적용이 쉬움, 반응형 클래스가 명확함 | 긴 class 문자열과 팀 규칙 필요 | **4.5/5** |
| CSS Modules + CSS Variables | 표준 CSS에 가깝고 컴포넌트 범위가 명확함 | 반복 스타일과 variant 조합 코드가 늘 수 있음 | **4.2/5** |
| styled-components | props 기반 동적 스타일과 컴포넌트 캡슐화 | 런타임 스타일 비용과 추가 추상화, 최신 React 렌더링 환경 고려 필요 | **3.4/5** |

### 11.2 선정: Tailwind CSS + CSS Variables

펫프렌즈형 화면은 모바일 카드, 바텀 내비게이션, 배지, 바텀시트 등 작은 UI 조합이 많고 반응형 분기가 비교적 명확하다. Tailwind CSS를 사용하면 빠르게 조합할 수 있고, 브랜드 색상·간격·radius는 CSS Variables로 관리할 수 있다.

```css
:root {
  --color-primary: #ff3f78;
  --color-surface: #ffffff;
  --color-background: #f6f1f1;
  --mobile-app-width: 430px;
  --radius-card: 16px;
}
```

### 11.3 레이아웃 원칙

- 작은 화면: 서비스 영역 `width: 100%`
- 넓은 화면: 서비스 영역 `max-width: 430px`, 중앙 배치
- 좌우 프로모션: 데스크톱 전용이며 핵심 기능과 분리
- 하단 내비게이션과 채팅 입력창: viewport 전체가 아니라 중앙 모바일 컨테이너를 기준으로 정렬
- 높이: `100vh`보다 `100dvh` 우선
- iOS: `env(safe-area-inset-bottom)` 반영
- 앱의 주요 기능은 좌우 프로모션 영역이 없어도 전부 사용 가능해야 함

Tailwind 도입이 팀 코드 가독성을 크게 떨어뜨린다는 PoC 결과가 나오면 CSS Modules로 변경할 수 있다. 두 방식을 무분별하게 혼합하지 않는다.

---

## 12. 테스트 도구

### 12.1 단위·컴포넌트 테스트 후보

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| Vitest + Testing Library | Vite 설정과 통합이 좋고 실행이 빠름, 사용자 관점 테스트 | 브라우저 고유 동작은 E2E 필요 | **4.8/5** |
| Jest + Testing Library | 생태계와 자료가 많음 | Vite 프로젝트에서 설정 중복이 생길 수 있음 | **4.0/5** |
| 테스트 미도입 | 초기 설정 시간이 없음 | 채팅 상태 전이와 실패 복구 회귀 위험이 큼 | **1.5/5** |

### 12.2 E2E 테스트 후보

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| Playwright | Chromium·WebKit·Firefox 지원, 병렬화와 tracing, 모바일 viewport 검증 | 테스트 환경과 데이터 준비 필요 | **4.8/5** |
| Cypress | 풍부한 디버깅 UI와 생태계 | 다중 탭·브라우저 동작에서 Playwright와 차이가 있음 | **4.2/5** |
| Selenium | 다양한 언어와 기존 인프라 활용 | 프론트엔드 팀 기준 설정과 실행 경험이 무거움 | **3.0/5** |

### 12.3 선정

- 단위 테스트: Vitest
- 컴포넌트 상호작용: Testing Library
- 핵심 사용자 흐름: Playwright

우선 자동화할 핵심 흐름은 다음과 같다.

1. 로그인 및 프로필 등록
2. 채팅 메시지 전송, 스트리밍 완료 및 재시도
3. 대화 전환 후 입력·스크롤 복원
4. 추천 조건 입력 및 수정
5. 찜 낙관적 업데이트와 실패 롤백
6. 사진 업로드 검증
7. VTON 작업 생성, 이탈 및 재진입 후 상태 복구
8. 모바일 viewport와 데스크톱 중앙 고정 레이아웃

---

## 13. Storybook 도입 검토

### 13.1 후보 비교

| 후보 | 장점 | 단점 | 평가 |
|---|---|---|---:|
| Storybook | 앱과 분리된 컴포넌트 개발, 다양한 상태 문서화, 디자이너 공유 | story 작성·유지 비용 | **4.3/5** |
| 앱 내부 UI Playground | 설정이 단순하고 실제 앱 환경과 동일 | 운영 코드와 섞이고 문서·테스트 도구가 부족 | **3.2/5** |
| 별도 도구 없음 | 초기 비용 없음 | 오류·빈 결과·로딩 등 재현하기 어려운 상태 검토가 불편 | **2.5/5** |

### 13.2 선정: 핵심 공통 컴포넌트부터 제한 도입

Storybook은 앱을 실행하지 않고 컴포넌트의 상태별 모습을 확인하는 독립 개발 환경이다. 모든 페이지에 의무화하지 않고 재사용성과 상태 수가 높은 컴포넌트에 우선 적용한다.

- Button
- Input 및 Select
- ChatMessage
- ProductCard
- WishlistButton
- BottomSheet
- Toast
- FittingJobCard
- EmptyState 및 ErrorState
- BottomNavigation

각 컴포넌트에는 가능한 경우 기본, 로딩, 오류, 비활성화, 긴 텍스트 및 모바일 너비 상태를 작성한다.

### 13.3 도입 보류 조건

프론트엔드 인원이 1명이고 MVP 일정이 매우 촉박한 경우 첫 구현 단계에서는 보류할 수 있다. 이 경우에도 공통 컴포넌트가 안정화되는 시점에는 다시 검토한다.

---

## 14. API 계약 및 인증

### 14.1 API 타입 관리 후보

| 후보 | 장점 | 단점 | 권고 |
|---|---|---|---|
| OpenAPI 기반 코드 생성 | Spring DTO와 프론트 타입의 불일치 감소 | 생성 규칙과 CI 구성이 필요 | **선정** |
| 프론트 수동 타입 작성 | 초기 진입이 빠름 | 백엔드 변경 시 타입이 조용히 어긋남 | 비권고 |
| 공용 TypeScript 패키지 | 단일 타입 소스 가능 | Java Spring과 직접 공유하기 어려움 | 부적합 |

Spring에서 OpenAPI 명세를 제공하고 프론트엔드는 이를 기반으로 타입 또는 API 클라이언트를 생성한다. 생성 코드를 직접 수정하지 않으며, 명세 변경 여부를 CI에서 확인한다.

### 14.2 인증 권고

인증 방식은 백엔드와 별도로 확정해야 하지만 브라우저 보안을 고려하면 다음을 우선 검토한다.

- 세션 또는 refresh token은 `HttpOnly`, `Secure`, 적절한 `SameSite` 쿠키 사용
- access token을 사용할 경우 메모리 보관과 만료 복구 정책 검토
- 민감 토큰을 장기간 `localStorage`에 저장하지 않음
- 쿠키 인증 시 CSRF 정책과 CORS credential 설정을 함께 설계
- 사진 URL과 다운로드 URL은 필요 시 짧은 만료 시간을 가진 signed URL 사용

---

## 15. 권고 디렉터리 구조

도메인 중심 구조를 사용하되 공통 레이어를 명확하게 분리한다.

```text
src/
├─ app/
│  ├─ router/
│  ├─ providers/
│  └─ styles/
├─ pages/
├─ features/
│  ├─ auth/
│  ├─ profile/
│  ├─ conversation/
│  ├─ recommendation/
│  ├─ wishlist/
│  └─ fitting/
├─ entities/
│  ├─ product/
│  ├─ message/
│  └─ member/
├─ shared/
│  ├─ api/
│  ├─ ui/
│  ├─ hooks/
│  ├─ lib/
│  ├─ config/
│  └─ types/
└─ main.tsx
```

구조 자체보다 다음 의존성 방향을 지키는 것이 중요하다.

- `shared`는 특정 도메인을 알지 못한다.
- 도메인 API와 Query Key는 해당 도메인 내부에 둔다.
- 페이지는 기능을 조합하고 세부 비즈니스 로직을 직접 소유하지 않는다.
- 공통 컴포넌트에 특정 상품·대화 도메인 규칙을 넣지 않는다.

---

## 16. 미선정 및 추가 협의 항목

| 항목 | 필요한 결정 | 협의 대상 |
|---|---|---|
| 인증 | 세션 쿠키, JWT 및 갱신 방식 | 프론트엔드·백엔드 |
| AI 스트림 포맷 | SSE framing 또는 NDJSON | 프론트엔드·백엔드·AI |
| 스트림 중단 | 브라우저 연결 중단 시 서버 작업도 취소할지 | 백엔드·AI |
| 멱등성 | 메시지, 찜, VTON 요청의 idempotency key | 프론트엔드·백엔드 |
| VTON 상태 | 폴링 주기, SSE 전환 여부, timeout | 프론트엔드·백엔드 |
| 이미지 업로드 | 직접 업로드 또는 signed URL 방식 | 프론트엔드·백엔드·인프라 |
| 브라우저 지원 | iOS Safari, Android Chrome 최소 버전 | 기획·프론트엔드 |
| Web Push | 지원 플랫폼과 권한 요청 시점 | 기획·프론트엔드·백엔드 |
| 모니터링 | 오류·성능·사용자 행동 추적 도구 | 팀 전체 |
| 접근성 | 목표 수준과 키보드·스크린리더 검증 범위 | 기획·디자인·프론트엔드 |

---

## 17. 기술 검증 PoC 계획

스택을 문서만으로 확정하지 않고 위험도가 높은 항목을 작은 PoC로 검증한다.

### 17.1 PoC 범위

1. Vite 기반 모바일 중앙 고정 레이아웃
2. Spring mock API와 ky 통신
3. TanStack Query 기반 대화 조회 및 찜 낙관적 업데이트
4. Zustand 기반 채팅방별 작성 중 메시지 복원
5. React Hook Form + Zod 프로필·이미지 검증
6. POST Fetch Stream 기반 한글 응답 렌더링
7. VTON mock 작업 폴링과 화면 재진입 복구
8. Playwright 모바일·데스크톱 viewport 테스트
9. 핵심 컴포넌트 3종의 Storybook 작성

### 17.2 통과 기준

- 모바일 및 데스크톱에서 중앙 앱 너비와 fixed 요소가 정상 정렬됨
- 스트리밍 중 한글 깨짐과 JSON 파싱 오류가 없음
- 중복 클릭이 한 번의 서버 요청으로 처리됨
- 요청 실패 후 기존 메시지와 조건이 유지됨
- 대화 전환 후 작성 중 메시지와 스크롤 위치가 복원됨
- 찜 요청 실패 시 UI가 이전 상태로 롤백됨
- VTON 페이지 재진입 후 서버 작업 상태가 복구됨
- 주요 흐름이 Chromium과 WebKit 모바일 viewport에서 통과함

### 17.3 PoC 이후 확정 절차

```text
후보 비교
  ↓
PoC 구현
  ↓
성능·복잡도·개발 경험 기록
  ↓
팀 리뷰
  ↓
최종 스택 확정
  ↓
중요 결정은 ADR 작성
```

---

## 18. 최종 권고안

LOOK DDAK MVP의 프론트엔드는 `React + Vite + TypeScript`를 기반으로 구성한다. Spring Boot가 API와 비즈니스 로직을 소유하고, 프론트엔드는 모바일 중심 SPA로서 사용자 상호작용과 화면 상태를 담당한다.

상태는 성격에 따라 분리한다. 서버가 원본인 대화, 상품, 찜 및 VTON 작업은 TanStack Query로 관리하고, 작성 중 메시지와 패널 상태 등 클라이언트 전용 전역 상태만 Zustand로 관리한다. 폼은 React Hook Form과 Zod를 사용하며, 일반 REST 요청은 ky, AI 단방향 응답은 Native Fetch Stream을 사용한다.

Next.js, Redux Toolkit, Axios, SSE 및 WebSocket은 배제된 기술이 아니라 현재 요구사항에서 우선순위가 낮은 대안이다. 문서에 정의한 재검토 조건이 충족되면 PoC와 평가표를 갱신하여 다시 결정한다.

---

## 19. 참고 자료

- [Vite 공식 문서](https://vite.dev/guide/)
- [Next.js App Router 공식 문서](https://nextjs.org/docs/app)
- [React Router 공식 문서](https://reactrouter.com/)
- [TanStack Query 공식 문서](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Zustand 공식 문서](https://zustand.docs.pmnd.rs/)
- [ky 공식 문서](https://github.com/sindresorhus/ky)
- [React Hook Form 공식 문서](https://react-hook-form.com/)
- [Zod 공식 문서](https://zod.dev/)
- [MDN Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events)
- [MDN Streams API](https://developer.mozilla.org/docs/Web/API/Streams_API)
- [Storybook 공식 문서](https://storybook.js.org/docs/)
- [Vitest 공식 문서](https://vitest.dev/)
- [Playwright 공식 문서](https://playwright.dev/)

