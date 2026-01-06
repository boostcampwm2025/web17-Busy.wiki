**2026.01.05**

**[10:00 - 17:00]**

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

⭐ **요약**

- **주간 구현 목표/데모 시나리오/이슈 작성**을 목표로 Week 1 계획을 확정했다. Week 1의 핵심 목표는 **Spotify 연동(OAuth2 + Web Playback SDK)과 컨텐츠 작성(Posting)** 까지 “끊김 없는 코어 루프”를 데모 가능한 수준으로 만드는 것이다.
- **Week 1 데모 시나리오**를 다음과 같이 합의했다.
    - **로그인 → 음악 검색 → 전역 플레이어 재생 → (음악 듣기 또는 컨텐츠 작성) → DB에서 music/post 레코드 확인**
- **구현 범위(P0 기능)** 를 명확히 하기 위해, Week 1에서 배포 가능한 “최소 기능 묶음”을 정의했다.
    - 공통 UI/스켈레톤(3단 레이아웃 + Drawer/Modal/빈 페이지)
    - Spotify OAuth2 로그인(PKCE + Callback + JWT + deviceId 획득/등록)
    - Spotify API 기반 음악 검색(디바운스 + 결과 액션 버튼: 재생/보관함 추가/컨텐츠 작성)
    - 전역 음악 플레이어(재생/일시정지, 큐 관리, 트랙 변경 시 DB 저장/동기화)
    - 컨텐츠 작성 모달(UI + 썸네일 업로드 + 선택 음악 목록 + 등록 시 DB 저장)
- **우선순위 기준**을 합의했다.
    1. 다른 곳 의존 없이 단독 구현 가능
    2. 이후 기능에서 재사용되거나 기반이 되는 기능
    3. 선행 기능 완료 후에만 가능한 기능(서버 동기화/DB 저장 등)
- **Issue 단위로 작업을 분해**하고, 각 이슈의 체크리스트(세부 task)를 작성했다. 특히 Spotify OAuth는 “PKCE → Redirect → Callback 검증 → 서버 토큰 교환 → JWT 발급 → SDK 초기화 → deviceId 등록” 순으로 분해했다.
- **작업 분배 및 소요시간(가견적)** 을 확정했다.
    - 공통 UI(10h+) / Spotify 로그인(12h) / 플레이어 UI(12h+) / 컨텐츠 작성 UI(7h) / 음악 검색(7h)
- **모노레포 폴더 구조 방향**을 합의했다.
    - `apps/web(Next)`, `apps/api(Nest)`를 중심으로, FE/BE 공통 계약을 위한 `packages/shared`를 추가한다.
    - 도메인 단위로 FE는 `features/*`, BE는 `modules/*`로 정리한다(ERD 기준 모듈 분리).

✅ **작업 항목**

**1) Week 1 1순위(P0)**

- **공통 UI 및 스켈레톤**
    - 담당: 김예빈(메인), 김승호(로딩/에러)
    - 산출물: 3단 레이아웃(Sidebar/Main/Player), Drawer(검색/알림), 공통 Modal(로그인/생성), 빈 페이지 라우팅, 로딩/에러 화면
- **Spotify OAuth2 로그인**
    - 담당: 문예찬
    - 산출물: PKCE 유틸, Authorization URL/Redirect, Callback 라우트(state 검증), `POST /auth/login/spotify`, JWT 저장, SDK 초기화, `deviceId` 획득 및 서버 등록 정책 확정
- **전역 플레이어 UI**
    - 담당: 장재혁
    - 산출물: 전역 플레이어 UI(앨범아트/컨트롤/재생바), 재생목록(큐) UI 및 Reorder/Remove
- **컨텐츠 작성 UI**
    - 담당: 김승호
    - 산출물: 작성 모달(썸네일 DnD, 선택 음악 리스트, 음악 검색 연동, 내용 입력, 등록 버튼)

**2) Week 1 2순위(P1 기반)**

- **Spotify SDK 연동(Core Player)**
    - 담당: 김승호
    - 산출물: SDK 로드/초기화, `device_id` 전역 저장, 재생/일시정지 API 호출 연결
- **Spotify API 음악 검색**
    - 담당: 장재혁(검색 UI/연동), 김예빈(액션 처리 일부)
    - 산출물: 검색 Drawer UI, 디바운스 검색, 결과 액션(재생/보관함/작성) 연결, music upsert 유틸 연결

**3) Week 1 3순위(선행 필요)**

- **서버 동기화 및 DB 저장**
    - 전역 플레이어 목록/현재곡 로드/저장, track 변경 시 music upsert + now playing 업데이트
    - 컨텐츠 작성 API(`/post` CRUD) 및 상세 조회
    - 담당: 김승호(플레이어 동기화), 문예찬(`/post` API)

**4) 문서/구조**

- **모노레포 구조 반영**
    - `apps/api` 추가, `packages/shared` 생성(공통 DTO/enum/provider/type)
    - 담당: 장재혁(초안 구조/가이드 정리)

---

📌 **결정 사항(Decision)**

- Week 1 데모는 **“로그인→검색→재생→(작성)→DB 확인”** 으로 고정한다.
- Spotify 로그인은 **PKCE 기반 OAuth2 + Callback 검증(state 포함)** 을 사용하고, 로그인 완료 시 `deviceId`까지 확보하는 것을 목표로 한다.
- 모노레포는 **apps(web/api) + packages(shared/ui)** 중심으로 확장하며, FE/BE 공통 계약을 `packages/shared`에 둔다.

---

🧪 **검증 포인트(Week 1)**

- OAuth 성공/실패 케이스(취소/만료/state 불일치/SDK 초기화 실패)에서 재시도 UX가 동작하는가
- 검색 디바운스가 과도한 호출을 막고, 로딩/결과없음/에러 상태가 분기되는가
- 전역 플레이어가 페이지 이동에도 상태를 유지하는가(재생 지속성)
- music/post 레코드가 **중복 없이** 저장되는가(upsert 기준 확인)

---

🧭 **VIBR 프로젝트 디렉터리 구성**

```
.
├─ apps/
│  ├─ web/                # VIBR 서비스(Next.js)
│  ├─ api/                # NestJS API 서버 (추가)
│  └─ docs/               # 문서/가이드(Next.js) - 유지
├─ packages/
│  ├─ ui/                 # 공통 UI 컴포넌트
│  ├─ shared/             # 공통 타입/DTO/유틸(추가)
│  ├─ eslint-config/
│  └─ typescript-config/
├─ infra/                 # (선택) docker, nginx, scripts
├─ .github/workflows/     # CI
└─ turbo.json / pnpm-workspace.yaml
```

- **apps/web**: 화면/UX(3단 레이아웃, 플레이어 지속성, 모달/드로어)
- **apps/api**: 도메인 모듈(ERD 기준) + 인증/Spotify 토큰 교환
- **packages/shared**: FE/BE DTO/enum 공유로 “계약 불일치” 방지
- **infra/**: 도커/엔진엑스/배포 스크립트
---