**2026.01.07**

**[10:00 - 11:30]**

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

---

## ⭐ 요약

- Week 1 목표(Spotify 연동 & 컨텐츠 작성)를 달성하기 위한 **UI 기반 골격 작업의 진행 상황을 PR 단위로 공유**하고, 각 PR의 설계 의도/남은 연동 포인트를 확인했다.
- 주요 PR 범위는 **(1) 컨텐츠 작성 모달(Posting) / (2) 좌측 사이드바 + 드로어 컨테이너 / (3) 전역 로딩·에러 UI / (4) 전역 플레이어 UI + Zustand store**로 정리되었다.
- 구현 진행 중 발생한 **타입 안정성/폴더 구조/드로어 UX/Next 환경 경고** 이슈를 공유하고, 팀 규칙(lint/warn 0) 준수 방향으로 정리했다.
- 전역 플레이어(스토어)와 컨텐츠 작성 모달을 “Quick Action”으로 연결하는 **후속 작업(연동 TODO)** 를 명확히 하고, Week 1 데모 시나리오(로그인→검색→재생→작성→DB 확인)에 맞춰 남은 작업을 정리했다.

---

## 📌 PR 진행/리뷰 결과(회의에 반영)

### 1) 콘텐츠 작성 모달 구현 (Closes #30)

- **구현 내용**
    - `ContentWriteModal` UI 및 모달 전역 제어 구조 구축
    - 모달 실행 방식: `useModalStore`로 **modal type 전역 관리 → layout.tsx의 modalContainer에서 렌더**
    - 구성 요소: 썸네일/선택 음악 리스트(순서 변경·삭제)/음악 검색(기존 기능 재사용)/보관함 플리 기반 추가/내용 입력/등록 버튼(POST 요청)
- **결정/논의 포인트**
    - 썸네일 DnD는 현재 미구현(후속)
    - TS 인덱싱 swap에서 `!` 사용 여부 논의 → 기본은 가드로 안정성 확보, 필요 시 `swap` util로 공통화 고려

### 2) 좌측 사이드바 UI + 드로어 컨테이너 (Closes #42)

- **구현 내용**
    - 사이드바 메뉴 버튼 공통 컴포넌트화 + hover/active 디자인 적용
    - `activeItem` 초기값을 `pathname` 기반으로 설정 → 새로고침 시에도 활성 상태 유지
    - 드로어 토글 규칙 구현:
        - 드로어 버튼 재클릭 시 닫힘
        - 다른 드로어 클릭 시 기존 닫고 새로 열림
        - 내비게이션 클릭 시 드로어 닫고 페이지 이동
- **결정/논의 포인트**
    - 드로어 열 때 사이드바가 확장 상태면 자동 축소 로직을 함께 적용(작은 화면 UX 고려)
    - 라우팅 타입 문자열(`profile/archive/sync/home/setting`)과 실제 폴더명/route를 반드시 일치시키기로 공유

### 3) 공통 로딩/에러 UI (Closes #44)

- **구현 내용**
    - `LoadingSpinner`(Suspense fallback) 및 `ErrorScreen`(ErrorBoundary fallback) 구현
    - 에러 발생 영역을 ErrorScreen으로 대체 + “다시 시도” 버튼으로 해당 컴포넌트만 재로딩 가능
- **공유 포인트**
    - 사용 예시 코드 공유 완료(Suspense + ErrorBoundary 조합)

### 4) 전역 플레이어 UI + Zustand 재생 상태/큐 스토어 (Closes #39)

- **구현 내용**
    - `Music` 중심 도메인 타입 정의(ERD와 용어 정합성 확보)
    - Zustand store: `currentMusic/isPlaying/queue` + 액션(`playMusic/togglePlay/addToQueue/remove/moveUp/moveDown/clear`)
    - 규칙 반영: **다른 곡 재생 시 큐에 없으면 맨 앞 삽입**
    - UI: 데스크탑 우측 패널 + 좁은 화면 하단 미니바(반응형)
    - DX 정리: VSCode Tailwind(@theme) 경고 무시, Next 예약 파일명 ESLint 예외, 핸들러 네이밍(handle*) 정리, 배럴 export 도입, Zustand 의존성 추가
- **결정/논의 포인트**
    - Quick Action(게시/저장)은 현재 비활성/빈 handler로 두고, Week 1 목표에 맞춰 다음 작업에서 실제 연결

---

## ✅ 작업 항목

- **Quick Action 연결(Week 1 데모 핵심)**
    - 전역 플레이어의 “게시(+)” → `ContentWriteModal` 오픈 + `initialMusic` 전달
    - “저장(폴더)” → 플레이리스트 드롭다운 + `POST /playlist/{id}/music` 연동(또는 임시 mock)
- **재생 엔진(Spotify) 연동**
    - Spotify Web Playback SDK 초기화 → device_id 확보
    - `play/pause/prev/next`를 실제 API 호출로 연결
- **피드/검색과 플레이어 연결**
    - 카드/검색 결과에서 `playMusic(music)` 호출이 자연스럽게 동작하도록 연결
- **타입 안정성 정리**
    - 인덱스 swap 로직의 `!` 사용은 가드/유틸로 정리(팀 컨벤션 합의)
- **테스트(최소)**
    - playerStore 단위 테스트: playMusic 규칙(토글/교체/맨앞삽입), reorder/remove 검증

---

## 📌 결정 사항(Decision)

- 전역 모달은 **modal type을 store로 관리하고 layout(modalContainer)에서 단일 진입점으로 렌더**한다.
- 사이드바의 활성 상태는 **pathname 기반으로 초기화**하여 새로고침에도 상태가 유지되도록 한다.
- 드로어 UX는 **“하나만 열림 / 재클릭 닫힘 / 내비게이션 시 닫힘”** 규칙을 기본으로 한다.
- 전역 플레이어 도메인 용어는 DB 기준으로 **`Music`로 통일**한다.

---

## 🧪 검증 포인트(Week 1)

- 레이아웃/사이드바/드로어가 라우팅 변화와 함께 **일관된 상태로 동작**하는가(새로고침 포함)
- 모달이 전역 컨테이너에서 **중복 없이 단일로 제어**되는가(타 모달과 충돌 없음)
- 전역 플레이어 store 규칙(다른 곡 재생 시 큐 맨앞 삽입/토글)이 **UI와 일치**하는가
- 로딩(Suspense)과 에러(ErrorBoundary)가 실제 데이터 fetch 구간에 적용될 준비가 되었는가
- Quick Action을 연결했을 때 데모 시나리오(재생→작성)가 끊기지 않는가

---

## 🧭 VIBR 프로젝트 디렉터리 구성(개괄)

```
.
├─ apps/
│  ├─ web/                # VIBR 서비스(Next.js)
│  ├─ api/                # NestJS API 서버
│  └─ docs/               # 문서/가이드
├─ packages/
│  ├─ ui/                 # 공통 UI 컴포넌트
│  ├─ shared/             # 공통 타입/DTO/유틸
│  ├─ eslint-config/
│  └─ typescript-config/
├─ infra/                 # (선택) docker, nginx, scripts
├─ .github/workflows/     # CI
└─ turbo.json / pnpm-workspace.yaml

```

---

원하면, 위 회의록에 **“PR별 담당자/리뷰어/머지 조건”**(예: approve 1명 이상 + lint 통과 + 체크리스트)까지 붙여서 더 실무형으로 다듬어줄게.