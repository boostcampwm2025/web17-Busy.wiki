
## 목적

이 문서는 프로필 화면의 서버 상태 관리 구조를 설명한다.

팀원이 다음 코드를 읽을 때 source of truth와 cache 갱신 정책을 빠르게 파악할 수 있도록 돕는다.

- `apps/web/src/components/profile/ProfileView.tsx`
- `apps/web/src/components/profile/ProfileInfo/ProfileInfo.tsx`
- `apps/web/src/components/profile/ProfileInfo/ProfileActionButton.tsx`
- `apps/web/src/components/modals/UserListModal/UserListModal.tsx`
- `apps/web/src/hooks/profile/*`
- `apps/web/src/api/queryKeys/profiles.ts`

## 핵심 결론

프로필 서버 상태의 source of truth는 TanStack Query cache다.

`useProfileStore`는 더 이상 사용하지 않는다.

| 상태 | 관리 위치 |
| --- | --- |
| 프로필 조회 결과 | `queryKeys.profiles.detail(userId)` |
| 프로필 수정 결과 | profile query cache patch + invalidate |
| 팔로우 상태/count | profile query cache patch + invalidate |
| 프로필 수정 form 입력값 | component state |
| 모달 open/type/props | zustand `useModalStore` |
| 인증 token/persist/logout | 별도 auth 이슈 범위 |

## 변경 전 구조

```mermaid
flowchart TD
  ProfileView --> Effect[useEffect]
  Effect --> API[getUser userId]
  API --> Store[useProfileStore.profile]
  Store --> ProfileInfo
  ProfileInfo --> UpdateAPI[updateProfile]
  UpdateAPI --> StorePatch[updateProfileInfo]
  ProfileActionButton --> FollowAPI[addFollow/removeFollow]
  FollowAPI --> ToggleStore[toggleFollow]
  UserListModal --> CountStore[increment/decrement followingCount]
  ToggleStore --> Store
  CountStore --> Store
```

문제:

- `GetUserDto`가 zustand에 저장되어 서버 상태 cache가 중복됨
- profile page와 follow modal이 같은 profile resource를 서로 다른 방식으로 보정함
- stale/fresh, invalidation, rollback 정책을 사용할 수 없음
- `PATCH /user` 응답은 `{ success: true }`인데 프론트 타입은 `Profile`로 잘못 선언되어 있었음

## 변경 후 구조

```mermaid
flowchart TD
  ProfileView --> ProfileQuery[useProfileQuery userId]
  ProfileQuery --> GetUser[getUser userId]
  GetUser --> ProfileCache[queryKeys.profiles.detail userId]
  ProfileCache --> ProfileInfo
  ProfileCache --> FollowStats

  ProfileInfo --> UpdateMutation[useUpdateProfileMutation userId]
  UpdateMutation --> UpdateAPI[PATCH /user]
  UpdateMutation --> PatchProfile[patch profile cache]
  UpdateMutation --> PatchAuth[patch auth.me nickname]
  UpdateMutation --> RevalidateProfile[invalidate profile cache]
  UpdateMutation --> RevalidateAuth[invalidate auth.me]

  ProfileActionButton --> FollowMutation[useProfileFollowMutation]
  FollowMutation --> FollowAPI[POST/DELETE /follow]
  FollowMutation --> PatchTarget[patch target profile]
  FollowMutation --> PatchViewer[patch viewer profile]
  FollowMutation --> RevalidateFollow[invalidate affected profiles]
```

## Query Key

```ts
queryKeys.profiles.detail(userId)
```

정의 위치:

```txt
apps/web/src/api/queryKeys/profiles.ts
```

의미:

- 특정 사용자 프로필 상세
- `getUser(userId)` 응답 cache
- `nickname`, `bio`, `profileImgUrl`, `followerCount`, `followingCount`, `isFollowing` 포함

## 주요 파일

| 파일 | 역할 |
| --- | --- |
| `api/queryKeys/profiles.ts` | profile query key 정의 |
| `hooks/profile/use-profile-query.ts` | `getUser(userId)` query |
| `hooks/profile/use-profile-mutations.ts` | profile edit, follow/unfollow mutation |
| `hooks/profile/profile-cache-updaters.ts` | profile cache patch helper |
| `ProfileView.tsx` | profile query 조회 후 화면 구성 |
| `ProfileInfo.tsx` | profile edit form local state 관리 |
| `ProfileActionButton.tsx` | follow mutation 실행 |
| `UserListModal.tsx` | modal list local item 상태만 보정 |

## 프로필 수정 정책

`PATCH /user`의 실제 응답:

```ts
type UpdateProfileResult = {
  success: boolean;
};
```

서버가 수정된 profile DTO 전체를 반환하지 않으므로, mutation 성공 후 응답 데이터로 cache를 덮어쓰지 않는다.

대신 다음 순서로 처리한다.

1. mutation 변수의 `nickname`, `bio`로 `queryKeys.profiles.detail(userId)` cache patch
2. 현재 로그인 사용자 정보인 `queryKeys.auth.me`의 `nickname` patch
3. profile detail query invalidate
4. auth.me query invalidate

```mermaid
sequenceDiagram
  participant UI as ProfileInfo
  participant M as useUpdateProfileMutation
  participant API as PATCH /user
  participant PC as profiles.detail cache
  participant AC as auth.me cache

  UI->>M: mutate nickname, bio
  M->>API: PATCH /user
  API-->>M: success true
  M->>PC: patch nickname, bio
  M->>AC: patch nickname
  M->>PC: invalidate
  M->>AC: invalidate
```

## 팔로우 정책

팔로우/언팔로우는 두 profile cache에 영향을 줄 수 있다.

| 대상 | 갱신 값 |
| --- | --- |
| target user profile | `isFollowing`, `followerCount` |
| viewer user profile | `followingCount` |

viewer와 target이 같은 경우 viewer count patch는 생략한다.

```mermaid
sequenceDiagram
  participant UI as ProfileActionButton
  participant M as useProfileFollowMutation
  participant API as /follow
  participant T as target profile cache
  participant V as viewer profile cache

  UI->>M: mutate targetUserId, viewerUserId, wasFollowing
  M->>API: addFollow/removeFollow
  API-->>M: success
  M->>T: patch isFollowing, followerCount
  M->>V: patch followingCount
  M->>T: invalidate
  M->>V: invalidate
```

## Zustand 경계

이번 구조에서 zustand는 profile 서버 상태를 저장하지 않는다.

유지되는 zustand 역할:

- `useModalStore`: modal open/type/props
- `useAuthStore`: 기존 UI auth bridge
- player 관련 store: client interaction state

제외한 범위:

- auth token persist
- logout 정리
- 401 interceptor 통합

위 항목은 auth 구조 이슈에서 별도로 다룬다.

## 검증 포인트

수동 확인:

- 프로필 이름 수정 직후 UI 반영
- 새로고침 후 수정 값 유지
- 팔로우 버튼 클릭 후 follower count 반영
- 내 프로필에서 다른 사용자를 follow/unfollow한 뒤 following count 반영

자동 확인:

```bash
pnpm -C apps/web check-types
```

## 관련 이슈

- `#354` ProfileStore 서버 상태를 query cache로 전환
- `#336` 사용하지 않는 refresh/override store 제거
- `#318` 서버 상태 정합성 개선 및 react-query 기반 캐시 전환
- `#319` 인증 상태 zustand persist 전환 및 로그아웃 로직 통합
