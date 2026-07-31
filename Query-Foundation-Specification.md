# Query Foundation Specification

## 목적

이 문서는 `apps/web`의 TanStack Query 기반 서버 상태 관리 명세다.

Query 관련 코드를 읽을 때 다음 내용을 빠르게 파악할 수 있도록 돕는다.

- QueryProvider가 어디에서 앱에 연결되는지
- query key를 어디에서 정의하고 어떻게 사용해야 하는지
- 서버 상태와 UI 상태의 경계가 어디인지
- mutation 이후 cache update와 invalidation을 어떤 기준으로 선택하는지
- migration bridge로 남아 있는 zustand store가 어떤 역할인지

## 적용 범위

이 명세는 다음 코드에 적용된다.

- `apps/web/src/components/QueryProvider.tsx`
- `apps/web/app/layout.tsx`
- `apps/web/src/api/queryKeys.ts`
- `apps/web/src/api/index.ts`
- TanStack Query를 사용하는 `apps/web/src/hooks/**`
- 서버 상태를 조회하거나 변경하는 `apps/web/src/api/internal/**`

이 문서는 다음 범위는 직접 다루지 않는다.

- 백엔드 API 응답 DTO 변경
- 전체 E2E 테스트 전략
- 모든 zustand store 제거
- 모든 파일/폴더 구조 리팩토링

## 핵심 원칙

서버에서 가져온 데이터는 TanStack Query cache를 기준으로 관리한다.

zustand는 client UI state에 사용한다.

| 상태 종류 | 관리 위치 |
| --- | --- |
| 서버에서 조회한 사용자 정보 | Query cache |
| playlist 목록/상세 | Query cache |
| feed 목록 | Query cache |
| profile post 목록 | Query cache |
| post detail | Query cache |
| comments | Query cache |
| liked users | Query cache |
| modal open/type/props | zustand |
| player queue | zustand |
| notification overlay | zustand |
| local UI preference | zustand |
| migration bridge | zustand, 임시 허용 |

## QueryProvider

`QueryProvider`는 앱 전체에 `QueryClient`를 제공한다.

| 항목 | 위치 |
| --- | --- |
| Provider 구현 | `apps/web/src/components/QueryProvider.tsx` |
| 앱 연결 위치 | `apps/web/app/layout.tsx` |

역할:

- `QueryClient` 생성
- `QueryClientProvider`로 앱 트리 감싸기
- 앱 전체에서 같은 query cache를 공유하게 만들기

주의:

- `QueryClient`는 렌더링마다 새로 만들지 않는다.
- provider는 client component boundary 안에 둔다.

## Query Key Factory

query key는 `queryKeys`에서 중앙 관리한다.

| 항목 | 위치 |
| --- | --- |
| query key 정의 | `apps/web/src/api/queryKeys.ts` |
| barrel export | `apps/web/src/api/index.ts` |

각 파일에서 직접 문자열 배열을 만들지 않고 `queryKeys`를 사용한다.

현재 주요 query key:

| 도메인 | Query Key | 의미 |
| --- | --- | --- |
| auth | `queryKeys.auth.me` | 현재 인증 사용자 |
| playlist | `queryKeys.playlists.all` | 플레이리스트 목록 |
| playlist | `queryKeys.playlists.detail(playlistId)` | 플레이리스트 상세 |
| post | `queryKeys.posts.feed(params)` | 홈 피드 목록 |
| post | `queryKeys.posts.profile(userId)` | 프로필 게시글 목록 |
| post | `queryKeys.posts.detail(postId)` | 게시글 상세 |
| post | `queryKeys.posts.comments(postId)` | 게시글 댓글 목록 |
| post | `queryKeys.posts.likedUsers(postId)` | 좋아요 사용자 목록 |

## Query Key 작성 규칙

query key는 서버 리소스를 식별해야 한다.

규칙:

- query function이 의존하는 변수는 query key에 포함한다.
- list key와 detail key를 분리한다.
- 같은 리소스 계열은 같은 prefix를 공유한다.
- mutation이 영향을 주는 query key를 코드에서 명시한다.
- 화면 이름보다 서버 리소스 기준으로 이름을 정한다.

좋은 예:

```ts
queryKeys.posts.profile(userId);
queryKeys.posts.detail(postId);
queryKeys.posts.comments(postId);
```

피해야 할 예:

```ts
['profilePageData'];
['modalPost'];
['refreshFeed', nonce];
```

## 서버 상태와 UI 상태의 경계

Query cache와 zustand의 역할은 분리한다.

| 상태 | 관리 위치 | 이유 |
| --- | --- | --- |
| 현재 사용자 서버 응답 | Query cache | 서버 상태 |
| 로그인 여부 표시용 bridge | `useAuthStore` | 기존 UI 구독 유지 |
| playlist 목록 | Query cache | 여러 화면에서 공유 |
| feed 목록 | Query cache | invalidation 대상 |
| 댓글 목록 | Query cache | optimistic update/rollback 대상 |
| 모달 열림 상태 | zustand | client UI state |
| 플레이어 queue | zustand | client interaction state |

zustand를 서버 상태 cache로 사용하지 않는다.

피해야 하는 사용:

- 서버 목록 cache
- 서버 상세 cache
- stale 여부를 표현하지 못하는 refresh nonce
- 여러 화면의 서버 상태를 보정하는 override store

## Query 패턴

### List Query

목록 query는 같은 목록을 사용하는 화면들이 하나의 cache를 공유하게 한다.

예:

- `queryKeys.playlists.all`
- `queryKeys.posts.feed(params)`
- `queryKeys.posts.profile(userId)`

사용 기준:

- 목록을 생성/수정/삭제 결과와 연결해야 한다.
- mutation 이후 전체 목록 최신화가 필요하면 invalidate한다.

### Detail Query

상세 query는 특정 resource id를 query key에 포함한다.

예:

- `queryKeys.playlists.detail(playlistId)`
- `queryKeys.posts.detail(postId)`

사용 기준:

- 같은 id의 상세 데이터는 같은 cache를 사용한다.
- list와 detail이 같은 resource를 보여주면 mutation 이후 둘 다 update 또는 invalidate한다.

### Auth Query

현재 인증 사용자 정보는 `queryKeys.auth.me`를 사용한다.

현재 정책:

- `retry: false`
- `staleTime: 5 * 60 * 1000`

역할:

- `useAuthMe`는 auth query를 조회한다.
- `AuthBootstrap`은 query 결과를 기존 `useAuthStore`에 반영한다.
- `usePostReactions`는 별도 `authMe()` 호출 대신 같은 auth query cache를 사용한다.

인증 token persist, logout 정리, 401 interceptor 통합은 `#319` 범위다.

## Mutation 정책

mutation은 서버 상태 변경 이후 관련 query를 update 또는 invalidate해야 한다.

기본 정책:

- 목록 전체에 영향을 주면 list query invalidate
- 상세 데이터에 영향을 주면 detail query update 또는 invalidate
- 즉각적인 UI 반응이 필요하면 optimistic update 사용
- 실패 가능성이 있는 optimistic update는 rollback snapshot을 저장

## Invalidation 정책

다음 경우에는 cache 직접 patch보다 invalidation을 우선한다.

| 경우 | 이유 |
| --- | --- |
| 게시글 작성 후 feed/profile 목록 갱신 | 서버가 정렬/삽입 위치를 결정 |
| playlist 생성/수정/삭제 후 목록 갱신 | 목록 preview와 count가 바뀔 수 있음 |
| 홈 로고 클릭으로 feed 최신화 | 명시적 새로고침 의도 |
| 최신 목록 재조회가 더 안전한 경우 | 수동 patch보다 서버 응답 신뢰 |

예:

```ts
queryClient.invalidateQueries({
  queryKey: queryKeys.posts.feed(),
});
```

## Optimistic Update 정책

다음 경우에는 optimistic update를 사용한다.

| 경우 | 이유 |
| --- | --- |
| 좋아요 토글 | 즉각적인 UI 반응 필요 |
| 댓글 작성 | 작성 직후 댓글 목록 반영 필요 |

요구사항:

- `onMutate`에서 관련 query를 cancel한다.
- 이전 cache snapshot을 저장한다.
- optimistic value를 cache에 반영한다.
- 실패하면 `onError`에서 snapshot으로 rollback한다.
- 종료 시 관련 query를 invalidate한다.

## Migration Bridge

기존 UI가 zustand를 구독하고 있는 경우 Query cache와 zustand가 일시적으로 공존할 수 있다.

현재 허용되는 bridge:

| Store | 역할 | 제거 방향 |
| --- | --- | --- |
| `useAuthStore` | 기존 UI auth 구독 bridge | `#319`에서 persist/logout 정책과 함께 정리 |
| `usePostReactionOverridesStore` | post reaction UI bridge | `#336` 또는 post cache 공유 안정화 이후 제거 |

bridge 사용 규칙:

- 새 서버 상태 로직은 Query cache를 우선한다.
- bridge는 제거 시점을 문서화한다.
- bridge store에 새로운 서버 상태 필드를 추가하지 않는다.
- bridge 제거는 별도 cleanup PR에서 처리한다.

## 완료된 전환

| 영역 | 상태 | 관련 PR |
| --- | --- | --- |
| Query foundation | 완료 | `#339` |
| playlist 목록 cache | 완료 | `#340` |
| post like mutation | 완료 | `#342` |
| comments query cache | 완료 | `#345` |
| post content/delete cache policy | 완료 | `#346` |
| feed refresh invalidation | 완료 | `#347` |
| authMe query cache | 진행 중 | `#349` |

## 남은 작업

| 영역 | 이슈 | 목적 |
| --- | --- | --- |
| post detail/profile cache sharing | `#350` | 같은 post id cache 공유 정책 정리 |
| unused refresh/override store cleanup | `#336` | 남은 migration bridge 제거 |
| auth persist/logout policy | `#319` | 인증 저장/로그아웃 정책 정리 |
| InfiniteScroll wrapper API | `#344` | Query 기반 무한스크롤 공개 API 정리 |

## 코드 읽는 순서

Query 관련 코드를 처음 읽을 때는 다음 순서로 보면 된다.

1. `apps/web/src/components/QueryProvider.tsx`
2. `apps/web/app/layout.tsx`
3. `apps/web/src/api/queryKeys.ts`
4. `apps/web/src/hooks/playlist/use-playlists-query.ts`
5. `apps/web/src/hooks/post/use-post-like-mutation.ts`
6. `apps/web/src/hooks/post/use-post-comment-mutation.ts`
7. `apps/web/src/hooks/post/usePostReactions.ts`
8. `apps/web/src/hooks/auth/client/useAuthMe.ts`

## Query 관련 PR 체크리스트

Query 관련 PR은 한 번에 넓은 도메인을 바꾸지 않는다.

PR 본문에는 다음을 포함한다.

- 어떤 서버 상태의 source of truth를 바꿨는지
- 어떤 query key를 사용하는지
- mutation 이후 update/invalidate 정책
- 남겨둔 bridge store가 있다면 이유
- out of scope
- 검증 결과
