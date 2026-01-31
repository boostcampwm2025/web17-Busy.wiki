## (Entity Relationship Diagram) 엔티티 관계도

```mermaid
erDiagram
    USER ||--o{ POST : "작성"
    USER ||--o{ COMMENT : "작성"
    USER ||--o{ LIKE : "좋아요"
    USER ||--o{ FOLLOW : "팔로우/팔로워"
    USER ||--o{ PLAYLIST : "소유"
    USER ||--o{ NOW_PLAYLIST_MUSIC : "재생목록 보유"
    USER ||--o{ NOTI : "수신/발생"
    
    POST ||--o{ POST_MUSIC : "포함"
    POST ||--o{ COMMENT : "보유"
    POST ||--o{ LIKE : "받음"
    
    MUSIC ||--o{ POST_MUSIC : "참조"
    MUSIC ||--o{ PLAYLIST_MUSIC : "참조"
    MUSIC ||--o{ NOW_PLAYLIST_MUSIC : "참조"

    PLAYLIST ||--o{ PLAYLIST_MUSIC : "구성"

    USER {
        char(36) user_id PK
        varchar(12) nickname
        varchar(255) email
        varchar(255) provider
    }
    POST {
        char(36) post_id PK
        char(36) author_id FK
        int like_count
        int comment_count
    }
    MUSIC {
        char(36) music_id PK
        varchar(1000) title
        varchar(1000) artist_name
    }
```

## API 명세서

### 1. Auth 모듈 (auth.controller.ts)
> 인증 및 권한 관리를 담당합니다.

- 상태 확인 (GET /auth/check):

- 로그아웃 (POST /auth/logout):
  - 설명: JWT 쿠키를 삭제 처리

- Spotify 토큰 교환 (POST /auth/spotify/exchange):

  - Body: [ExchangeTokenDto](#ExchangeTokenDto) (code, verifier)

  - 반환: { spotifyAccessToken: string, spotifyTokenExpiresIn: number }

- Google 토큰 교환 (POST /auth/google/exchange):

  - Body: { code: string, verifier?: string }

  - 반환: { appJwt: string }

### 2. User 모듈 (user.controller.ts)
> 사용자 프로필 및 검색을 담당합니다.

- 내 정보 조회 (GET /user/me):

  - 요청: 인증 필요 (AuthGuard)

  - 반환: [UserDto](#UserDto) (id, nickname, profileImgUrl)

- 사용자 검색 (GET /user/search):

  - Query: q (검색어), limit (기본 10), cursor (페이지네이션)

  - 반환: [SearchUsersResDto](#SearchUsersResDto) (검색된 사용자 목록)

- 특정 사용자 조회 (GET /user/:userId):

  - Param: userId

  - 반환: [GetUserDto](#GetUserDto) (프로필 정보)

- 프로필 수정 (PATCH /user):

  - Body: [UpdateProfileDto](#UpdateProfileDto)

  - 반환: 수정된 사용자 정보

### 3. Post 모듈 (post.controller.ts)
> 게시글 CRUD 및 사용자별 목록 조회를 담당합니다.

- 게시글 생성 (POST /post):

  - 형식: multipart/form-data

  - Body: [CreatePostMultipartDto](#CreatePostMultipartDto) (content, musics JSON 문자열)

  - File: coverImgUrl (게시글 커버 이미지 파일)

- 게시글 상세 조회 (GET /post/:id):

  - Param: id (Post UUID)

  - 반환: [PostResponseDto](#PostResponseDto)

- 게시글 수정 (PATCH /post/:id):

  - Body: [UpdatePostRequestDto](#UpdatePostRequestDto) (content)

- 게시글 삭제 (DELETE /post/:id):

- 특정 유저의 게시글 조회 (GET /post/user/:userId):

  - Query: limit, cursor

  - 반환: [FindByUserDto](#FindByUserDto)

### 4. Comment 모듈 (comment.controller.ts)
> 게시글의 댓글을 관리합니다.

- 댓글 생성 (POST /comment):

  - Body: [CreateCommentDto](#CreateCommentDto)

- 댓글 목록 조회 (GET /comment):

  - Query: [GetCommentsReqDto](#GetCommentsReqDto) (postId)

  - 반환: [GetCommentsResDto](#GetCommentsResDto)

- 댓글 수정 (PATCH /comment/:commentId):

  - Body: [UpdateCommentDto](#UpdateCommentDto) (content)

- 댓글 삭제 (DELETE /comment/:commentId):

### 5. Follow 모듈 (follow.controller.ts)
> 사용자 간 팔로우 및 목록 조회를 관리합니다.

- 팔로우 추가 (POST /follow):

  - Body: [CreateFollowDto](#CreateFollowDto) (followingId)

- 팔로우 취소 (DELETE /follow):

  -  Body: [DeleteFollowDto](#DeleteFollowDto) (followingId)

- 팔로잉 목록 조회 (GET /follow/following/:userId):

  -  Query: limit, cursor

  -  반환: [GetUserFollowDto](#getuserfollowdto)

- 팔로워 목록 조회 (GET /follow/follower/:userId):

  - Query: limit, cursor

  - 반환: [GetUserFollowDto](#getuserfollowdto)

### 6. Like 모듈 (like.controller.ts)
> 게시글 좋아요를 관리합니다.

- 좋아요 추가 (POST /like):

  - Body: [CreateLikeDto](#createlikedto) (postId)

- 좋아요 취소 (DELETE /like/:postId):

  - Param: postId

- 좋아요 누른 유저 목록 (GET /like/:postId/users):

  - 반환: [LikedUserDto](#likeduserdto)[]

### 7. Playlist 모듈 (playlist.controller.ts)
> 개인 플레이리스트 CRUD 및 음악 관리를 담당합니다.

- 전체 목록 조회 (GET /playlist):

  - 반환: [GetAllPlaylistsResDto](#getallplaylistsresdto)

- 플레이리스트 생성 (POST /playlist):

  - Body: [CreatePlaylistReqDto](#createplaylistreqdto) (title)

  - 반환: [PlaylistResDto](#playlistresdto)

- 상세 조회 (GET /playlist/:id):

  - 반환: [GetPlaylistDetailResDto](#getplaylistdetailresdto)

- 제목 수정 (PATCH /playlist/:id):

  - Body: [UpdateTitlePlaylitReqDto](#updatetitleplaylitreqdto) (title)

- 플레이리스트 삭제 (DELETE /playlist/:id):

- 음악 추가 (POST /playlist/:id/music):

  - Body: [AddMusicsToPlaylistReqDto](#Addmusicstoplaylistreqdto) (musics)

- 음악 순서 변경 (PUT /playlist/:id/music):

  - Body: [UpdateMusicsOrderOfPlaylistReqDto](#updatemusicsorderofplaylistreqdto) (musicIds)

8. 기타 서비스 모듈
### Feed (feed.controller.ts):

- 메인 피드 조회 (GET /feed): limit, cursor를 통한 피드 목록 반환 [FeedResponseDto](#feedresponsedto)

### NowPlaylist (now-playlist.controller.ts):

- 재생 목록 저장 (PUT /nowPlaylist): [UpdateNowPlaylistReqDto](#updateNowplaylistreqdto)

- 재생 목록 조회 (GET /nowPlaylist): [GetNowPlaylistResDto](#getNowplaylistresdto)

### Notification (noti.controller.ts):

- 목록 조회 (GET /noti)
- 읽음 처리 (PATCH /noti/:id)
- 삭제 (DELETE /noti/:id)

### Music (music.controller.ts):

- 음악 등록 (POST /music): [CreateMusicReqDto](#createmusicreqdto)를 받아 생성된 Music 정보 반환

### Privacy (privacy.controller.ts):

- 가입 동의 (POST /privacy/consent)
- 동의 수정 (POST /privacy)
- 최근 동의 조회 (GET /privacy)

### Logs (logs.controller.ts):

- 로그 수집 (POST /logs): [CreateLogsReqDto](#createlogsreqdto) 수집


## DTO

### 1. Auth 모듈
#### ExchangeTokenDto

  - code: string (인증 코드)
  - verifier: string (PKCE verifier)

### 2. User 모듈
#### UserDto

  - id: string (UUID)

  - nickname: string (2~12자)

  - profileImgUrl: string | null

#### GetUserDto
  - id
  - nickname
  - profileImgUrl
  -  bio: string (소개글, 최대 255자)
  - followerCount: number
  - followingCount: number
  - isFollowing: boolean (요청자 기준 팔로우 여부)

#### UpdateProfileDto
  - nickname: string (2~12자)
  - bio: string (최대 255자)
  - SearchUsersResDto (검색 결과)
  - users: SearchUserDto[] (id, nickname, profileImgUrl, isFollowing 포함)
  - hasNext: boolean
  - nextCursor: string (Optional)

### 3. Post 모듈
#### CreatePostMultipartDto

  - content: string (Optional, 최대 2300자)

  - musics: string (JSON 형식의 MusicRequestDto[])

#### PostResponseDto
  - id: string (UUID)
  - author: UserDto
  - coverImgUrl: string
  - musics: MusicResponseDto[]
  - content: string
  - likeCount: number
  - commentCount: number
  - createdAt: string (ISO8601)
  - isEdited: boolean
  - isLiked: boolean

#### FeedResponseDto
  - posts: PostResponseDto[]
  - hasNext: boolean
  - nextCursor: string

#### FindByUserDto
  - posts: PostPreviewDto[] (postId, coverImgUrl, likeCount, commentCount, isMoreThanOneMusic)
  - hasNext: boolean
  - nextCursor: string

### 4. Comment 모듈
#### CreateCommentDto
#### UpdateCommentDto
  - postId: string (UUID, 생성 시 필수)
  - content: string (필수, 최대 2300자)
  - GetCommentsResDto
  - comments: array
  - id: string
  - content: string
  - createdAt: string
  - author: UserDto

### 5. Follow & Like 모듈
#### CreateFollowDto
#### DeleteFollowDto
  - otherUserId: string (대상 사용자 UUID)

#### GetUserFollowDto
  - users: UserWithFollowStatusDto[] (isFollowing 필드 포함)
  - hasNext: boolean
  - nextCursor: string
#### CreateLikeDto
  - postId: string (UUID)
#### LikedUserDto
  - id
  - nickname
  - profileImgUrl (UserDto와 동일 사양)

### 6. Playlist 모듈
#### CreatePlaylistReqDto
#### UpdateTitlePlaylitReqDto
  - title: string (1~20자, 공백만 있는 제목 불가)
#### AddMusicsToPlaylistReqDto
  - musics: MusicRequestDto[]
#### UpdateMusicsOrderOfPlaylistReqDto
  - musicIds: string[] (UUID v7 형식)

#### GetAllPlaylistsResDto
  - playlists: array (id, title, tracksCount, firstAlbumCoverUrl)

#### GetPlaylistDetailResDto

  - id, title, musics (MusicResponseDto[])

### 7. Music 모듈 (공통 데이터 구조)
#### MusicBaseDto
  - trackUri: string (고유 식별자)
  - provider: MusicProvider (ITUNES, YOUTUBE 등)
  - albumCoverUrl: string (URL 형식)
  - title: string
  - artistName: string
  - durationMs: number (0 이상)
#### MusicRequestDto
- MusicBaseDto + id (Optional UUID)
#### MusicResponseDto
- MusicBaseDto + id (Required string)

### 8. 기타 (Log, Noti, Privacy)
#### CreateLogsReqDto
  - events: LogEventDto[] (eventType, source, sessionId, method, path, statusCode, durationMs, targetPostId 등 포함)

#### NotiResponseDto
  - id
  - actor (UserDto)
  - type
  - relatedId
  - relatedType
  - isRead
  - createdAt
  - thumbnailUrl
  - thumbnailShape

#### UpdateConsentListDto
  -  items: ConsentItemDto[] (type: 약관종류, agreed: boolean)
