## 1. ERD 다이어그램 

```mermaid
erDiagram
    USER ||--o{ POST : "writes"
    USER ||--o{ COMMENT : "writes"
    USER ||--o{ LIKE : "gives"
    USER ||--o{ FOLLOW : "follows/followed"
    USER ||--o{ PLAYLIST : "owns"
    USER ||--o{ NOW_PLAYLIST_MUSIC : "has"
    USER ||--o{ NOTI : "receives/acts"
    USER ||--o{ CONSENT_HISTORY : "agrees"

    POST ||--o{ POST_MUSIC : "contains"
    POST ||--o{ COMMENT : "has"
    POST ||--o{ LIKE : "received"
    
    MUSIC ||--o{ POST_MUSIC : "included_in"
    MUSIC ||--o{ PLAYLIST_MUSIC : "included_in"
    MUSIC ||--o{ NOW_PLAYLIST_MUSIC : "included_in"

    PLAYLIST ||--o{ PLAYLIST_MUSIC : "contains"

    USER {
        char(36) user_id PK
        varchar(12) nickname
        varchar(255) email
        varchar(2083) profile_img_url
        varchar(255) bio
        varchar(255) provider
        varchar(255) provider_user_id
        varchar(1000) provider_refresh_token
    }

    POST {
        char(36) post_id PK
        char(36) author_id FK
        varchar(2083) cover_img_url
        varchar(2300) content
        int like_count
        int comment_count
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    MUSIC {
        char(36) music_id PK
        varchar(1000) track_uri
        varchar(255) provider
        varchar(2083) album_cover_url
        varchar(1000) title
        varchar(1000) artist_name
        int duration_ms
    }

    POST_MUSIC {
        char(36) post_music_id PK
        char(36) post_id FK
        char(36) music_id FK
        int order_index
    }

    COMMENT {
        char(36) comment_id PK
        char(36) author_id FK
        char(36) post_id FK
        varchar(2300) content
        datetime create_at
        datetime updated_at
        datetime deleted_at
    }

    LIKE {
        char(36) user_id PK, FK
        char(36) post_id PK, FK
        datetime create_at
    }

    FOLLOW {
        char(36) following_user_id PK, FK
        char(36) followed_user_id PK, FK
        datetime create_at
    }

    PLAYLIST {
        char(36) playlist_id PK
        char(36) owner_id FK
        varchar(20) title
    }

    PLAYLIST_MUSIC {
        char(36) playlist_music_id PK
        char(36) playlist_id FK
        char(36) music_id FK
        int order_index
    }

    NOW_PLAYLIST_MUSIC {
        char(36) now_playlist_music_id PK
        char(36) user_id FK
        char(36) music_id FK
        int order_index
    }

    NOTI {
        char(36) noti_id PK
        char(36) receiver_id FK
        char(36) actor_id FK
        varchar(10) type
        char(36) related_id
        bool is_read
        datetime created_at
    }

    CONSENT_HISTORY {
        int id PK
        char(36) userId FK
        enum type
        boolean agreed
        varchar(10) version
        string ipAddress
        datetime createdAt
    }
```

## 2. TABLE 설계 

### user

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| user_id | UUID | PK |
| nickname | VARCHAR(12) | 중복 허용, NOT NULL |
| profile_image_url | VARCHAR(2083) | URL |
| profile_introduction | VARCHAR(256) |  |
| provider | ENUM |  |

### now_playlist_music

- 현재 재생 중인 음악은 메모리에 저장

| 컬럼 | 타입 | 제약/설명 |
| --- | --- | --- |
| now_playlist_music_id | UUID | PK |
| user_id | UUID | FK(user) |
| music_id | UUID | FK(music) |
| order_index | INT | NOT NULL |

### follow

PK: (following_user_id, followed_user_id)

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| following_user_id | UUID | FK |
| followed_user_id | UUID | FK |
| created_at | DATETIME |  |

### post

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| post_id | UUID | PK |
| author_id | UUID | FK(user_id) |
| cover_img_url | VARCHAR(2083) | URL, NOT NULL |
| content | VARCHAR(2300) | 추후 TEXT로 변경 고려, NOT NULL |
| like_count | INT |  |
| comment_count | INT |  |
| created_at | DATETIME |  |
| updated_at | DATETIME |  |
| deleted_at | DATETIME |  |

### post_music

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| post_music_id | UUID | PK |
| post_id | UUID | FK |
| music_id | UUID | FK |
| order_index | INT | NOT NULL |

### like

PK: (user_id, post_id)

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| user_id | UUID | FK |
| post_id | UUID | FK |
| created_at | DATETIME |  |

### comment

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| comment_id | UUID | PK |
| author_id | UUID | FK |
| post_id | UUID | FK |
| content | VARCHAR(2300) | NOT NULL |
| created_at | DATETIME |  |
| updated_at | DATETIME |  |
| deleted_at | DATETIME |  |

### music

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| music_id | UUID | PK |
| track_uri | VARCHAR(2083) | NOT NULL |
| provider | ENUM | NOT NULL |
| album_cover_url | VARCHAR(2083) | NOT NULL |
| title | VARCHAR(1000) | NOT NULL |
| artist_name | VARCHAR(1000) | NOT NULL |
| duration_ms | INT | NOT NULL |

### playlist

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| playlist_id | UUID | PK |
| user_id | UUID | FK |
| title | VARCHAR(20) | NOT NULL |

### playlist_music

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| playlist_music_id | UUID | PK |
| playlist_id | UUID | FK |
| music_id | UUID | FK |
| order_index | INT | NOT NULL |

### noti

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
noti_id | CHAR(36) | PK
receiver_id | CHAR(36) | FK(user), DELETE CASCADE, 알림 수신자
actor_id | CHAR(36) | FK(user), SET NULL, 알림 발생자
type | VARCHAR(10) | NOT NULL, 알림 유형 (ENUM NotiType)
related_id | CHAR(36) | 알림과 연관된 대상의 ID (NULL 허용)
is_read | BOOL | 기본값 false, 읽음 여부
created_at | DATETIME(6) | 알림 발생 시각

