## 목적

이 문서는 `components/player`가 어떤 구조로 되어 있고, 재생 관련 UI를 새로 추가하거나 기존
것을 고칠 때 어디에 무엇을 둬야 하는지 설명한다.

관련 코드:

- `apps/web/src/components/player/`
- `apps/web/src/components/layout/MobileBottomSheet.tsx`
- `apps/web/src/hooks/player/use-full-player.ts`
- `apps/web/src/hooks/player/use-queue-navigation.ts`
- `apps/web/src/hooks/player/use-current-music-actions.ts`
- `apps/web/src/stores/usePlayerStore.ts`
- `apps/web/ARCHITECTURE.md`

## 핵심 결론

`components/player`의 실제 클라이언트 진입점은 **하나**, `ResizableRightPanel`이다
(`app/layout.tsx`가 항상 마운트. 데스크탑에선 우측 패널, 모바일에선 하단 미니바 + 필요할 때
전체화면/바텀시트).

원래는 진입점이 둘이었다 — `MobileNowPlaylistModal`이 `ModalContainer`를 통해 앱 전역
`useModalStore`로 열리는 두 번째 모바일 바텀시트였다. 저장소에 이미 같은 역할을 하는 공용
`components/layout/MobileBottomSheet.tsx`(검색 드로어가 사용 중)가 있다는 걸 뒤늦게 발견해
`MobileNowPlaylistModal`을 통째로 없앴다 — `MiniPlayerBar`가 큐 시트 열림 상태를 로컬로 소유하고
그 공용 컴포넌트를 재사용한다(자세한 배경은
`coverage/local-notes/architecture/player-components-restructure-analysis.md`의 "후속 1" 참고).

모든 컨테이너가 재생 상태를 `usePlayerStore`(zustand, provider 없는 전역 스토어)에서 직접
구독한다. `RightPanel`이 store를 읽어 자식에게 그대로 내려주던 props는 전부 없앴다 — 컨테이너는
구독하고, `memo()`된 프레젠테이션 리프만 props를 받는다.

| 파일 | 책임 |
| --- | --- |
| `ResizableRightPanel.tsx` | 유일한 진입점. 데스크탑 리사이즈 + 모바일 폭 고정, `RightPanel`을 감쌈 |
| `RightPanel.tsx` | 조립 루트. `useFullPlayer` 소유, `MiniPlayerBar`/`NowPlaying`/`QueueList`를 렌더 |
| `MiniPlayerBar.tsx` | 모바일 하단 바. store + `use-queue-navigation` + `use-current-music-actions` 직접 구독. 큐 시트 열림 상태도 로컬로 소유(`useState`) |
| `SeekBar.tsx` / `VolumeControl.tsx` | 여러 폴더가 쓰는 프레젠테이션 리프 |
| `QueueReorderControls.tsx` | 순서 변경 버튼 쌍. 지금은 `QueueItem`이 유일한 소비자 (아래 절 참고) |
| `NowPlaying/NowPlaying.tsx` | 현재 곡 카드. store + `use-current-music-actions` 직접 구독, 0 props |
| `NowPlaying/partials/*` | 커버·메타·진행바·컨트롤 — 대부분 `memo()`된 프레젠테이션 리프 |
| `QueueList/QueueList.tsx` | 큐 목록. store 직접 구독. `shouldShowHeading?`(기본 `true`)만 받음 — 데스크탑 패널과 모바일 바텀시트 양쪽에서 재사용됨 |
| `QueueList/QueueItem.tsx` | 큐 행. 드래그 상태만 props로 받음 |
| `QueueList/QueueToolbar.tsx` | 보관함 추가/글쓰기/전체 비우기. `shouldShowHeading?`만 받음 |

## 폴더 구조

```
components/player/
  ResizableRightPanel.tsx    ('use client') app/layout.tsx가 직접 mount — 유일한 진입점
  RightPanel.tsx              조립 루트, useFullPlayer 소유
  MiniPlayerBar.tsx           모바일 하단 바. 큐 시트 열림 상태(useState)도 소유
  SeekBar.tsx
  VolumeControl.tsx
  QueueReorderControls.tsx    순서 변경 버튼 (현재 소비자: QueueItem 하나)

  NowPlaying/
    NowPlaying.tsx             0 props, store + use-current-music-actions 직접 구독
    partials/
      PlaybackProvider.tsx      youtube/itunes 재생 상태 Context (use-playback을 감쌈)
      NowPlayingCoverPlayback.tsx   memo, props
      NowPlayingMetaActions.tsx     memo, props
      NowPlayingProgressTick.tsx    memo, props
      NowPlayingControlsStatic.tsx  memo, 0 props(store + use-queue-navigation 직접 구독)

  QueueList/
    QueueList.tsx              shouldShowHeading?만 받음. 데스크탑 패널 + 모바일 바텀시트 공용
    QueueItem.tsx               music/index/isLast/isDragOver/dragProps만 props
    QueueToolbar.tsx            shouldShowHeading?만 받음

components/layout/
  MobileBottomSheet.tsx       ('use client') 공용 바텀시트. 검색 드로어 + 모바일 큐가 공유

hooks/player/
  use-full-player.ts             전체화면 열림 상태 + 5가지 닫기 경로(X 버튼/뒤로가기/ESC/리사이즈/스와이프)
  use-queue-navigation.ts        이전/다음 가능 여부 + 재생 컨트롤 (MiniPlayerBar·NowPlayingControlsStatic 공유)
  use-current-music-actions.ts   로그인·곡 확인 가드 + post()/save() (MiniPlayerBar·NowPlaying 공유)
  use-playback.ts               provider(itunes/youtube) 어댑터 선택
  playback-policy.ts            itunes/youtube가 공유하는 순수 정책 함수
  itunes/  youtube/             각 provider 어댑터 (구조는 #451에서 정리 완료 — 자세한 내용은
                                 이 문서 범위 밖. 전용 문서는 아직 없음)
```

## Mermaid: 진입점과 큐가 뜨는 두 자리

```mermaid
flowchart TD
  Layout["app/layout.tsx (server)"] --> Resizable["ResizableRightPanel ('use client')"]
  Resizable --> RightPanel
  RightPanel --> FullPlayer["useFullPlayer()"]
  RightPanel --> MiniPlayerBar
  RightPanel -->|"전체화면/데스크탑 패널"| NowPlaying
  RightPanel -->|"전체화면/데스크탑 패널"| QueueListDesktop["QueueList"]

  MiniPlayerBar -->|"로컬 useState(isQueueOpen)"| Sheet["MobileBottomSheet"]
  Sheet -->|"shouldShowHeading=false"| QueueListMobile["QueueList (재사용)"]

  QueueListDesktop --> QueueItem
  QueueListMobile --> QueueItem
  QueueItem --> ReorderControls["QueueReorderControls"]
```

`QueueList`는 컴포넌트 자체가 두 번 마운트된다 — 데스크탑 패널/전체화면에서 한 번, 모바일
바텀시트 안에서 한 번. `MobileQueueRow` 같은 별도 구현은 없다. `ModalContainer`는 이제
`components/player`와 무관하다(`MODAL_TYPES.MOBILE_QUEUE`가 삭제됨).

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
  Store --> QueueReorderControls

  NavHook["use-queue-navigation()"]
  Store --> NavHook
  NavHook --> MiniPlayerBar
  NavHook --> NowPlayingControlsStatic

  MusicActionsHook["use-current-music-actions()"]
  Store --> MusicActionsHook
  MusicActionsHook --> MiniPlayerBar
  MusicActionsHook --> NowPlaying

  NowPlaying --> NowPlayingControlsStatic
  Store --> NowPlayingControlsStatic
```

`RightPanel`은 이제 `usePlayerStore`를 한 번도 구독하지 않는다 — `useFullPlayer()`로 전체화면
UI 상태만 갖고, `<MiniPlayerBar onOpenFullPlayer={fullPlayer.open} />` 하나만 prop을 받는다.
`NowPlaying`, `QueueList`, `QueueToolbar`는 store를 직접 구독한다(`QueueList`/`QueueToolbar`는
`shouldShowHeading?` 하나만 예외로 받는다 — 이건 store 값이 아니라 순수 레이아웃 옵션).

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

## 모바일 큐는 별도 컴포넌트가 아니라 `QueueList` 재사용

한때 모바일 바텀시트(`MobileNowPlaylistModal`)가 `QueueItem`의 열화 복제본인 `MobileQueueRow`를
따로 갖고 있었다 — 드래그 재정렬·마퀴 텍스트·보관함 추가·글쓰기가 없는, 데스크탑판의 부분집합.
`MobileNowPlaylistModal`을 없애면서(위 "핵심 결론" 참고) 그 중복도 같이 사라졌다. 지금은 모바일도
`<QueueList shouldShowHeading={false} />`를 그대로 마운트한다 — 화면(데스크탑 패널 vs 모바일
시트)은 다르지만 그릴 내용은 완전히 같으니, 다른 컴포넌트를 새로 만들 이유가 없었다.

`QueueReorderControls`(순서 변경 버튼 쌍)는 그 이전에 이미 분리돼 있었다 — `QueueItem`과
`MobileQueueRow`의 위/아래 버튼이 클래스명까지 바이트 단위로 같았는데, disabled 버튼의
`enabled:hover` 수정이 한쪽에만 적용되고 다른 쪽엔 안 됐던 버그가 계기였다. `MobileQueueRow`가
사라진 지금은 소비자가 `QueueItem` 하나뿐이라 당장은 "한 곳에서만 쓰는 분리된 컴포넌트"가
됐다. 그래도 남겨뒀다 — 애초에 분리한 이유(같은 마크업이 두 곳에 있으면 한쪽만 고쳐지고
갈라진다)가 여전히 유효하고, 합쳐서 얻는 이득(파일 하나 줄임)보다 다시 갈라질 때의 위험이 크다고
판단했다.

```mermaid
flowchart TD
  QueueItem --> Reorder["QueueReorderControls (현재 유일한 소비자)"]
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

`components/player`의 실제 클라이언트 경계는 `ResizableRightPanel` 하나뿐이다.

```mermaid
flowchart LR
  Layout["app/layout.tsx (server)"] --> Resizable["ResizableRightPanel ('use client')"]
  Resizable --> Rest["RightPanel 이하 전부 ('use client' 없음)"]
  Rest -.MobileBottomSheet만 별도 경계.-> Sheet["components/layout/MobileBottomSheet.tsx ('use client')"]
```

`ResizableRightPanel`은 `app/layout.tsx`(서버 컴포넌트)가 직접 import하는 최상위 클라이언트
진입점이다. 그 아래 파일(`RightPanel`, `MiniPlayerBar`, `NowPlaying/*`, `QueueList/*`, `SeekBar`,
`VolumeControl`, `QueueReorderControls`)은 전부 `'use client'`를 갖지 않는다 —
`ResizableRightPanel` 하나가 이미 경계이기 때문이다. `MobileBottomSheet`(`components/layout/`)는
그 자체로 `'use client'`가 붙어 있지만, `components/player`의 경계가 아니라 자기 폴더 몫이라
`components/player`가 새로 지시어를 붙일 이유는 없다. `post`/`search`에서 정립한 기준("서버
컴포넌트가 직접 import하는 파일에만 붙인다")과 동일하고, `next build`로 검증했다.

## 새 화면을 추가할 때

1. 재생 상태가 필요한 새 컴포넌트는 `usePlayerStore`를 직접 구독하는 컨테이너로 만든다.
   `RightPanel`을 통해 props로 뚫지 않는다.
2. `memo()`를 붙인 프레젠테이션 리프에 새 데이터가 필요하면, store를 직접 구독하게 할지
   props로 받게 할지는 "이 컴포넌트가 잦은 리렌더(tick 등)를 피하려고 memo된 것인가"로
   판단한다. 맞다면 props를 유지한다.
3. 화면(데스크탑 패널 vs 모바일 시트)이 다르다고 컴포넌트를 새로 만들지 않는다 — 그릴 내용이
   같으면 `QueueList`처럼 `shouldShowHeading?` 같은 최소한의 레이아웃 옵션만 추가해 재사용한다.
   정말로 어포던스 자체가 다를 때만(예: 드래그 재정렬이 한쪽에만 필요) 따로 만들고, 그중
   완전히 동일한 조각(버튼 쌍 등)만 `QueueReorderControls`처럼 공용 컴포넌트로 뺀다.
4. `'use client'`는 `ResizableRightPanel` 같은 최상위 진입점에만 붙인다. 새 진입점(예: 데스크탑에도
   별도 모달로 큐를 띄우는 경우)을 만들 때만 그 파일에 붙인다. 모바일 전용 UI가 필요하면 새
   진입점을 만들기 전에 `components/layout/MobileBottomSheet.tsx`처럼 이미 있는 공용 컴포넌트로
   되는지부터 확인한다.
5. `hooks/player`의 itunes/youtube 어댑터(`use-playback`, `itunes/*`, `youtube/*`)는 `#451`에서
   구조를 정리했다 — 두 provider가 대칭 구조(`use-itunes-element`/`use-itunes-sync`/
   `use-itunes-progress` ↔ `use-youtube-player`/`use-youtube-sync`/`use-youtube-progress`)이고
   공통 정책은 `playback-policy.ts`에 있다. 새 provider를 추가한다면 이 구조와 `Playback` 타입을
   맞춘다. 자세한 내용은 `components/player` 범위 밖이라 이 문서엔 안 담았다 — 전용 문서는 아직 없음.

