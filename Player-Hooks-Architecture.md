## 목적

이 문서는 `hooks/player`가 어떤 구조로 되어 있고, 새 음악 provider를 추가하거나 기존 재생 로직을
고칠 때 어디에 무엇을 둬야 하는지 설명한다.

관련 코드:

- `apps/web/src/hooks/player/`
- `apps/web/src/types/player.ts`
- `apps/web/src/constants/player.ts`
- `apps/web/src/stores/usePlayerStore.ts`
- `apps/web/ARCHITECTURE.md`

관련 문서:

- `coverage/local-notes/wiki/Architecture/Player-Components-Architecture.md` —
  `components/player`가 이 훅들을 어떻게 쓰는지
- `coverage/local-notes/architecture/hooks-player-restructure-analysis.md` — 이 구조가 만들어진
  과정과 커밋 단위 기록

## 핵심 결론

`usePlayback()`이 현재 곡의 provider(itunes/youtube)에 따라 두 어댑터 중 하나를 골라 컴포넌트에
넘긴다. 두 어댑터는 SDK가 근본적으로 다르다(`HTMLAudioElement` vs `YT.Player`) — 그래서 어댑터
자체는 합치지 않는다. 다만 SDK 모양과 무관한 순수 정책(seek 계산, 볼륨 정규화, 반복 규칙, 길이
변환)은 `playback-policy.ts`로 공유하고, 두 어댑터를 element/player·sync·progress 3분할로 맞춰
같은 모양을 유지한다.

## 폴더 구조

```
hooks/player/
  use-playback.ts               provider 분기 — usePlayback()이 컴포넌트가 부르는 유일한 진입점
  use-itunes-playback.ts        itunes 컴포저 (31줄, 아래 셋을 조립만)
  use-youtube-playback.ts       youtube 컴포저 (45줄)
  playback-policy.ts            둘이 공유하는 순수 함수 4개 (SDK를 전혀 모름)

  itunes/
    use-itunes-element.ts       Audio 엘리먼트 생성/해제 + timeupdate·loadedmetadata·ended
    use-itunes-sync.ts          store → Audio 반영 (volume/loop/소스 교체/재생·일시정지)
    use-itunes-progress.ts      seekToMs

  youtube/
    use-youtube-player.ts       YT.Player 인스턴스 생성 + iframe API 로드 + 이벤트 핸들러
    use-youtube-sync.ts         store → YT.Player 반영 (volume/video 교체/에러 초기화/재생 제어)
    use-youtube-progress.ts     getTimeSec / onTickMs / seekToMs
    use-player-tick.ts          250ms 폴링 — YT.Player엔 timeupdate 상당 이벤트가 없어 필요

  use-full-player.ts            전체화면 열림 상태. provider와 무관 — components/player 전용
  use-queue-navigation.ts       이전/다음 판단. provider와 무관 — components/player 전용
  use-current-music-actions.ts  로그인·곡 확인 가드. provider와 무관 — components/player 전용
```

마지막 3개(`use-full-player`, `use-queue-navigation`, `use-current-music-actions`)는 이 폴더에
같이 있지만 `usePlayback()`을 거치지 않고 `components/player`가 직접 부르는 컨테이너 훅이다 —
provider 어댑터가 아니다. 설계 근거는 `Player-Components-Architecture.md`에 있다.

## Mermaid: `usePlayback`이 고르는 두 어댑터

```mermaid
flowchart TD
  PlaybackProvider["PlaybackProvider (components/player)"] --> usePlayback

  usePlayback -->|"provider === youtube"| useYouTubePlayback
  usePlayback -->|"provider === itunes (기본)"| useItunesPlayback

  useYouTubePlayback --> useYouTubePlayer
  useYouTubePlayback --> useYouTubeSync
  useYouTubePlayback --> useYouTubeProgress
  useYouTubePlayback --> usePlayerTick

  useItunesPlayback --> useItunesElement
  useItunesPlayback --> useItunesSync
  useItunesPlayback --> useItunesProgress

  PlaybackPolicy["playback-policy.ts"]
  useYouTubeSync -.공유.-> PlaybackPolicy
  useYouTubeProgress -.공유.-> PlaybackPolicy
  useYouTubePlayer -.공유.-> PlaybackPolicy
  useItunesElement -.공유.-> PlaybackPolicy
  useItunesSync -.공유.-> PlaybackPolicy
  useItunesProgress -.공유.-> PlaybackPolicy
```

`usePlayback()`은 매 렌더 두 어댑터를 **전부** 호출한다(itunes 훅과 youtube 훅 둘 다). 조건부로
훅을 호출할 수 없기 때문이다 — `currentMusic`이 없거나 provider가 안 맞으면 각 어댑터 내부에서
아무 것도 하지 않도록 짜여 있다. 예를 들어 `use-itunes-sync`는 `isItunes`가 false면 소스 교체와
재생 제어를 건너뛴다.

```ts
// use-playback.ts
export function usePlayback() {
  const currentMusic = usePlayerStore((s) => s.currentMusic);
  const it = useItunesPlayback();   // 항상 호출됨
  const yt = useYouTubePlayback();  // 항상 호출됨

  if (currentMusic?.provider === MusicProvider.YOUTUBE) return { kind: 'youtube', ...yt };
  return { kind: 'itunes', ...it, containerRef: null };
}
```

## 왜 어댑터 자체는 합치지 않았나

itunes는 `HTMLAudioElement`, youtube는 iframe 위에 얹힌 `YT.Player`다. 둘 다 "재생/일시정지/
볼륨/탐색" 개념은 같지만 API 모양이 다르다.

| | itunes (`HTMLAudioElement`) | youtube (`YT.Player`) |
| --- | --- | --- |
| 준비 신호 | 없음 — `new Audio()`가 동기라 즉시 사용 가능 | `isReady` — iframe 로드 + `onReady` 콜백 필요 |
| 진행률 갱신 | `timeupdate` 이벤트 | 이벤트 없음 → `use-player-tick`이 250ms마다 폴링 |
| 볼륨 | `audio.volume = 0~1` | `player.setVolume(0~100)` + `mute()`/`unMute()` 별도 |
| 반복(1곡) | `audio.loop = true` | 이벤트 없음 → `onStateChange`의 `ENDED`에서 `seekTo(0)` + `playVideo()` 수동 |

이 차이를 하나의 훅으로 감싸면 provider 분기가 훅 내부 곳곳에 흩어진다. 대신 이 표와 무관한
부분(정책)만 뽑아 공유한다.

## `playback-policy.ts` — SDK를 모르는 공유 정책

```ts
toDurationMs(seconds)                                       // NaN·Infinity·음수·0 → 전부 0("아직 모름")
normalizeVolume(volume)                                      // 저장된 값이 NaN이면 기본 볼륨으로
resolveSeekTarget(requestedMs, metaDurationMs, knownDurationMs)  // 길이를 모르면 null, 알면 clamp
shouldRepeatSingle(queueLength)                               // 큐에 1곡뿐이면 반복
```

네 함수 다 인자만으로 결과가 정해지는 순수 함수라 mock 없이 `playback-policy.test.ts`로 직접
테스트한다(10 tests). `resolveSeekTarget`은 itunes(`use-itunes-progress`)와
youtube(`use-youtube-progress`)의 `seekToMs`가 둘 다 그대로 호출한다 — "SDK가 알려준 길이 우선,
아직 모르면 지금까지 알던 길이" 규칙이 정책 쪽에 있어 두 어댑터가 각자 다시 정의할 수 없다.

## `#452`에서 드러난 교훈 — 이 분리가 왜 실제로 버그를 막는가

정책을 공유하기 전, YouTube 볼륨 동기화 effect는 deps에 `isReady`가 없었다:

```ts
// 버그가 있던 버전
useEffect(() => {
  const player = playerRef.current;
  if (!player) return;   // 마운트 시점엔 player가 아직 null이라 그냥 리턴
  ...
}, [volume]);   // volume이 안 바뀌는 한 다시 실행 안 됨 → onReady 이후에도 최초 볼륨 미반영
```

itunes 쪽은 같은 문제가 없었다 — `new Audio()`가 동기라 준비 신호 자체가 없기 때문이다. 두
어댑터가 구조적으로 비대칭(단일 파일 vs 3분할)이었던 게 이 차이를 가려서, 정책이 합쳐지기 전까지
드러나지 않았다. deps에 `isReady`를 추가해 고쳤다(현재 `youtube/use-youtube-sync.ts`).

```ts
// 현재
useEffect(() => {
  const player = playerRef.current;
  if (!player) return;
  ...
}, [volume, isReady]);
```

## itunes를 youtube와 대칭 구조로 맞춘 이유 — 테스트 가능성

`use-itunes-playback.ts`는 한때 165줄 단일 파일이었고 `new Audio()`를 훅 내부에서 직접 생성했다.
jsdom에는 진짜 오디오 재생이 없어, 이 상태로는 mock을 꽂을 자리가 없어 단위 테스트가 사실상
불가능했다.

`audioRef`를 `use-itunes-element`가 만들어 `use-itunes-sync`/`use-itunes-progress`에 props로
넘기는 구조로 바꾸면서, 테스트가 `RefObject`에 mock 객체를 직접 넣을 수 있게 됐다:

```ts
const mockAudio = () =>
  ({ volume: 1, loop: false, currentTime: 0, src: '', pause: vi.fn(), load: vi.fn(), play: vi.fn() }) as unknown as HTMLAudioElement;

const audioRef = { current: mockAudio() } as RefObject<HTMLAudioElement | null>;
renderHook(() => useItunesSync({ audioRef, setProgress: vi.fn() }));
```

`use-itunes-sync.test.ts`(10 tests)는 이 구조가 아니었다면 쓸 수 없었다. youtube 쪽은 처음부터
`playerRef`를 props로 받는 구조였다 — iframe 초기화가 비동기라 어차피 인스턴스 생성과 동기화를
분리해야 했기 때문이다. `use-youtube-sync.test.ts`가 먼저 있었고, itunes를 같은 모양으로 맞추며
대칭이 완성됐다.

**교훈**: 어댑터를 분리할 근거를 찾을 때 "지금 로직이 복잡한가"만 보면 놓치기 쉽다. itunes는
youtube보다 로직이 단순해서 분리 안 해도 될 것처럼 보였지만, 실제 결정 요인은 복잡도가 아니라
"SDK 인스턴스를 훅이 직접 만드는가, props로 받는가"였다 — 후자여야 테스트에서 mock을 꽂을 수 있다.

## `use-current-music-actions` — provider와 무관하지만 이 폴더에 있는 이유

`hooks/common/useMusicActions.ts`(글쓰기 모달 열기·보관함 추가 등 provider와 무관한 음악 액션)를
"지금 재생 중인 곡"에 로그인 확인·곡 존재 확인까지 얹어 감싼 훅이다. `MiniPlayerBar`와
`NowPlaying`이 같은 판단(post/save 버튼 클릭 시 로그인 안 됐으면 로그인 모달, 재생 중인 곡 없으면
무시)을 공유해야 해서 컴포넌트 하나가 아니라 여기 뒀다. `use-full-player`/`use-queue-navigation`과
같은 이유로 `hooks/player`에 있지만 `usePlayback()`과는 무관하다.

`hooks/common/useMusicActions.ts`가 매 렌더 새 함수/객체를 반환하던 문제(`#463`)가 이 훅의
`post`/`save`까지 매 렌더 새로 만들게 했었다 — `NowPlaying`의 `memo(NowPlayingMetaActions)`가
사실상 매번 다시 그려지는 원인이었다. 자세한 내용은
`Player-Components-Architecture.md`와 `hooks-player-restructure-analysis.md`의 "후속" 절 참고.

## 새 provider를 추가할 때

1. `types/player.ts`의 `Playback` 타입을 채우는 컴포저 훅(`use-{provider}-playback.ts`)을 하나
   만든다. `useItunesPlayback`/`useYouTubePlayback`처럼 `{ ...progress, seekToMs }` 모양을
   반환해야 `usePlayback()`이 그대로 이어붙일 수 있다.
2. SDK가 준비 신호(비동기 초기화)를 주는지부터 확인한다. 있으면 youtube처럼 `{provider}/`
   서브폴더에 `use-{provider}-player`/`-sync`/`-progress` 3분할 + 필요하면 폴링 훅을 만든다.
   없으면(itunes의 `new Audio()`처럼 동기 생성) 그래도 같은 3분할을 쓴다 — 처음엔 "필요 없다"고
   판단했지만 테스트 가능성 때문에 결국 대칭을 맞추게 됐다(위 "itunes를 대칭 구조로" 참고).
3. seek 계산·볼륨 정규화·반복 규칙처럼 SDK를 모르는 로직은 새로 만들지 말고 먼저
   `playback-policy.ts`에 이미 있는지 확인한다. 있으면 그대로 쓰고, 새 정책이 필요하면 여기에
   추가한다 — 어댑터 파일 안에 다시 구현하면 다음 provider를 추가할 때 또 갈라진다(`#452`가
   정확히 이렇게 생겼다).
4. `audioRef`/`playerRef`에 해당하는 값은 `useRef`로 만들어 하위 훅에 props로 넘긴다. 훅 내부에서
   SDK 인스턴스를 직접 만들고 끝내면 mock을 꽂을 자리가 없어 단위 테스트가 막힌다.
5. 파일명은 kebab-case, `use{Provider}Hook` 같은 접미사는 쓰지 않는다 — 이 폴더 안 전부가 훅이라
   `Hook`은 정보가 없다. `usePlayback()`이 고르는 대상이라는 뜻으로 `Playback` 접미사를 쓴다.
