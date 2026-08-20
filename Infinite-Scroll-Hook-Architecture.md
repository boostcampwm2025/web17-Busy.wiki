## 목적

이 문서는 무한 스크롤 화면 5곳(피드, 프로필 격자, 프로필 게시글, 유저 검색, 팔로워·팔로잉 모달)이 공유하는 훅 구조를 설명한다.

독자가 다음 코드를 읽을 때 계층 구조와 공개 API의 근거를 빠르게 파악할 수 있도록 돕는다.

- `apps/web/src/hooks/use-infinite-scroll.ts`
- `apps/web/src/api/internal/post.ts`
- `apps/web/src/api/queryKeys/users.ts`
- `apps/web/src/hooks/profile/profile-cache-updaters.ts`
- `apps/web/src/components/feed/FeedView.tsx`
- `apps/web/src/components/profile/ProfileView.tsx`
- `apps/web/src/components/profile/ProfilePostsFeed.tsx`
- `apps/web/src/components/modals/UserListModal/UserListModal.tsx`
- `apps/web/src/hooks/search/useUserSearch.ts`

## 핵심 결론

무한 스크롤 로직은 `use-infinite-scroll.ts` 훅 하나가 담당한다.

목록 API 응답 형태를 훅에 맞추는 책임은 훅이 아니라 `api/internal/*.ts`가 진다. 훅은 `{ items, hasNext, nextCursor }` 계약 하나만 안다.

| 상태 | 관리 위치 |
| --- | --- |
| 목록 항목 | query cache에서 파생 (`useMemo`), 로컬 state 복사 없음 |
| 다음 페이지 존재 여부 | `query.hasNextPage` |
| 센티넬 노출 여부 | `react-intersection-observer`의 `useInView` |
| 중복 요청 방지 | `useRef` 기반 in-flight 플래그 |
| 팔로우 상태(목록 내) | mutation이 query cache를 직접 patch, 로컬 보정 없음 |

## 변경 전 구조: 3층

```mermaid
flowchart TD
  FeedView --> useFeedInfiniteScroll
  ProfileView --> useInfiniteScroll
  ProfilePostsFeed --> useInfiniteScroll
  UserListModal --> useInfiniteScroll
  useUserSearch --> useInfiniteScroll

  useFeedInfiniteScroll --> Core[use-infinite-query-scroll]
  useInfiniteScroll --> Core

  Core --> Query[useInfiniteQuery]
  Core --> LocalState["items state + 동기화 useEffect"]
  LocalState --> setItems[setItems 외부 노출]
  setItems --> UserListModal
```

문제:

- `use-infinite-query-scroll`(core)의 호출자가 `useInfiniteScroll` 하나뿐인데도 `TPage` 제네릭과 `selectItems`/`getHasNext`/`getNextCursor` accessor 3개를 매번 주입받는 구조였다
- `useFeedInfiniteScroll`은 새 책임 없이 `items → posts` 별칭만 하는 계층이었다
- query cache 파생값을 `items` state로 복사하고 `setItems`를 외부에 노출했다. `UserListModal`이 팔로우 토글 후 이 `setItems`로 로컬 배열을 직접 고쳤는데, cache가 갱신될 때마다 동기화 effect가 그 local state를 덮어써서 **다음 페이지를 불러오면 팔로우 상태가 되돌아가는 버그**가 있었다

## 변경 후 구조: 1층

```mermaid
flowchart TD
  FeedView --> useInfiniteScroll
  ProfileView --> useInfiniteScroll
  ProfilePostsFeed --> useInfiniteScroll
  UserListModal --> useInfiniteScroll
  useUserSearch --> useInfiniteScroll

  useInfiniteScroll --> Query[useInfiniteQuery]
  useInfiniteScroll --> Derived["items = useMemo(query cache)"]
  useInfiniteScroll --> InView[useInView 센티넬]
  useInfiniteScroll --> Guard[loadMore in-flight ref 가드]

  APIInternal["api/internal/post.ts"] -->|"{items, hasNext, nextCursor}"| Query

  FollowMutation[useProfileFollowMutation] --> CacheUpdater[setFollowStateInUserListCaches]
  CacheUpdater -->|"query cache patch"| Query
```

`use-infinite-scroll.ts` 하나가 센티넬 관측, `useInfiniteQuery` 설정, 목록 파생, in-flight 가드, 트리거 effect를 전부 담당한다. 97줄이다.

## 왜 accessor 주입이 아니라 API 계층 정규화인가

통합 전에는 페이지 형태를 모르는 core에 `selectItems`/`getHasNext`/`getNextCursor`를 어댑터가 주입하는 구조였다. 이 유연성은 실제로 쓰인 적이 없다 — 호출자가 어댑터 하나뿐이었다.

대신 `api/internal/post.ts`의 목록 함수 4개가 이미 서버 DTO를 같은 형태로 변환해서 반환하고 있었다.

```ts
// api/internal/post.ts
export const getUserProfilePosts = async (userId, cursor, limit) => {
  const { data } = await internalClient.get<FindByUserDto>(...);
  return { items: data.posts, hasNext: data.hasNext, nextCursor: data.nextCursor };
};
```

`getFeedPosts`만 raw `FeedResponseDto`(`posts` 필드, 복합 커서)를 그대로 반환해서 `useFeedInfiniteScroll`이라는 별도 계층이 필요했다. 이 함수도 같은 형태로 맞추자 별도 계층의 존재 이유가 사라졌다.

새 목록 화면을 추가할 때는 훅에 accessor를 넘기는 대신, `api/internal/*.ts`에서 응답을 `{ items, hasNext, nextCursor }`로 맞춰서 반환한다.

## Query Key

무한 스크롤이 쓰는 query key는 리소스 기준으로 묶여 있다. "무한 스크롤인지 여부"는 키를 묶는 축이 아니다 — UI가 페이지네이션 방식을 바꿔도 키와 캐시 갱신 로직은 그대로 유지되어야 하기 때문이다.

| Key | 정의 위치 | 같은 프리픽스를 공유하는 이유 |
| --- | --- | --- |
| `queryKeys.posts.feed(params)` | `api/queryKeys/posts.ts` | — |
| `queryKeys.posts.profile(userId)` | `api/queryKeys/posts.ts` | `posts.profiles` 프리픽스 공유. 같은 사용자의 게시글이라서 (격자 vs 피드) |
| `queryKeys.posts.profileFull(userId)` | `api/queryKeys/posts.ts` | 위와 동일 |
| `queryKeys.users.list(title, userId)` | `api/queryKeys/users.ts` (신규) | `users.lists` 프리픽스 공유. 팔로우 결과를 팔로워·팔로잉 목록 양쪽에 함께 반영해야 해서 |
| `['search', 'users', ...]` | `hooks/search/useUserSearch.ts` (raw, 미정리) | — |

`post-cache-updaters.ts`의 `getPostCacheKeys`처럼, 게시글 좋아요·삭제가 `detail`과 목록 캐시를 함께 갱신해야 하는 것과 같은 이유로 `profile`/`profileFull`이 한 프리픽스를 공유한다. 이 관계는 `test/query-keys.test.ts`가 고정한다.

## 팔로우 상태 캐시 갱신

```mermaid
sequenceDiagram
  participant UI as ProfileActionButton
  participant M as useProfileFollowMutation
  participant API as /follow
  participant PC as profiles.detail cache
  participant UC as users.list cache (열린 모든 목록)

  UI->>M: mutate targetUserId
  M->>API: addFollow/removeFollow
  API-->>M: success
  M->>PC: applyFollowResultToProfileCaches
  M->>UC: setFollowStateInUserListCaches
```

`setFollowStateInUserListCaches`는 `queryKeys.users.lists` 프리픽스로 열려 있는 모든 팔로워·팔로잉 목록 query를 찾아, `{ pages: [{ items: [...] }] }` 구조를 따라 내려가며 대상 사용자의 `isFollowing`만 교체한다. `UserListModal`은 더 이상 로컬 state를 보정하지 않는다.

## 측정: 파생 상태 제거의 트레이드오프

측정 하네스(`e2e/infinite-scroll-measurement.spec.ts`)로 baseline 대비 확인했다. 10세션, 5페이지 스크롤 기준.

| Mode | 요청 수 | 중복 | 응답~다음 요청 간격(중앙값) | 전체 적재 시간(평균) |
| --- | ---: | ---: | ---: | ---: |
| baseline | 13 | 8 | 303ms | 2520.1ms |
| after-388 (in-flight 가드) | 5 | 0 | 304ms | 2261.3ms |
| after-387 (고정 지연 제거) | 5 | 0 | 2ms | 764.5ms |
| **after-344 (이 변경)** | **5** | **0** | **48ms** | **952.8ms** |

요청 수와 중복은 회귀 없음. 응답~다음 요청 간격이 2ms에서 48ms로 늘었다.

원인: 로컬 state 복사본이 있을 때는 `items` state가 아직 이전 배열인 렌더 시점에 다음 요청이 나갔다 — 새 페이지가 화면에 그려지기 전에 네트워크 요청이 겹쳐 있었다. 파생 상태를 없앤 지금은 도착한 페이지를 커밋한 뒤에 다음 요청이 나가므로, 그 48ms는 카드 12장 렌더 비용이다.

파생 상태만 원복한 프로브로 원인을 격리해 재현했다(48ms → 3ms로 복귀). `next dev` 기준 수치라 프로덕션 빌드에서는 렌더 비용이 더 작다. 렌더와 요청을 다시 겹치려면 "화면에 그리기 전에 다음 페이지 프리페치"가 필요한데, 이는 별도 기능이라 이번 범위에 넣지 않았다.

## 주요 파일

| 파일 | 역할 |
| --- | --- |
| `hooks/use-infinite-scroll.ts` | 센티넬 관측, `useInfiniteQuery` 설정, 목록 파생, in-flight 가드 |
| `hooks/use-infinite-scroll.test.ts` | 복합 커서, dedupe, initialItems, cache 파생, 중복 요청 방지 회귀 테스트 |
| `api/internal/post.ts` | 목록 API 응답을 `{items, hasNext, nextCursor}`로 정규화 |
| `api/queryKeys/users.ts` | 팔로워·팔로잉 목록 query key factory |
| `hooks/profile/profile-cache-updaters.ts` | 팔로우 결과를 profile cache와 user-list cache에 반영 |

## 검증 포인트

자동 확인:

```bash
pnpm -C apps/web check-types
pnpm -C apps/web test
INFINITE_SCROLL_MEASUREMENT_MODE=<label> pnpm -C apps/web measure:infinite-scroll
```

수동 확인:

- 피드: Playwright로 라우트를 mock하고 스크롤해 3페이지가 각 1회씩 요청되는지, 마지막 페이지 항목까지 렌더되는지 확인
- 프로필 게시글: 측정 하네스로 요청 수·중복 확인
- 프로필 격자 / 유저 검색 / 팔로워·팔로잉 모달: 단위 테스트로만 확인. 브라우저 수동 확인은 아직 하지 않음

## 남은 한계

- 프로필 격자·유저 검색·팔로우 모달 3곳은 브라우저 기준 수동 검증이 없다
- `dedupePosts`(서버가 페이지 간 중복 게시글을 줄 수 있어 붙인 방어 코드) 존치 여부는 서버 측 중복 제거(#392)가 끝난 뒤 판단해야 한다
- `useUserSearch.ts`의 `['search', 'users', ...]`는 아직 raw key다. `queryKeys/users.ts`처럼 도메인 파일로 옮기는 작업이 남아 있다(#379)
- 렌더-요청 직렬화가 사라지며 생긴 48ms 트레이드오프를 프리페치로 되돌릴지는 결정하지 않았다

## 다음 단계

- 위 세 화면의 Playwright 시각 기록 추가(#365와 연계 가능)
- `search` query key 도메인 파일 추가(#379)
- 프리페치 도입 여부 결정을 위한 이슈 등록

## 관련 이슈

- `#344` InfiniteScroll wrapper 통합 및 공개 API 정리
- `#387` 무한 스크롤이 페이지 요청 전에 300ms를 고정 대기함
- `#388` loadMore 가드가 지연 앞에 있어 페이지가 중복 요청될 수 있음
- `#379` users/search query key 도메인 파일 추가
- `#392` 피드 조합 알고리즘 정리
- `#393` 무한 스크롤 훅 결함 정리 (에픽)
- `#318` [FE] 서버 상태 정합성 개선 및 react-query 기반 캐시 전환 (상위 에픽)
