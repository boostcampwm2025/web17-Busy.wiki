<details>
<summary>📚 <strong>목차 보기 (Click to Expand)</strong></summary>
<br>

1. [Tech Stack (기술 스택)](#tech-stack-기술-스택)
    - [Frontend](#frontend)
    - [Backend & Data](#backend--data)
    - [Common](#common)
    - [Environment](#environment)
    - [Infrastructure](#infrastructure)
2. [System Architecture (시스템 아키텍처)](#system-architecture-시스템-아키텍처)
    - [프로젝트 구조 (Project Structure)](#프로젝트-구조-project-structure)
    - [데이터 아키텍처 (Data Architecture)](#데이터-아키텍처-data-architecture)
        - [MySQL](#mysql-main-relational-db)
        - [Redis](#redis-caching--streaming-log)
        - [Neo4j](#neo4j-graph-db---추천-엔진)
        - [데이터 파이프라인 아키텍처](#데이터-파이프라인-아키텍처)
3. [Key Modules & API Flow (주요 모듈 및 흐름)](#key-modules--api-flow-주요-모듈-및-흐름)
    - [음악 데이터 일관성 관리 (Music Flow)](#음악-데이터-일관성-관리-music-flow)
    - [실시간 인기글 집계 흐름 (Trending Flow)](#실시간-인기글-집계-흐름-trending-flow)
    - [로그 기반 관계 수집 및 추천 엔진](#로그-기반-관계-수집-및-추천-엔진-graph-relationship-flow)
    - [맞춤형 컨텐츠 필터링 및 서빙 흐름](#맞춤형-컨텐츠-필터링-및-서빙-흐름-algorithm-serving-flow)
</details>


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

## 음악 데이터 일관성 관리 (Music Flow)
> 서비스는 YouTube, iTunes 등 다양한 외부 플랫폼의 소스를 활용합니다. 외부 API 검색 결과를 단순히 클라이언트에서만 소비할 경우, 컨텐츠 공유 시 다른 유저가 동일한 음악을 재생하기 위해 다시 검색하거나 외부 API를 재호출해야 하는 비효율이 발생합니다.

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

## 실시간 인기글 집계 흐름 (Trending Flow)
> 서비스 내에서 유저들의 반응을 실시간으로 수집하여 현재 가장 있기있는 컨텐츠를 산출합니다. 매번 RDB 조사하여 랭킹을 계산하는 방식은 트래픽 증가 시 데이터베이스에 치명적인 부하를 줄 수 있으므로, 메모리 기반의 캐시와 스트림 처리를 조합한 아키텍처를 채택했습니다.

- 이를 해결하기 위해 'Event-Driven 가중치 합산' 전략을 채택했습니다.
  - 도입 배경: 수만 건의 포스트 중 실시간 인기글을 추출하기 위해 복잡한 JOIN과 집계 쿼리를 RDB에서 매번 수행하는 것은 성능상 불가능합니다.
  - 핵심 메커니즘: 유저의 활동(좋아요, 댓글 등)이 발생할 때마다 비동기적으로 이벤트를 발행하고, Redis의 Sorted Set을 활용해 점수를 실시간으로 합산 및 정렬합니다.
  - 기대 효과: 정렬된 랭킹 데이터를 메모리(Redis)에서 즉시 조회할 수 있어 응답 속도가 비약적으로 빠르며, 메인 DB의 부하를 이벤트 발행 시점으로 분산시킬 수 있습니다.

### 주요 모듈 및 API 흐름

#### 실시간 이벤트 수집 및 점수 반영 흐름
> 유저의 상호작용이 인기점수에 반영되는 데이터 파이프라인입니다.

1. 이벤트 감지 (Interceptor): 유저가 좋아요를 누르거나 댓글을 작성하면, LikeStreamLogInterceptor 등이 해당 액션을 가로챕니다.
2. 로그 발행 (Redis Stream): 인터셉터는 메인 비즈니스 로직에 영향을 주지 않도록, 발생한 이벤트를 Redis Stream에 즉시 발행합니다.
3. 이벤트 소비 (TrendingStreamConsumer): 별도의 워커인 TrendingStreamConsumer가 스트림에서 로그를 읽어와 액션별로 정의된 가중치(예: 좋아요 +5점, 댓글 +10점)를 계산합니다.
4. 랭킹 갱신 (TrendingRankStore): 계산된 점수는 Redis의 Sorted Set(ZSET) 구조인 TrendingRankStore에 반영됩니다. 동일한 포스트 ID에 대해 점수가 누적 합산됩니다.
5. 시간 경과에 따른 감쇄 (Decay Job): TrendingDecayJob이 주기적으로 실행되어 오래된 글의 점수를 일정 비율로 삭감(Decay)함으로써, 과거의 인기글이 계속 상단에 머무르지 않고 새로운 컨텐츠가 올라올 수 있도록 관리합니다.

## 로그 기반 관계 수집 및 추천 엔진 (Graph Relationship Flow)
> 단순한 수치 기반의 인기를 넘어, 유저 간의 취향 연결성을 파악하기 위해 서비스 내 모든 인터랙션을 관계 데이터로 전환합니다. 추천 알고리즘의 근간이 됩니다.

- 이를 위해 'Stream-to-Graph' 전환 전략을 채택했습니다.
  - 도립 배경: RDB의 행(Row) 기반 데이터만으로는 유저-유저, 유저-음악 간의 복잡한 다차원 관계망을 분석하고 추천에 활용하기 어렵습니다.
  - 핵심 메커니즘: Redis Stream으로 수집된 활동 로그를 AlgorithmStreamConsumer가 소비하여 그래프 데이터베이스(Neo4j)에 노드(Node)와 관계(Edge)로 기록합니다.
  - 기대 효과: "A를 좋아하는 유저는 B도 좋아한다"와 같은 필터링이나 "C 유저와 비슷한 취향을 가진 그룹"을 찾는 그래프 탐색을 실시간으로 수행할 수 있습니다.

### 주요 모듈 및 API 흐름
#### 유저 그룹화 및 알고리즘 피드 흐름
> 유저가 속한 특정 관심사 그룹(Community) 내에서 의미 있는 컨텐츠를 판단하여 제공합니다. 이는 유저 개개인에게 최적화된 '발견'의 경험을 제공합니다.

1. 로그 소비 (AlgorithmStreamConsumer): Trending Flow와 동일한 Redis Stream을 구독하여 유저의 액션(팔로우, 좋아요, 재생 등) 로그를 가져옵니다.
2. 그래프 모델링: 수집된 데이터를 기반으로 Neo4j에 (:User)-[:LIKES]->(:Post), (:User)-[:FOLLOWS]->(:User)와 같은 형태로 관계를 생성하거나 강화(Weight 증가)합니다.
3. 취향 근접도 계산: Louvain 알고리즘을 적용하여 각 유저, 컨텐츠별 groupId를 산출하고 관리합니다.


## 맞춤형 컨텐츠 필터링 및 서빙 흐름 (Algorithm Serving Flow)
> 전체 인기글이 대중적인 트렌드를 반영한다면, 알고리즘 피드는 유저의 취향 그룹(Community) 내에서 검증된 컨텐츠를 큐레이션합니다. 이를 통해 유저는 자신의 관심사와 밀접한 음악과 컨텐츠를 끊임없이 발견할 수 있는 경험을 제공받습니다.

- 'Community-First Candidate Selection' 전략을 채택했습니다.
  - 도입 배경: 수집된 관계 데이터를 단순 조회하는 것만으로는 '어떤 글을 먼저 보여줄 것인가'에 대한 우선순위를 정하기 어렵습니다. 또한, 나와 관계없는 그룹의 인기글은 오히려 노이즈가 될 수 있습니다.
  - 핵심 메커니즘: 유저가 속한 GroupId를 기반으로, 해당 그룹 내에서 상호작용(Edge Weight)이 가장 활발한 컨텐츠를 1차 후보군으로 선정합니다.
  - 기대 효과: 나와 음악적 취향이 유사한 사람들이 반응한 글을 우선적으로 노출함으로써, 피드의 만족도를 높이고 서비스 체류 시간을 증대시킵니다.


### 주요 모듈 및 API 흐름
#### 알고리즘 피드 요청 및 데이터 결합 흐름
> 계산된 그룹 정보와 관계 데이터를 활용하여 실제 클라이언트에게 피드를 내려주는 과정입니다.

1. 피드 요청 (Feed Request): 유저가 앱의 '추천 피드' 탭에 진입하면 FeedService에 알고리즘 추천 목록을 요청합니다.
2. 유저 그룹 식별 (Identify Group): AlgorithmService는 Neo4j에서 해당 유저 노드(:User)에 할당된 communityId(Louvain 알고리즘의 결과값)을 주기적으로 조회하여 Redis에 저장합니다.
3. 후보군 추출 및 필터링: 인기글 캐싱을 통해 Redis에 저장된 인기 컨텐츠 목록 중, 요청 유저의 communityId에 포함된 컨텐츠를 탐색합니다.
4. 데이터 수화 (Data Hydration): ID와 그룹 정보만 가지고 있으므로, 확정된 포스트 ID 목록(postIds)을 이용해 MySQL(PostRepository)에서 실제 게시글 내용, 작성자 프로필, 음악 메타데이터 등을 조회(In-Memory Join)합니다.
6. 최종 응답 (Response): 인기 컨텐츠와 그룹화를 통해 선별된 선호 예상 컨텐츠리스트가 클라이언트에 반환합니다.

