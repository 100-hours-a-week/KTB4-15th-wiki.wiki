## 1. 왜 OIDC 기반 인증인가

- GitHub Actions에서 AWS 리소스에 접근할 때, 장기 Access Key/Secret Key를 GitHub Secret으로 저장하지 않는다.
- 대신 워크플로가 실행될 때마다 GitHub의 OIDC Provider가 그 워크플로 실행 건에 한정된 단기 JWT를 발급하고, 이 토큰을 AWS STS의 `AssumeRoleWithWebIdentity`에 제시해서 짧게 유효한 임시 자격증명을 받는다.
- 장점: 유출될 장기 키 자체가 없고, 어떤 레포·브랜치·environment에서 발급된 토큰만 역할을 맡을 수 있는지 AWS 쪽 신뢰 정책(trust policy)으로 세밀하게 제한할 수 있다.

## 2. IAM Identity Provider 등록

계정당 한 번만 등록하면 이후 모든 레포·워크플로가 공유해서 사용한다.

- Provider: `token.actions.githubusercontent.com`
- Provider Type: OpenID Connect
- Audience(클라이언트 ID): `sts.amazonaws.com`

이 Provider가 없거나 Audience가 다르면, 신뢰 정책이 아무리 맞아도 `AssumeRoleWithWebIdentity` 자체가 거부된다.

## 3. 서비스 × build/deploy Role 분리

FE/BE/AI 각 서비스마다 build 전용 Role과 deploy 전용 Role을 따로 둔다. 최소 권한 원칙 때문이다 — 한 Role의 자격증명이 오용되더라도 피해 범위를 좁히기 위함.

| Role | 용도 | 필요 권한 |
|---|---|---|
| `<svc>-cd-build-role` | CI에서 빌드한 이미지를 ECR에 push | ECR 로그인, push |
| `<svc>-cd-deploy-role` | 운영 EC2에 배포 지시 | ECR 이미지 조회, SSM SendCommand/GetCommandInvocation |

예: FE는 `fe-cd-build-role` / `fe-cd-deploy-role`, BE는 `be-cd-build-role` / `be-cd-deploy-role` 패턴.

## 4. Trust Policy 구조

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": [
            "repo:<ORG>/<REPO>:environment:production",
            "repo:<ORG>/<REPO>:ref:refs/heads/main"
          ]
        }
      }
    }
  ]
}
```

- `aud`: 반드시 `sts.amazonaws.com` (기본값).
- `sub`: 어떤 워크플로 실행만 이 Role을 맡을 수 있는지 결정하는 핵심 조건.
  - job에 `environment:` 를 지정하면 → `repo:ORG/REPO:environment:NAME` 형식
  - `environment:` 없이 `push`/`pull_request` 트리거만 있으면 → `repo:ORG/REPO:ref:refs/heads/BRANCH` 형식
  - 같은 Role을 여러 트리거(예: `main` push + `production` environment)에서 맡아야 하면 배열로 여러 값을 나열한다 (`StringEquals`에 배열을 쓰면 OR 조건으로 평가됨).

## 5. 실전에서 걸렸던 함정 — Immutable subject claims

2026-09-22, FE CD의 `AssumeRoleWithWebIdentity`가 신뢰 정책이 전부 맞아 보이는데도 계속 실패한 적이 있다.

- 증상: `Error: Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity`
- 신뢰 정책의 `sub` 조건(`repo:100-hours-a-week/KTB4-15th-FE:environment:production`)과 IAM Identity Provider, GitHub Environment 이름까지 전부 확인했지만 문제없어 보였음.
- **결정적 확인 방법**: AWS CloudTrail → Event history에서 `AssumeRoleWithWebIdentity` 이벤트를 찾아 `userIdentity.userName`(= 실제 JWT의 `sub` claim)을 직접 열어봄.
  ```
  repo:100-hours-a-week@167328634/KTB4-15th-FE@1344806631:environment:production
  ```
- 원인: GitHub이 2026-07-15부터 도입한 **Immutable subject claims** — 이 날짜 이후 생성된 저장소는 `sub`에 조직/레포 이름 대신(또는 이름과 함께) **불변 owner ID·repo ID**를 `이름@ID` 형식으로 포함한다. 레포/조직 이름이 삭제 후 재사용돼도 신뢰 관계가 엉뚱한 주체에게 넘어가지 않도록 하기 위한 보안 강화 조치.
- 해결: 신뢰 정책의 `sub` 값을 CloudTrail에서 확인한 실제 값(`이름@ID` 포함)으로 교체.
- 참고: [GitHub Docs – Immutable subject claims](https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims), [GitHub Blog Changelog](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/)

**교훈**: 신뢰 정책과 GitHub 설정을 눈으로 대조하는 것만으로는 이런 미묘한 포맷 차이를 못 잡는다. `AssumeRoleWithWebIdentity`가 원인 불명으로 계속 거부되면, 신뢰 정책을 다시 읽기 전에 CloudTrail에서 실제 거부된 `sub` 값부터 확인하는 게 가장 빠르다.

## 6. Role ARN 관리 — GitHub Environment Variables

- Role ARN 자체는 비밀 값이 아니므로(민감정보 아님) GitHub Secret이 아니라 **Variable**로 관리한다 (`vars.FE_BUILD_ROLE_ARN`, `vars.FE_DEPLOY_ROLE_ARN` 등).
- Repository 레벨이 아니라 `production` **Environment** 레벨 Variable로 등록 — job에서 `environment: production`을 지정해야 이 값과 함께 environment 보호 규칙(필수 리뷰어, 배포 브랜치 제한 등)도 나중에 자유롭게 추가할 수 있는 지점이 된다.
- 워크플로에서는 `role-to-assume: ${{ vars.FE_BUILD_ROLE_ARN }}` 형태로 참조한다.

## 7. 디버깅 순서 (다음에 같은 문제가 나면)

1. GitHub Actions 워크플로 실행 로그에서 `role-to-assume`이 어떤 ARN으로 해석됐는지 확인 (`##[debug]` 로그, 필요하면 저장소 Secret에 `ACTIONS_STEP_DEBUG=true` 추가해서 활성화).
2. IAM 콘솔에서 해당 Role의 **Trust relationships** 탭 확인.
3. IAM 콘솔에서 **Identity providers** → `token.actions.githubusercontent.com`의 Audience 확인.
4. GitHub 저장소 **Settings → Environments**에서 environment 이름·브랜치 제한 확인.
5. 그래도 원인이 안 보이면 **CloudTrail → Event history**에서 `AssumeRoleWithWebIdentity`를 검색해 실제 요청의 `userIdentity.userName`(sub claim 원본)과 `errorMessage`를 직접 확인한다. 이게 가장 확실하다.