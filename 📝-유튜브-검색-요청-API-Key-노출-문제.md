## 문제 상황

```
[브라우저] ──(API Key 포함 요청)──▶ [YouTube API]
```

- 기존 구조에서는 YouTube API Key를 클라이언트에서 사용하기 위해 `NEXT_PUBLIC_` 환경변수로 관리 필요
- 이로 인해 **API Key가 브라우저 네트워크 탭에 그대로 노출됨**
- 누구나 키를 복사해서 악용할 수 있는 구조

## 해결 방법

### 옵션 A: Next.js를 프록시 서버로 활용

```
[브라우저] → [Next.js(Route Handler)] → [YouTube API]
```

**장점**

- API Key를 서버 환경변수로만 관리 가능 → 브라우저 노출 차단
- 별도 백엔드 개발 없이 빠르게 적용 가능
- Next.js App Route Handler 그대로 활용 가능

**단점**

- 외부 API 호출 로직이 Next에 위치 → 백엔드 서버와 책임 분리 애매

### 옵션 B: NestJS에 YouTube 검색 모듈 추가

```
[브라우저] → [NestJS] → [YouTube API]
```

**장점**
- 검색 로직이 백엔드에 위치 → 책임 분리 명확
- 캐싱, 로깅 등을 확장하기 용이

**단점**
- 새로운 모듈 설계 필요

## 최종 결정 - Next.js를 프록시로 사용

### 동작 방식

```
[브라우저] ──(검색 요청)──▶ [Next.js Route Handler]
                                        └─(API Key 포함 요청)─▶ [YouTube API]
```

1. 클라이언트는 `GET /api/youtube-search` 형태로 **Next 내부 API 호출**
2. Next 서버는 **서버 환경변수(`process.env.YOUTUBE_SEARCH_API_KEY`)로 키 접근**
3. Next가 대신 YouTube API를 호출
4. 응답 결과만 클라이언트로 반환

### 선택 이유

- **빠른 개발 속도:** Nest에 새 모듈을 추가하는 대신 Route Handler만으로 빠르게 구현 가능
- **학습 및 프레임워크 활용 경험:** Next.js App Router + Route Handler 기반 서버 기능 활용 경험

---

## 📌 추가 문제 ① YouTube API Key 제한 방식 변경 필요

### 문제 상황

기존 API Key는 **HTTP Referer 기반 제한**으로 설정됨

- 브라우저 요청 → Referer 정상 포함 → 문제 없음
- 서버(Next) 요청 → Referer가 `<empty>` → Google이 차단

즉, **서버에서 요청하도록 구조를 바꾸면서 기존 키 정책이 맞지 않는 문제 발생**

### 해결 방법

새로운 API Key를 발급하고 서버 요청에 맞게 제한 방식 설정

- `YOUTUBE_SEARCH_API_KEY` (FE dev) : 제한사항 X
- `YOUTUBE_SEARCH_API_KEY` (FE prod) : "HTTP 리퍼러" 제한 대신 **IP 주소**로 요청 제한 설정
    - 이때 YouTube API 요청이 “외부로 나갈 때 쓰는 IP”로써 **NAT Gateway IP** 등록

## 📌 추가 문제 ② 배포 환경에서 404 에러 발생

### 문제 상황

배포 환경에서:

- `/api/youtube-search` 요청이 **Next가 아니라 Nest 서버로 전달됨**
- 결과적으로 Next Route Handler가 실행되지 않고 404 발생

### 해결 방법

- NCP ALB의 리스너 규칙에 라우팅 경로 추가 설정 (Target Group: frontend)
- 그 외 `/api/*` 요청 → 기존 라우팅 유지 (Target Group: backend)

## 최종 구조

```
클라이언트
     │
     ▼
Next.js (Route Handler)
     │  ← API Key 보관
     ▼
NAT Gateway (Public IP)
     │
     ▼
YouTube API
```

## 참고 사항

- Nest 서버와 Next 서버 API 경로를 명확히 구분하기 위해 Next 앱 라우터 경로명을 `/api/*` 에서 `/internal-api/*` 등으로 변경 고려
- 유튜브 1일 요청량 제한을 고려하여 백엔드 서버에 캐싱 필요성 고려