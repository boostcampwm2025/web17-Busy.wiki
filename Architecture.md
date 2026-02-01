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

### MySQL (Main Relational DB)
> 서비스의 중추적인 역할을 하며, 데이터의 무결성(Integrity)과 일관성(Consistency)이 중요한 핵심 도메인 데이터를 관리합니다.

- MySQL을 선택한 이유 (정합성 보장):
  - ACID 트랜잭션: 게시글 생성, 음악 연결, 알림 생성을 하나의 트랜잭션으로 묶어 전체가 성공하거나 실패함을 보장함으로써 데이터 불일치를 원천 차단합니다.
  - 외래 키(Foreign Key) 제약 조건: author_id나 post_id 등이 실제 존재하는 데이터인지 DB 레벨에서 강제하여 참조 무결성을 유지합니다.
  - 엄격한 스키마: SNS 특성상 데이터 구조의 변동보다 데이터 간의 정확한 연결이 우선이었기에, 정형화된 스키마를 제공하는 RDB가 적합했습니다.
- 구현 전략:
  - TypeORM 활용: Post, User, Comment 등을 엔티티로 정의하고 관계(One-to-Many 등)를 명시하여 객체-관계 매핑을 최적화했습니다.
  - 성능 최적화: 무한 스크롤 피드 조회 시 성능 저하를 막기 위해 커서 기반 페이지네이션을 구현했습니다.
- PostgreSQL도 훌륭한 대안이었으나, 팀 내 숙련도와 Real MySQL 스터디를 통해 얻은 인덱스 및 실행 계획 최적화 지식을 실제 서비스에 적용하기 위해 MySQL을 최종 선택했습니다.


### Redis (Caching & Streaming Log)
> 고성능 인메모리 저장소로, 시스템의 반응 속도를 높이고 실시간 데이터를 처리하는 통로로 활용됩니다.

- 목적:
  - 추천 알고리즘을 위한 캐싱, 그래프 db 및 recap 등 기능 고도화를 위한 로그 저장
  - 단순한 캐싱(Memcached)을 넘어, 로그 데이터를 순차적으로 쌓고 여러 컨슈머가 읽어갈 수 있는 Pub/Sub 및 Streaming 기능이 필요했습니다.
- 구현 핵심: Redis Stream을 도입하여 유저 액션 로그를 수집하는 파이프라인을 구축했습니다.
  - trending-rank-store를 통해 실시간 인기글 점수를 Sorted Set으로 관리하며 초단위 랭킹 변동을 가볍게 처리합니다.
  - 실시간성과 분석의 분리: Neo4j는 복잡한 관계 분석에 최적화되어 있지만, '지금 이 순간 가장 많이 클릭된 곡' 같은 단순 집계는 인메모리 기반인 Redis가 압도적으로 빠릅니다. 실시간 랭킹은 Redis 내에서 즉시 처리하고, 심층적인 취향 분석은 Neo4j에서 배치로 수행하는 이원화 전략이 가능해집니다.
  - 단일 로그의 다중 활용: 하나의 유저 액션 로그가 Neo4j(추천 엔진용)뿐만 아니라 실시간 인기 순위(Redis Sorted Set)나 취향 분석을 위한 데이터에도 반영되어야 할 수 있습니다. 동일한 로그 스트림을 여러 컨슈머 그룹이 각자의 목적에 맞게 읽어갈 수 있습니다. 예를 들어, 한 컨슈머는 Neo4j의 그래프 관계를 갱신하고, 다른 컨슈머는 실시간 인기글 점수를 계산하는 식입니다.

### Neo4j (Graph DB - 추천 엔진)
> 사용자와 사용자, 사용자와 컨텐츠 등 연결(Relationship)을 분석하여 추천 서비스를 제공하기 위한 특수 목적 저장소입니다.

- 목적:
  - "내가 팔로우한 유저가 좋아하는 음악" 혹은 "나와 취향이 유사한 유저"를 찾는 쿼리는 RDB에서 수단계의 Join을 발생시켜 성능을 기하급수적으로 떨어뜨립니다. Busy의 핵심 가치인 '음악 취향 기반 연결'을 구현하기 위해 관계 그 자체를 데이터로 저장하는 그래프 DB 도입이 필수적이었습니다.
- 구현 핵심: algorithm-stream-consumer가 Redis에서 로그를 읽어와 Neo4j의 노드(User, Music)와 관계(FOLLOW, LIKE)를 실시간으로 업데이트합니다.
  - Louvain 알고리즘과 같은 그래프 알고리즘을 활용해 커뮤니티를 탐색하고, 개인화된 추천 피드 산출의 근거 데이터로 활용합니다.

### 데이터 파이프라인 아키텍처
> 데이터가 단순히 저장되는 것이 아니라, 서비스의 상황에 맞춰 가공되고 흐르는 과정을 설계했습니다.

1. Event Ingestion (발생): 
    - BE: 유저가 LikeController를 통해 좋아요를 누르면 MySQL에 즉시 반영됨과 동시에 LikeStreamLogInterceptor가 Redis Stream으로 이벤트를 발행합니다.
    - FE: 유저가 접속시 로그를 저장하는 큐를 생성하고 주기적으로 API요청이 이뤄지지 않는 로그를 서버로 전송해 Redis Stream에 이벤트를 발행합니다.
2. Asynchronous Processing (가공): 메인 서버의 응답 속도에 영향을 주지 않도록, 별도의 컨슈머가 Redis Stream을 구독하여 Neo4j에 관계 데이터를 동기화합니다.
3. Intelligent Serving (제공): FeedService는 추천이 필요할 때 Neo4j에서 계산된 유저 목록을 기반으로 MySQL에서 최종 게시글 데이터를 추출하여 사용자에게 전달합니다.

# Key Modules & API Flow (주요 모듈 및 흐름)

## 음악 데이터 일관성 관리 (Music)
> Busy 서비스는 YouTube, iTunes 등 다양한 외부 플랫폼의 소스를 활용합니다. 외부 API 검색 결과를 단순히 클라이언트에서만 소비할 경우, 컨텐츠 공유 시 다른 유저가 동일한 음악을 재생하기 위해 다시 검색하거나 외부 API를 재호출해야 하는 비효율이 발생합니다.

- 이를 해결하기 위해 Busy는 '검색 후 상호작용 시점의 영속화' 전략을 채택했습니다.

  - 도입 배경: 외부 소스에 대한 의존도를 낮추고, 유저 간 컨텐츠 공유 시 검색 과정 없는 즉각적인 재생 환경을 제공하기 위함입니다.
  - 핵심 메커니즘: 유저가 검색 결과에 대해 특정 액션(플레이어 추가, 보관함 저장, 게시글 작성 등)을 취하는 즉시 해당 음악 정보를 서비스 내 RDB(Music 엔티티)에 저장합니다.
  - 기대 효과: 공유된 컨텐츠를 접한 다른 유저는 별도의 외부 요청 없이 서비스 내부 ID만으로 음악 정보를 조회하고 재생할 수 있어 끊김 없는 사용자 경험을 누릴 수 있습니다.

### 주요 모듈 및 API 흐름
#### 음악 검색 및 도메인 영속화 흐름
> 유저가 외부 음악을 검색하고 자신의 컨텐츠로 편입시키는 과정에서의 데이터 흐름입니다.
<img width="1167" height="107" alt="제목 없음-2025-08-04-1349" src="https://github.com/user-attachments/assets/f997cb9a-59f6-4db4-9dd1-7ffe441ac71c" />

1. 검색 수행: 유저가 검색 창에 키워드를 입력하면 프론트엔드에서 외부 API(Spotify, YouTube 등)를 호출하여 결과를 표시합니다.
2. 상호작용 발생: 유저가 검색 결과 중 특정 곡을 선택하여 '게시글 작성'이나 '플레이리스트 추가' 버튼을 클릭합니다.
3. 음악 등록 API 호출 (POST /music): 선택된 외부 소스 데이터(trackUri, title, artist, albumCover 등)가 서버로 전달됩니다.
4. RDB 영속화: MusicService는 해당 곡이 이미 DB에 존재하는지 확인 후, 없는 경우 새로운 Music 엔티티로 저장하고 서비스 고유의 musicId를 발급합니다.
5. 도메인 연결: 발급된 musicId를 활용하여 게시글(PostMusic) 또는 플레이리스트(PlaylistMusic)와의 관계를 생성합니다.

#### 공유 컨텐츠 재생 흐름
> 다른 유저가 공유된 게시글을 통해 음악을 감상할 때의 데이터 흐름입니다.
<img width="1167" height="107" alt="제목 없음-2025-08-04-1349" src="https://github.com/user-attachments/assets/e5f8306c-5247-4874-96a3-0a42c5eb9517" />

1. 컨텐츠 조회: 유저가 피드에서 특정 게시글을 확인합니다 (GET /post/:id).
2. 데이터 수신: 응답 데이터에는 이미 RDB에 저장되어 있던 musics 정보가 포함되어 있습니다.
3. 플레이어 로드: 클라이언트는 외부 API를 재검색할 필요 없이, 수신된 trackUri와 provider 정보를 즉시 usePlayback 훅에 전달합니다.
4. 재생 실행: 서비스 전역 플레이어는 전달받은 고유 식별자를 통해 해당 플랫폼의 SDK 또는 API를 사용하여 음악을 재생합니다.


