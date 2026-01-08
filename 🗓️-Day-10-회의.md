**2026.01.06**

**[10:00 - 11:00]**

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

---

## ⭐ 요약

- **PR 리뷰 방식(approve 기준) 재정의**
    - `approve`는 “충돌 없음”만으로 처리하지 않고, **코드 흐름/의도 파악 + 최소 품질 기준 충족**을 근거로 한다.
    - 리뷰 시 확인 항목을 체크리스트로 문서화해 팀 공통 규칙으로 관리하기로 했다.
- **테스트/빌드 도구 논의**
    - FE/BE 테스트 도구를 **Jest로 통일**하는 방향에 합의했다.
    - Next.js 환경에서 Vite가 필수인지 조사했고, 현재 단계에서는 **Next 내장 빌드 시스템 + Turborepo**로 충분하다고 판단하여 **Vite는 사용하지 않기로** 했다.
- **상태 관리 도구 결정**
    - 전역 상태(플레이어/모달/UI/인증)를 위해 **Zustand 사용**을 결정했다.
- **Spotify 연동(로그인) 논의**
    - OAuth 플로우를 명확히 이해/문서화하기로 했고, 특히 **PKCE 구현 방식 및 효과(보안/모바일 환경 고려)**를 정리하기로 했다.
    - Spotify 요금제(Free/Premium) 및 Web Playback SDK 제약 조건을 확인해 MVP 범위를 흔들지 않도록 정리하기로 했다.
- **Wiki 문서화 진행 상황 공유**
    - 기술스택/폴더구조/컨벤션 문서화 진행 현황을 공유했고, PR 템플릿/규칙도 함께 정리하기로 했다.

---

## 📌 PR 진행/리뷰 결과(회의에 반영)

### ✅ 대상 PR

- **공통 레이아웃 3분할 구조(사이드바/페이지 영역/뮤직 플레이어) 구현**
- TailwindCSS 설치 및 색상 팔레트/반응형 기본 적용
- 관련 이슈: **#41 공통 레이아웃 구조 작성**

### 🔍 PR 핵심 변경 요약

- **UI 기반 공통 골격 확립**
    - 전 페이지 공통 레이아웃을 3분할로 구성: 좌측 Sidebar / 중앙 Page / 우측 Player
    - 라우팅 영역과 공통 UI 컨테이너 분리
- **반응형 플레이어 전략 제안**
    - 데스크탑: 우측 고정 Player
    - 화면 축소: 하단 Bar 형태 Player로 전환(3분할 유지 어려움 대비)
- **스타일 시스템 초기 세팅**
    - TailwindCSS 설치
    - 피그마 기반 컬러 팔레트 theme 반영
    - 아이콘 라이브러리 `lucide-react` 도입
    - 기본 폰트 Pretendard 적용(추후 변경 가능)

### 🧠 PR에서 나온 논의 포인트(팀 합의로 연결)

- **Next.js 환경에서 Vite/Vitest가 필수인가?**
    - 현재 프로젝트는 Next 기반이므로 Vite에 의존하지 않는 구성이 자연스럽고, 테스트도 **Jest로 통일**하기로 결정(아래 Decision 참고).
- **Sidebar 폴더 위치**
    - Sidebar를 `components`로 둘지 `feature(navigation)`로 둘지 논의했고, IA/역할을 기준으로 후속 합의/정리하기로 했다.

---

## ✅ 작업 항목

- PR 리뷰 체크리스트 문서화(approve 기준 포함) 및 Wiki 반영
- Jest 통일에 따른 기본 테스트 환경 세팅(최소 스모크 테스트 1~2개)
- Zustand 도입 범위 정의(인증/플레이어/모달/UI store 분리 초안)
- Spotify OAuth2 + PKCE 플로우 문서화 및 팀 공유
- Spotify 요금제/SDK 제약 확인 후 “MVP 가능한 재생 범위” 정리
- Sidebar 폴더 정책(components vs features) 결정 및 리포 구조 가이드 업데이트

---

## 📌 결정 사항(Decision)

- PR 승인 전 필수 확인: **(1) 충돌 없음 (2) 코드 흐름 파악**
- 전역 상태 관리: **Zustand 사용**
- 테스트 도구: **Jest로 통일**
- 빌드/번들링: **Vite 사용하지 않음(Next 내장 빌드 + Turborepo)**

---

## 🧪 검증 포인트(Week 1)

- 공통 3분할 레이아웃이 주요 페이지에서 깨지지 않는가(반응형 포함)
- 플레이어 영역이 데스크탑/축소 화면에서 의도한 방식으로 전환되는가
- Tailwind theme(팔레트)가 공통 컴포넌트에 일관되게 적용되는가
- Jest 테스트 파이프라인이 로컬/CI에서 정상 동작하는가(최소 단위)
- Spotify OAuth 문서만 보고도 팀원이 동일 플로우로 구현 가능한가(PKCE 포함)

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