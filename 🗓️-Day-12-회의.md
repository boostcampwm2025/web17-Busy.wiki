**2026.01.08**

**[12:00 - 21:00]**

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

---

## ⭐ 요약

- Week 1 데모 시나리오(로그인→검색→재생→작성→DB 확인)를 달성하기 위해 **Spotify OAuth2/PKCE 로그인 플로우와 토큰 관리 흐름을 구현/통합**했다.
    - BE는 **authorization code → Spotify token 교환 → 사용자 식별/생성 → 서비스 JWT 발급**까지 서버 책임으로 정리했다.
    - FE는 **Spotify 권한 페이지 리다이렉트/콜백 처리, JWT 쿠키 저장(httpOnly), access token URL fragment 전달 및 전역 스토어 갱신** 흐름으로 구현했다.
- OAuth 연동 과정에서 발생한 주요 이슈를 공유했다.
    - **deviceId가 null로 남는 문제**, 토큰 `await` 누락, SDK 로드 타이밍(Effect deps) 등 SDK 초기화 경로의 결함 가능성을 확인했다.
    - 해결 방향을 “**공식 SDK 흐름(스크립트 로드 → onReady → Player 생성 → connect → ready에서 deviceId 획득)** 보장”으로 잡고, 체크리스트/교체 코드 방향을 정리했다.
- UI/프론트 공통 작업도 병행되었다.
    - ContentWriteModal에서 사용하던 타입 중복/참조 오류를 정리하고, Sidebar에서 모달이 열리지 않던 버그를 수정했다.
    - Sidebar Drawer 기반의 **검색 UI + 상태 모델(idle/loading/empty/error/success) + 디바운스(300ms) + AbortController로 경합 취소**까지 구현했고, 액션 버튼(재생/보관함/작성)은 후속 연동을 위해 disabled 처리했다.
    - 중앙 페이지(피드/보관함/프로필/설정) 라우팅 및 페이지 단위 `loading.tsx` 스켈레톤 UI를 추가해 기본 화면 골격을 완성했다.

---

## ✅ 작업 항목

- OAuth/SDK 안정화
    - deviceId null 원인 재현 및 해결:
        - SDK 로드 effect 타이밍/의존성 점검
        - `ensureValidToken()` 반환값 `await` 누락 점검
        - deviceId 준비 전 play 호출 방지
        - Premium 계정/권한(scope) 체크 및 오류 메시지 노출
    - “OAuth 성공 → JWT 쿠키 저장 → access token store 반영 → SDK connect → deviceId 확보” E2E 시나리오 점검
- 검색 기능 후속 연동
    - TrackItem 액션 버튼(재생/보관함/작성) 실제 handler 연결
    - 검색 결과 클릭 → `usePlayerStore().playMusic(music)` 연결
- 플레이어 개선/리팩토링 후보 정리
    - currentIndex 계산 방식 개선(파생 selector/Map 캐싱) 이슈 등록 또는 백로그 추가
    - NowPlaying 빈 상태에서도 **앨범 커버 영역 유지**(레이아웃 점프 방지) UI 통일
- PR/문서화
    - OAuth/검색/플레이어/페이지 스켈레톤 PR 병합 기준(approve 체크리스트) 적용
    - Wiki에 OAuth 플로우(도식/시퀀스) 및 “SDK 제약(Premium 등)” 추가

---

## 📌 결정 사항(Decision)

- 인증은 **서버에서 Spotify 토큰 교환 + 서비스 JWT 발급**을 수행하고, 클라이언트에는 **JWT는 httpOnly cookie로 저장**하는 방향을 유지한다.
- 검색 Drawer는 **상태 기반 렌더링(idle/loading/empty/error/success)** 을 표준으로 하고, 과도한 요청을 막기 위해 **디바운스 + AbortController**를 기본 전략으로 사용한다.
- 검색 결과의 “재생/보관함/작성” 액션은 UI 우선 구현 후 **후속 이슈에서 실제 연동**한다.

---

## 🧪 검증 포인트(Week 1)

- OAuth 전체 흐름
    - Redirect → Callback에서 state 검증 및 실패 시 안전하게 홈으로 복귀하는가
    - JWT 쿠키가 저장되고 새로고침 이후에도 인증 상태가 유지되는가(또는 재획득 플로우가 있는가)
- Spotify SDK
    - `player.connect()` 성공 후 `ready` 이벤트로 deviceId가 항상 확보되는가
    - Premium/권한 부족/토큰 만료 시 오류가 사용자/개발자에게 명확히 드러나는가
- 검색
    - 300ms 디바운스가 적용되고, 입력 중 경합이 취소되어 결과가 뒤집히지 않는가
    - 로딩/빈 결과/에러 상태가 명확히 구분되는가
- 페이지 라우팅/스켈레톤
    - 피드/보관함/프로필 페이지에서 loading UI가 라우트 단위로 정상 동작하는가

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

## 📌 PR 진행/공유 내용(회의에 반영)

### 1) Spotify OAuth2 로그인 플로우 구현 (#32, #33, #34)

- **BE**
    - `AuthController.exchange()` : `/auth/spotify/exchange`에서 authorization code 수신 → Spotify token 교환 → JWT + Spotify access token 응답
    - `AuthService.exchange/handleSpotifySignIn/issueJwt` : Config/Jwt 기반 토큰/유저 처리
    - `UserService.findOrCreateBySpotifyUserId()` : 현재는 mock 반환(후속 실제 구현)
- **FE**
    - PKCE/Redirect 유틸: `src/features/auth/server/pkce.ts`, `spotifyAuth.ts`
    - `api/auth/spotify/route.ts` : challenge/state/client_id/redirect_uri 포함해 Spotify 승인 페이지로 redirect
    - `api/auth/spotify/callback/route.ts` : 승인 후 콜백 처리
        - 실패 시 `/`로 redirect(login 플래그)
        - JWT는 httpOnly cookie 저장
        - access token은 URL fragment로 전달
    - `SpotifyTokenFromHash.tsx` : fragment 토큰 파싱 → store 갱신(새로고침 재복구 로직은 TODO)
    - `useSpotifyAuthStore` : access token 전역 관리

### 2) ContentWriteModal 관련 타입/버그 정리

- types 정리: `types/playlist.ts` 추가, `types/index.ts` 참조 위치/변수명 정리
- Sidebar에서 `openModal()`이 실행되지 않던 버그 수정(handleItemClick 외부 위치 문제 수정)

### 3) 검색 Drawer + Spotify Search 연동 (#35, #36)

- Sidebar Drawer 내에서만 검색 UI 렌더링
- 디바운스 300ms + 최소 정책 + AbortController로 경합 방지
- 응답 Track → 프로젝트 `Music` 타입으로 매핑, `market=KR` 고정
- 상태 모델(idle/loading/empty/error/success) 명확화, 로딩/에러는 Drawer 단위에서 일관 처리
- 액션 버튼(재생/보관함/작성)은 후속 연동을 위해 disabled 처리

### 4) 중앙 페이지 라우팅 + 스켈레톤 (#43)

- `app/(home)/, app/archive/, app/profile/, app/setting/` 라우팅 구조 정리
- 라우트 단위 `loading.tsx` 스켈레톤 UI 제공(피드/보관함/프로필)
- skeleton에는 `role="status"` 부여 및 반응형 크기 조절

---

### 🗒️ 리뷰 코멘트 정리

- “전역 플레이어에서 현재 곡 인덱스를 id로 찾아 계산하는 방식”에 대한 피드백은 타당하며,
    
    현 구조의 의도(리오더/삭제 시 인덱스 동기화 버그 방지)를 설명하고,
    
    **Map 캐싱/selector 제공 방식**을 후속 리팩토링 후보로 두기로 했다.
    
- “재생 중 곡이 없을 때에도 앨범 커버 영역 유지”는 UX 안정성 측면에서 유효하며,
    
    **NowPlaying 빈 상태 UI를 미니바/우측 패널 동일하게 맞추는 개선**을 백로그로 추가한다.