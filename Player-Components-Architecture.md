## 목적

이 문서는 `components/player`가 어떤 구조로 되어 있고, 재생 관련 UI를 새로 추가하거나 기존
것을 고칠 때 어디에 무엇을 둬야 하는지 설명한다.

관련 코드:

- `apps/web/src/components/player/`
- `apps/web/src/hooks/player/use-full-player.ts`
- `apps/web/src/hooks/player/use-queue-navigation.ts`
- `apps/web/src/stores/usePlayerStore.ts`
- `apps/web/ARCHITECTURE.md`

## 핵심 결론

`components/player`엔 진입점이 **둘**이다 — `post`/`search`와 다른 점이다.

1. `ResizableRightPanel` — `app/layout.tsx`가 항상 마운트. 데스크탑에선 우측 패널, 모바일에선
   하단 미니바.
2. `MobileNowPlaylistModal` — `ModalContainer`가 `MODAL_TYPES.MOBILE_QUEUE`일 때만 마운트하는
   모바일 바텀시트.

두 진입점 모두 재생 상태를 `usePlayerStore`(zustand, provider 없는 전역 스토어)에서 직접
구독한다. `RightPanel`이 store를 읽어 자식에게 그대로 내려주던 props는 전부 없앴다 — 컨테이너는
구독하고, `memo()`된 프레젠테이션 리프만 props를 받는다.

| 파일 | 책임 |
| --- | --- |
| `ResizableRightPanel.tsx` | 진입점 1. 데스크탑 리사이즈 + 모바일 폭 고정, `RightPanel`을 감쌈 |
| `RightPanel.tsx` | 조립 루트. `useFullPlayer` 소유, `MiniPlayerBar`/`NowPlaying`/`QueueList`를 렌더 |
| `MiniPlayerBar.tsx` | 모바일 하단 바. store + `use-queue-navigation` 직접 구독 |
| `SeekBar.tsx` / `VolumeControl.tsx` | 여러 폴더가 쓰는 프레젠테이션 리프 |
| `QueueReorderControls.tsx` | `QueueItem`/`MobileQueueRow`가 공유하는 순서 변경 버튼 쌍 |
| `NowPlaying/NowPlaying.tsx` | 현재 곡 카드. store 직접 구독, 0 props |
| `NowPlaying/partials/*` | 커버·메타·진행바·컨트롤 — 대부분 `memo()`된 프레젠테이션 리프 |
| `QueueList/QueueList.tsx` | 데스크탑/전체화면 큐 목록. store 직접 구독, 0 props |
| `QueueList/QueueItem.tsx` | 큐 행(데스크탑). 드래그 상태만 props로 받음 |
| `QueueList/QueueToolbar.tsx` | 보관함 추가/글쓰기/전체 비우기 |
| `MobileNowPlaylistModal/MobileNowPlaylistModal.tsx` | 진입점 2. 모바일 바텀시트 |
| `MobileNowPlaylistModal/partials/MobileQueueRow.tsx` | 큐 행(모바일). `QueueItem`과 별개 구현 |

## 폴더 구조

```
components/player/
  ResizableRightPanel.tsx    ('use client') app/layout.tsx가 직접 mount
  RightPanel.tsx              조립 루트, useFullPlayer 소유
  MiniPlayerBar.tsx           모바일 하단 바 (1 prop: onOpenFullPlayer)
  SeekBar.tsx
  VolumeControl.tsx
  QueueReorderControls.tsx    QueueItem / MobileQueueRow 공용

  NowPlaying/
    NowPlaying.tsx             0 props, store 직접 구독
    partials/
      PlaybackProvider.tsx      youtube/itunes 재생 상태 Context (usePlayback을 감쌈)
      NowPlayingCoverPlayback.tsx   memo, props
      NowPlayingMetaActions.tsx     memo, props
      NowPlayingProgressTick.tsx    memo, props
      NowPlayingControlsStatic.tsx  memo, 0 props(store + use-queue-navigation 직접 구독)

  QueueList/
    QueueList.tsx              0 props
    QueueItem.tsx               music/index/isLast/isDragOver/dragProps만 props
    QueueToolbar.tsx            0 props

  MobileNowPlaylistModal/
    MobileNowPlaylistModal.tsx  ('use client') ModalContainer가 MOBILE_QUEUE일 때 mount
    partials/
      MobileQueueRow.tsx         music/index/isLast만 props

hooks/player/
  use-full-player.ts       전체화면 열림 상태 + 4가지 닫기 경로(뒤로가기/ESC/리사이즈/스와이프)
  use-queue-navigation.ts    이전/다음 가능 여부 + 재생 컨트롤 (MiniPlayerBar·NowPlayingControlsStatic 공유)
  usePlayback.ts            provider(itunes/youtube) 어댑터 선택 — 구조 정리는 #451 범위
```

## Mermaid: 두 진입점

```mermaid
flowchart TD
  Layout["app/layout.tsx (server)"] --> Resizable["ResizableRightPanel ('use client')"]
  Resizable --> RightPanel
  RightPanel --> FullPlayer["useFullPlayer()"]
  RightPanel --> MiniPlayerBar
  RightPanel --> NowPlaying
  RightPanel --> QueueList

  ModalContainer["ModalContainer.tsx ('use client')"] -->|"modalType === MOBILE_QUEUE"| MobileModal["MobileNowPlaylistModal"]
  MobileModal --> MobileQueueRow

  QueueList --> QueueItem
  QueueItem --> ReorderControls["QueueReorderControls"]
  MobileQueueRow --> ReorderControls
```

## 변경 전 구조: 배럴 순환 + 컨테이너가 전부 소유

```mermaid
flowchart TD
  Index["player/index.ts (배럴)"]
  RightPanel["RightPanel.tsx"] -->|"import { QueueList, MiniPlayerBar, NowPlaying } from './index'"| Index
  Index -.재수출.-> RightPanel

  NowPlayingOld["NowPlaying.tsx"] -->|"from './index'"| Index
  Index -->|"export * from './nowPlaying/index'"| NPIndex["nowPlaying/index.ts (배럴)"]

  RightPanel -->|"currentMusic, isPlaying, canPrev, canNext, ..."| NowPlayingOld
  RightPanel -->|"queue, currentMusicId, onClear, onRemove, ..."| QueueListOld["QueueList.tsx (225줄)"]
  RightPanel -->|"currentMusic, isPlaying, canPrev, canNext, ..."| MiniPlayerBarOld["MiniPlayerBar.tsx (10 props)"]
```

`RightPanel`이 `usePlayerStore`를 구독해 파생값(`canPrev`/`canNext` 등)까지 전부 계산한 뒤 세
자식에게 prop으로 흩뿌렸다. 자식들은 store를 몰라도 됐지만, `RightPanel` 하나가 재생 상태가
바뀔 때마다 통째로 리렌더되고 그 리렌더가 세 자식까지 전파됐다.

## 변경 후 구조: 컨테이너는 구독, memo 리프는 props

```mermaid
flowchart TD
  Store["usePlayerStore (zustand, provider 없음)"]

  RightPanel["RightPanel (조립만, store 미구독)"]
  Store --> MiniPlayerBar
  Store --> NowPlaying
  Store --> QueueList
  Store --> QueueToolbar
  Store --> QueueItem
  Store --> MobileNowPlaylistModal
  Store --> MobileQueueRow

  NavHook["use-queue-navigation()"]
  Store --> NavHook
  NavHook --> MiniPlayerBar
  NavHook --> NowPlayingControlsStatic

  NowPlaying --> NowPlayingControlsStatic
  Store --> NowPlayingControlsStatic
```

`RightPanel`은 이제 `usePlayerStore`를 한 번도 구독하지 않는다 — `useFullPlayer()`로 전체화면
UI 상태만 갖고, `<MiniPlayerBar onOpenFullPlayer={fullPlayer.open} />` 하나만 prop을 받는다.
나머지 컨테이너(`NowPlaying`, `QueueList`, `QueueToolbar`, `MobileNowPlaylistModal`)는 0 props로
store를 직접 구독한다.

## props를 줄인 기준 — "컨테이너는 구독, memo 리프는 props"

zustand 스토어는 provider가 없는 전역 싱글턴이라, 어느 컴포넌트든 `usePlayerStore(selector)`로
바로 구독할 수 있다. `RightPanel`이 값을 읽어 그대로 내려주던 건 store가 없던 시절의 습관이
남은 것에 가까웠다.

다만 이 규칙을 예외 없이 적용하지는 않았다. `memo()`가 붙은 프레젠테이션 리프
(`NowPlayingMetaActions`, `NowPlayingCoverPlayback`, `NowPlayingProgressTick`)는 여전히 props를
받는다 — 이 컴포넌트들은 `PlaybackProvider`의 tick(`positionMs` 250ms마다 갱신)과 무관하게 렌더
빈도를 낮추려고 `memo`를 붙인 것이다. 여기에 store 구독을 넣으면 store가 바뀔 때마다 다시
그려져 `memo`가 무의미해진다.

`NowPlayingControlsStatic`은 예외적으로 store를 직접 구독하면서도 `memo()`를 유지한다 — 이
컴포넌트는 `PlaybackProvider`의 tick을 아예 구독하지 않기 때문에(볼륨/재생 컨트롤일 뿐 진행바가
아님), store 구독이 늘어도 tick마다 다시 그려지는 문제가 없다. props가 0개가 되면서 오히려
`memo`가 더 강해졌다 — 비교할 prop이 없으니 부모(`NowPlaying`) 리렌더로는 절대 다시 그려지지
않고, 자기 구독이 바뀔 때만 그려진다.

```mermaid
flowchart LR
  subgraph 리렌더 안 전파
    direction TB
    VolumeChange["볼륨 슬라이더 드래그"] --> Controls["NowPlayingControlsStatic만 리렌더"]
  end
  subgraph memo가 지켜주는 것
    direction TB
    Tick["positionMs tick (250ms)"] -.영향 없음.-> Controls
  end
```

이 기준은 `playlist/PlaylistDetailModal`의 `Header`가 `usePlaylistDetailQuery`를 직접 구독하는
전례(props 12개 대신 같은 query key로 중복 요청 없이 직접 구독)를 그대로 따른 것이다.

## `QueueItem`과 `MobileQueueRow` — 왜 통합하지 않았나

두 컴포넌트는 같은 데이터(큐의 음악 하나)를 그리지만 다른 화면이다. `QueueItem`은 데스크탑
우측 패널/전체화면(`QueueList`)에서, `MobileQueueRow`는 모바일 바텀시트(`MobileNowPlaylistModal`)에서
쓰인다. 드래그 재정렬(`QueueItem`만) · `TickerText` 마퀴 애니메이션(`QueueItem`만) ·
단순 `truncate`(`MobileQueueRow`만) 처럼 어포던스 자체가 다르다.

다만 위/아래 순서 변경 버튼 쌍은 두 컴포넌트에서 클래스명까지 바이트 단위로 같았다 — 이 부분만
`QueueReorderControls`(`index`, `isLast` 두 props만 받고 `moveUp`/`moveDown`은 직접 구독)로
공용화했다. 계기는 버그였다: disabled 버튼의 `enabled:hover` 수정이 처음엔 `QueueItem`에만
적용되고 `MobileQueueRow`(당시 인라인)엔 안 됐다 — 같은 코드가 두 곳에 있으면 한쪽만 고쳐지고
갈라질 수 있다는 걸 실제로 겪었다. `IconButton`/`ReorderControls`(playlist 쪽)를 안 합친 것과
같은 판단 기준(어포던스가 다르면 안 합침)이되, "완전히 동일한 조각"은 예외로 뺐다.

```mermaid
flowchart TD
  QueueItem["QueueItem (드래그, 마퀴)"] --> Reorder["QueueReorderControls"]
  MobileQueueRow["MobileQueueRow (단순 truncate)"] --> Reorder
  Reorder --> Store["usePlayerStore.moveUp / moveDown"]
```

## `use-full-player` — 전체화면 상태 머신

모바일 전체화면 플레이어는 여는 경로 1개(미니바 클릭)에 닫는 경로가 5개(X 버튼, 뒤로가기, ESC,
데스크탑 리사이즈, 스와이프)라 상태를 한 곳에 모았다.

```ts
const open = useCallback(() => {
  if (isOpenRef.current) return;
  isOpenRef.current = true;
  setIsOpen(true);
  history.pushState({ vibrFullPlayer: true }, '');   // 뒤로가기로 닫히게 엔트리 하나 쌓음
  hasHistoryEntryRef.current = true;
}, []);

const close = useCallback(() => {
  if (!isOpenRef.current) return;
  isOpenRef.current = false;
  setIsOpen(false);
  if (!hasHistoryEntryRef.current) return;
  hasHistoryEntryRef.current = false;
  history.back();   // 뒤로가기가 아닌 경로로 닫을 땐 직접 엔트리를 되돌림
}, []);
```

핵심 불변식: **열 때 쌓은 history 엔트리는 정확히 한 번, 어느 경로로든 소비돼야 한다.**
`popstate`(뒤로가기)로 닫히는 경로는 브라우저가 이미 엔트리를 소비했으므로 `history.back()`을
호출하지 않고 플래그만 내린다. 나머지 4개 경로(X 버튼, ESC, 리사이즈, 스와이프)는 전부 `close()`를
거치므로 빠짐없이 `history.back()`을 호출한다.

스와이프 닫기는 스크롤과 구분해야 한다 — 큐 목록이 길어서 스크롤하는 중에 아래로 손가락이
움직이는 것과, 스크롤이 맨 위에서 더 끌어내리는 것(닫기 제스처)을 구분해야 한다.

```ts
const handleTouchMove = (e: TouchEvent<HTMLElement>) => {
  if ((scrollRef.current?.scrollTop ?? 0) > 0) return;   // 스크롤 중이면 닫기 무시
  if ((e.touches[0]?.clientY ?? 0) - touchStartYRef.current > SWIPE_CLOSE_DISTANCE) close();
};
```

`scrollRef`는 `RightPanel`이 실제 스크롤 컨테이너(`<div className="overflow-y-auto ...">`)에
붙이는 ref다.

## `'use client'` 경계

`components/player`의 실제 클라이언트 경계는 둘뿐이다.

```mermaid
flowchart LR
  Layout["app/layout.tsx (server)"] --> Resizable["ResizableRightPanel ('use client')"]
  ModalContainer["ModalContainer.tsx ('use client', 이미 다른 이유로 경계)"] -.lazy 아님, 조건부 렌더.-> MobileModal["MobileNowPlaylistModal"]
```

`ResizableRightPanel`은 `app/layout.tsx`(서버 컴포넌트)가 직접 import하는 최상위 클라이언트
진입점이다. `MobileNowPlaylistModal`은 `ModalContainer.tsx`(이미 `'use client'`)가
`modalType === MODAL_TYPES.MOBILE_QUEUE`일 때 렌더하므로, 그 아래에 있는 한 지시어가 필요 없다.
그 경계 아래 파일(`RightPanel`, `MiniPlayerBar`, `NowPlaying/*`, `QueueList/*`,
`MobileNowPlaylistModal/partials/*`, `SeekBar`, `VolumeControl`, `QueueReorderControls`)은 전부
`'use client'`를 갖지 않는다. `post`/`search`에서 정립한 기준("서버 컴포넌트가 직접 import하는
파일에만 붙인다")과 동일하고, `next build`로 검증했다.

## 새 화면을 추가할 때

1. 재생 상태가 필요한 새 컴포넌트는 `usePlayerStore`를 직접 구독하는 컨테이너로 만든다.
   `RightPanel`을 통해 props로 뚫지 않는다.
2. `memo()`를 붙인 프레젠테이션 리프에 새 데이터가 필요하면, store를 직접 구독하게 할지
   props로 받게 할지는 "이 컴포넌트가 잦은 리렌더(tick 등)를 피하려고 memo된 것인가"로
   판단한다. 맞다면 props를 유지한다.
3. `QueueItem`/`MobileQueueRow`처럼 화면(진입점)이 다른 두 곳에 비슷한 행이 필요하면, 어포던스가
   다르면 각자 만들고 완전히 동일한 조각(버튼 쌍 등)만 공용 컴포넌트로 뺀다 — 절반만 같은 걸
   억지로 합치면 variant prop이 두 화면의 요구를 한 컴포넌트에 얽는다.
4. `'use client'`는 `ResizableRightPanel`/`MobileNowPlaylistModal` 같은 최상위 진입점에만 붙인다.
   새 진입점(예: 데스크탑에서도 별도 모달로 큐를 띄우는 경우)을 만들 때만 그 파일에 붙인다.
5. `hooks/player`의 itunes/youtube 어댑터(`usePlayback`, `useItunesHook`, `youtube/*`)는 구조
   정리가 `#451`로 예정돼 있다 — 지금은 그대로 두고 새 provider를 추가해야 한다면 기존 두
   어댑터의 인터페이스(`Playback` 타입)만 맞춘다.
