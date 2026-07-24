### 현재 수동 fetch/cache/zustand 보정 방식의 한계

현재 프론트엔드는 서버 상태를 하나의 공통 캐시가 아니라 화면별 local state와 zustand 보정 store로 관리하고 있다.

대표적인 예시는 다음과 같다.

- playlist 목록은 `ArchiveView`, `PlaylistPickerModal`, `usePlaylistRecommendations`가 각각 `getAllPlaylists()`를 호출하고 각자 `useState`에 저장한다.
- auth 상태는 `AuthBootstrap/useAuthMe`에서 전역 store에 반영되지만, `usePostReactions`에서도 `authMe()`를 별도로 호출한다.
- post 상태는 feed, profile feed, detail modal, reaction hook이 각각 별도 상태를 갖고, 좋아요/댓글 수/내용/삭제는 `usePostReactionOverridesStore`로 수동 보정한다.
- 목록 갱신은 `useFeedRefreshStore`, `usePlaylistRefreshStore`의 nonce bump로 처리한다.

이 방식의 한계는 “어떤 데이터가 최신 상태인지”를 코드 구조가 명확히 표현하지 못한다는 점이다.

- 같은 서버 리소스가 여러 local copy로 복제된다.
- mutation 이후 어떤 화면을 다시 불러와야 하는지 수동으로 맞춰야 한다.
- nonce store는 구체적인 stale query를 표현하지 못하고 전체 재조회 신호만 제공한다.
- override store는 서버 상태의 canonical cache가 아니라 화면 간 보정 레이어로 동작한다.
- optimistic update 실패 시 rollback 경로가 hook-local state와 zustand store에 흩어진다.
- 같은 API가 여러 화면에서 중복 호출될 수 있다.

결과적으로 화면별 stale data, 중복 fetch, rollback 누락, 특정 화면만 갱신되는 문제가 발생할 수 있다.

### TanStack Query 도입의 장점, 단점, 대안 비교

#### 대안 1. 현재 구조 유지

내용:

- `useState`, nonce store, override store를 유지하고 필요한 지점에 수동 동기화 로직을 추가한다.

장점:

- 새 라이브러리 도입이 없다.
- 변경 범위가 작아 보인다.
- 기존 코드를 즉시 크게 바꾸지 않아도 된다.

단점:

- source of truth 문제가 해결되지 않는다.
- stale data와 중복 fetch 가능성이 남는다.
- optimistic update와 rollback이 계속 수동 분산된다.
- 기능이 늘어날수록 동기화 코드가 더 복잡해진다.

판단:

- 선택하지 않는다.

#### 대안 2. Zustand로 서버 상태 store를 정식화

내용:

- playlist, auth, post, comments 등을 zustand store에 정규화해서 직접 cache처럼 관리한다.

장점:

- 이미 사용 중인 zustand를 활용할 수 있다.
- cache 구조를 팀이 직접 통제할 수 있다.
- UI 상태와 같은 방식으로 접근할 수 있다.

단점:

- stale 판단, retry, background refetch, invalidation, optimistic rollback을 직접 구현해야 한다.
- 현재 nonce/override 문제가 더 큰 custom cache로 확장될 위험이 있다.
- 서버 상태 관리 라이브러리가 이미 해결한 문제를 다시 구현하게 된다.

판단:

- 선택하지 않는다.

#### 대안 3. TanStack Query 도입

내용:

- 서버 상태를 query key 기반 cache로 관리하고, mutation 이후 invalidate/update/rollback 정책을 사용한다.

장점:

- 서버 상태의 source of truth를 query cache로 모을 수 있다.
- 같은 query key를 사용하는 화면들이 동일한 cache를 바라볼 수 있다.
- mutation 이후 어떤 데이터를 stale 처리할지 명시할 수 있다.
- optimistic update와 rollback 패턴을 표준화할 수 있다.
- `useQuery`, `useInfiniteQuery`, `useMutation`으로 fetch/mutation lifecycle을 일관되게 다룰 수 있다.
- 테스트 대상이 화면별 local state가 아니라 query cache 정책으로 좁아진다.

단점:

- QueryClientProvider와 query key 설계가 필요하다.
- 팀이 staleTime, gcTime, retry, refetchOnWindowFocus 같은 기본 동작을 이해해야 한다.
- migration 기간에는 기존 zustand 보정 store와 Query cache가 공존할 수 있다.
- 잘못된 invalidation 정책은 과도한 refetch 또는 stale data를 만들 수 있다.

판단:

- 선택한다.

### Query Key, Invalidation, Optimistic Update 기본 정책

#### Query key 정책

query key는 서버 리소스의 source of truth를 표현하는 기준이다. 따라서 문자열 배열을 각 파일에서 직접 만들기보다 중앙 query key factory로 관리한다.

초기 query key 후보:

| Resource | Query key | 설명 |
| --- | --- | --- |
| 인증 사용자 | `['auth', 'me']` | 현재 로그인한 사용자 정보 |
| playlist 목록 | `['playlists']` | 보관함, picker modal, 추천 영역이 공유할 목록 |
| playlist 상세 | `['playlist', playlistId]` | 특정 playlist 상세와 곡 목록 |
| feed 목록 | `['feed', params]` | 피드 게시글 목록 |
| profile 게시글 | `['profilePosts', userId]` | 특정 사용자 프로필 게시글 목록 |
| post 상세 | `['post', postId]` | 특정 게시글 상세 |
| post 댓글 | `['postComments', postId]` | 특정 게시글 댓글 목록 |
| 좋아요 사용자 목록 | `['postLikedUsers', postId]` | 특정 게시글 좋아요 사용자 목록 |

기본 원칙:

- query function이 의존하는 변수는 query key에 포함한다.
- list key와 detail key를 분리한다.
- mutation이 어떤 query key에 영향을 주는지 명시한다.
- query key는 중앙 factory에서 관리해 오타와 중복을 줄인다.

#### Invalidation 정책

mutation 이후 서버 응답의 최신 상태를 다시 확인하는 것이 더 안전한 경우 invalidation을 기본값으로 사용한다.

invalidation 우선 대상:

- playlist 생성
- playlist 삭제
- playlist title 변경
- playlist 곡 추가/삭제/순서 변경
- 게시글 작성 이후 feed/profile 목록 갱신

기본 원칙:

- 생성/삭제처럼 목록 전체에 영향을 주는 mutation은 list query를 invalidate한다.
- 상세 데이터에 영향을 주는 mutation은 detail query도 함께 invalidate하거나 update한다.
- 무조건 전체 refetch하지 않고 영향을 받는 query key를 기준으로 갱신한다.

예:

- playlist 생성 성공 후 `['playlists']` invalidate
- playlist title 변경 성공 후 `['playlists']`, `['playlist', playlistId]` invalidate
- 게시글 작성 성공 후 `['feed', params]`, `['profilePosts', userId]` invalidate

#### Optimistic update 정책

사용자에게 즉각적인 반응이 중요한 mutation은 optimistic update를 사용한다.

optimistic update 대상:

- post like toggle
- comment submit
- post content edit
- post delete

기본 원칙:

- `onMutate`에서 관련 query를 cancel한다.
- 이전 cache snapshot을 저장한다.
- cache를 optimistic value로 업데이트한다.
- 실패하면 `onError`에서 snapshot으로 rollback한다.
- 성공 또는 실패 이후 `onSettled`에서 관련 query를 invalidate해 서버 상태와 다시 맞춘다.

이 정책을 사용하면 현재 `usePostReactionOverridesStore`가 담당하던 좋아요/댓글 수/내용/삭제 보정 책임을 query cache update와 rollback 흐름으로 옮길 수 있다.