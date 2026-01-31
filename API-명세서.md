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

... 작업중


