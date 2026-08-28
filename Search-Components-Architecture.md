## 목적

이 문서는 `components/search`가 어떤 구조로 되어 있고, 새 검색 결과 타입을 추가하거나 기존
것을 고칠 때 어디에 무엇을 둬야 하는지 설명한다.

관련 코드:

- `apps/web/src/components/search/`
- `apps/web/src/hooks/search/`
- `apps/web/src/hooks/common/useMusicActions.ts`
- `apps/web/ARCHITECTURE.md`

## 핵심 결론

`components/search`엔 진입점이 하나, `SearchDrawerContent`뿐이다. 검색창 입력·탭 전환은
`useSearchDrawer` 훅이 갖고, 컴포넌트는 검색 상태(`idle`/`loading`/`error`/`empty`/결과)에 따라
무엇을 그릴지만 고른다. `post`와 달리 진입점이 하나뿐이고 몬스터 컴포넌트도 없어서, 폴더를
`partials/`로 나눌 필요 없이 전부 평평하게(flat) 둔다.

| 파일 | 책임 |
| --- | --- |
| `SearchDrawerContent.tsx` | 진입점. `useSearchDrawer`를 구독하고 상태별로 하위 컴포넌트를 고른다 |
| `SearchInput.tsx` | 검색어 입력 + 지우기 버튼 |
| `SearchStateMessage.tsx` | idle/empty/error 상태 안내 문구 |
| `MusicSearchResults.tsx` | 음악/영상 검색 결과 목록 (`TrackItem`을 map) |
| `TrackItem.tsx` | 트랙 한 줄 — 재생/작성 모달/보관함 추가 |
| `UserSearchResults.tsx` | 사용자 검색 결과 목록 (`UserItem`을 map, 무한 스크롤) |
| `UserItem.tsx` | 사용자 한 줄 — 프로필 이동/팔로우 |

## 폴더 구조

```
components/search/
  SearchDrawerContent.tsx    진입점. useSearchDrawer 조립 + 상태별 분기
  SearchInput.tsx
  SearchStateMessage.tsx
  MusicSearchResults.tsx
  TrackItem.tsx
  UserSearchResults.tsx
  UserItem.tsx

hooks/search/
  useSearchDrawer.ts          query/mode 상태 + 3개 검색 훅을 mode에 맞게 선택
  use-itunes-search.ts         음악 검색
  useYoutubeSearch.ts          영상 검색
  useUserSearch.ts             사용자 검색(무한 스크롤)
  use-external-search-query.ts iTunes/YouTube가 공유하는 쿼리 로직
  use-content-search.ts

hooks/common/
  useMusicActions.ts    재생/작성 모달/보관함 추가 — search와 player가 공유
```

## 변경 전 구조: 배럴 순환 + 의미 없는 래퍼

```mermaid
flowchart TD
  Index["search/index.ts (배럴)"]
  MusicResults["MusicSearchResults.tsx"] -->|"import { TrackItem } from './index'"| Index
  Index -.재수출.-> TrackItem
  UserResults["UserSearchResults.tsx"] -->|"import { UserItem } from './index'"| Index
  Index -.재수출.-> UserItem
  DrawerContent["SearchDrawerContent.tsx"] -->|"import { ... } from './index'"| Index

  DrawerOuter["SearchDrawerContent (export)"] --> DrawerInner["SearchDrawerInner (실제 로직)"]
```

`MusicSearchResults`/`UserSearchResults`가 정작 `./TrackItem`/`./UserItem`으로 바로 가면 될 걸
자기 폴더 배럴을 거쳐 갔다. `SearchDrawerContent`도 겉으로 드러난 이름과 실제 로직을 담은
함수(`SearchDrawerInner`)가 분리돼 있어서, 파일을 열어도 로직을 찾으려면 한 겹 더 들어가야
했다.

## 변경 후 구조: 직접 경로 + 진입점 하나

```mermaid
flowchart TD
  DrawerContent["SearchDrawerContent.tsx (진입점, 71줄)"]
  DrawerContent --> SearchDrawerHook["useSearchDrawer()"]
  DrawerContent --> SearchInput
  DrawerContent --> StateMessage["SearchStateMessage (idle/error/empty)"]
  DrawerContent -->|"mode === music/video"| MusicResults[MusicSearchResults]
  DrawerContent -->|"mode === user"| UserResults[UserSearchResults]

  MusicResults --> TrackItem
  UserResults --> UserItem

  TrackItem --> MusicActions["useMusicActions() (hooks/common)"]
```

배럴은 전부 직접 경로로 바꾸고 `search/index.ts`는 삭제했다(외부 사용 0건 확인). `SearchDrawerInner`
래퍼도 없애 `SearchDrawerContent` 하나가 이름과 로직을 같이 갖는다.

## `useMusicActions`를 search와 player가 공유하는 이유

`TrackItem`(search)과 `MiniPlayerBar`/`NowPlaying`/`QueueList`(player)는 전부 "트랙 하나를
재생하거나, 작성 모달에 넘기거나, 보관함에 담는다"는 같은 동작을 한다. 그래서 이 로직은
`components/search`도 `components/player`도 아닌 `hooks/common/useMusicActions.ts`에 있다 —
어느 한쪽 폴더 소속으로 두면 다른 쪽이 그 폴더를 가로질러 import해야 한다.

```mermaid
flowchart LR
  MusicActions["useMusicActions (hooks/common)"]
  MusicActions --> TrackItem["TrackItem (components/search)"]
  MusicActions --> MiniPlayerBar["MiniPlayerBar (components/player)"]
  MusicActions --> NowPlaying["NowPlaying (components/player)"]
  MusicActions --> QueueList["QueueList (components/player)"]
```

이 훅의 5개 액션(`addMusicToPlayer` 등)은 전부 클릭 핸들러에서 await 없이 호출된다는 공통
전제가 있다. 그래서 실패 처리(`runSafely` — 실패를 삼키고 토스트로 알림)도 훅 내부에 있다.
호출부는 실패를 신경 쓸 필요가 없다 — 신경 써야 하는 유일한 예외는 `ensureMusicInDb`로, 이
함수는 `use-post-music-selection.ts`가 반환값과 예외를 직접 활용하므로 그대로 던진다.

## `'use client'` 경계

`components/search`의 유일한 진입점 `SearchDrawerContent`는 `Sidebar.tsx`와
`MobileBottomNav.tsx`가 `lazy(() => import(...))`로 불러온다. 이 둘은 `app/layout.tsx`(서버
컴포넌트)가 직접 import하는 최상위 클라이언트 경계라 이미 `'use client'`다.

```mermaid
flowchart LR
  Layout["app/layout.tsx (server)"] --> Sidebar["Sidebar.tsx ('use client')"]
  Layout --> MobileBottomNav["MobileBottomNav.tsx ('use client')"]

  Sidebar -.lazy import.-> DrawerContent["SearchDrawerContent"]
  MobileBottomNav -.lazy import.-> DrawerContent
```

`Sidebar`/`MobileBottomNav`가 이미 경계이므로 `components/search` 아래 7개 파일은 전부 그
경계 안이다 — 지시어를 다시 붙일 필요가 없다. `post`에서 정립한 기준("서버 컴포넌트가 직접
import하는 파일에만 붙인다")과 동일하고, `next build`로 검증했다(서버 컴포넌트가 훅 쓰는
모듈을 정적 생성에 끌어들이려 하면 빌드가 깨진다).

## 새 화면을 추가할 때

1. 새 검색 결과 타입(예: 플레이리스트 검색)을 추가하면 `Results` 컴포넌트 + `Item` 컴포넌트
   쌍으로 만들고, `SearchDrawerContent`의 `renderBody` 분기에 mode를 추가한다.
2. 검색 API 호출은 `hooks/search/`에 전용 훅으로 두고, `useSearchDrawer`가 mode에 따라 그
   훅을 고르게 한다 — 컴포넌트가 직접 API를 부르지 않는다.
3. 트랙/음악에 대한 동작(재생·작성·보관함)이 필요하면 새로 만들지 말고 `useMusicActions`를
   그대로 쓴다. player 쪽 동작과 항상 같은 계약(실패는 훅 안에서 처리)을 공유해야 한다.
4. 진입점(`SearchDrawerContent`)이 아닌 파일에는 `'use client'`를 붙이지 않는다. 새 진입점을
   만드는 경우(예: 검색을 다른 곳에서도 lazy import하지 않고 직접 서버 컴포넌트 아래 두는 경우)
   에만 그 파일에 붙인다.
