- **Turborepo**를 기반으로 한 모노레포 구조를 따릅니다.

```sql
root
├── apps
│   ├── web (Next.js)      # 사용자 서비스
│   ├── admin (Vite)       # 관리자 페이지
│   └── api (NestJS)       # 백엔드 서버
├── packages
│   ├── ui                 # 공통 React 컴포넌트 (Design System)
│   ├── config             # ESLint, TSConfig 공통 설정
│   └── utils              # 공통 유틸리티 함수 & 타입
└── package.json

```

