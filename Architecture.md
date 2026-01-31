# Tech Stack (기술 스택)

### Frontend
![Next JS](https://img.shields.io/badge/NextJS-black?style=for-the-badge&logo=next.js&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Zustand](https://img.shields.io/badge/zustand-453F39?style=for-the-badge)

### Backend & Data
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803.svg?style=for-the-badge&logo=typeorm&logoColor=white)

![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white) 
![Neo4J](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)

### Common
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white)
 

### Environment
![Turborepo](https://img.shields.io/badge/turborepo-%23EF4444.svg?style=for-the-badge&logo=turborepo&logoColor=white)
![PNPM](https://img.shields.io/badge/pnpm-%234a4a4a.svg?style=for-the-badge&logo=pnpm&logoColor=f69220)
![GitHook](https://img.shields.io/badge/Husky_(Git_Hook)-F05032.svg?style=for-the-badge&logo=git&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white)  

### Infrastructure
![Naver Cloud Platform](https://img.shields.io/badge/naver_cloud_platform-%2303C75A.svg?style=for-the-badge&logo=naver&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)


# System Architecture (시스템 아키텍처)
## 프로젝트 구조 (Project Structure)
```
web17-Busy/
├── apps/
│   ├── api/          # NestJS 기반 백엔드 API 서버
│   └── web/          # Next.js 기반 프론트엔드 웹 어플리케이션
├── packages/
│   ├── dto/          # FE-BE 간 공용 데이터 전송 객체 (Data Transfer Object)
│   ├── eslint-config/# 공통 린트 설정
│   ├── typescript-config/ # 공통 타입스크립트 설정
│   └── ui/           # 공통 UI 컴포넌트 라이브러리
└── turbo.json        # Turborepo 빌드 파이프라인 설정
```
### 백엔드(api/)
- 도메인 중심 계층 설계 (Domain-Driven Layering)
> 서비스는 NestJS의 모듈 시스템을 활용하여 각 도메인(User, Post, Music 등)이 독립된 비즈니스 로직을 갖도록 설계되었습니다.

  - 도메인 분리: 각 기능은 src/modules/ 하위의 독립된 디렉토리로 격리되어 있으며, 자체적인 Entity, Controller, Service, Repository를 가집니다.
  - 관심사 분리 (SoC):
    - Controller: 외부 요청을 수신하고 응답을 반환하는 진입점입니다.
    - Service: 핵심 비즈니스 로직 및 도메인 간의 흐름을 제어합니다.
    - Repository: 데이터베이스(MySQL)와의 통신을 전담하며, typeorm을 주입받는 방식으로 커스텀한 repository를 구현하고 로직에서 데이터 영속성을 분리합니다.
    - Entity: 데이터베이스 스키마와 1:1 매핑되는 도메인 모델 정의입니다.

  - 공용 패키지 활용: FE와 BE 사이의 데이터 정합성을 위해 별도의 packages/dto를 참조하여 통신 규격을 강제합니다.
#### 구조 예시 (Post Module):
```
apps/api/src/modules/post/
├── entities/       # Post, PostMusic 엔티티 정의
├── post.controller.ts # 게시글 CRUD API 엔드포인트
├── post.service.ts    # 게시글 작성, 수정, 삭제 비즈니스 로직
└── post.repository.ts # TypeORM 기반 데이터 접근 로직
```

### 프론트엔드(web/)
- 기능별 설계 및 원자적 구조
> Next.js의 App Router를 기반으로 하되, 컴포넌트의 재사용성과 유지보수성을 극대화하기 위해 기능(Feature) 중심의 원자적 설계를 채택하고 있습니다.
  - 단방향 데이터 흐름
    - 유저 → UI → Hook → Store → UI의 데이터 흐름으로 유지보수성과 예측 가능성을 높였습니다.
  - 기능별 모듈화: 특정 도메인에 종속된 컴포넌트들은 src/components/{domain}/ 구조로 관리됩니다 (예: feed, player, playlist).
  - Atomic 구조 지향:
    - Partials: 큰 컴포넌트(Organism/Molecule)를 구성하는 작은 단위의 부품들을 기능별로 구분한 폴더에 위치시켜 코드의 파편화를 방지합니다.

#### 구조 예시 (Post Component):
```
apps/web/src/components/post/
├── PostCard.tsx         # 게시글 전체를 아우르는 메인 컴포넌트
└── partials/            # PostCard 내부를 구성하는 원자적 부품들
    ├── PostActions.tsx  # 좋아요, 댓글 버튼 등 액션 영역
    ├── PostHeader.tsx   # 작성자 정보 및 시간 표시 영역
    └── PostMedia.tsx    # 앨범 커버 및 음악 재생 영역
```




## 데이터 아키텍처 (Data Architecture)

# Key Modules & API Flow (주요 모듈 및 흐름)
