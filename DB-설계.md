## 1. ERD 다이어그램 

<img width="948" height="1056" alt="image" src="https://github.com/user-attachments/assets/f6395b2d-69c8-4357-8983-c493cbbe0483" />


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

### notification

| 속성 이름 | 타입 | 기타 |
| --- | --- | --- |
| notification_id | UUID | PK |
| receiver_id | UUID | FK |
| actor_id | UUID | FK |
| type | ENUM |  |
| related_id | UUID | type에 따라서 알림과 관련된 대상(게시글, 댓글, 싱크룸 등의 id) |
| is_read | BOOLEAN | 기본값 false |
| created_at | DATETIME |  |

## sync 관련 테이블

### sync_room

| 컬럼 | 타입 | 제약/설명 |
| --- | --- | --- |
| room_id | UUID | PK |
| code | VARCHAR(8) | UNIQUE (입장 코드), NOT NULL |
| title | VARCHAR(100) | NOT NULL |
| host_id | UUID | FK(user) |
| created_at | DATETIME |  |

### sync_room_member

PK: (room_id, user_id)

| 컬럼 | 타입 | 제약/설명 |
| --- | --- | --- |
| room_id | UUID | FK(room) |
| user_id | UUID | FK(user) |
| role | ENUM('host','member') |  |
| joined_at | DATETIME |  |

### sync_chat_message

| 컬럼 | 타입 | 제약/설명 |
| --- | --- | --- |
| message_id | UUID | PK |
| room_id | UUID | FK(room) |
| user_id | UUID | FK(user) |
| content | VARCHAR(2083) | NOT NULL |
| created_at | DATETIME |  |

### sync_room_playlist_music

- 현재 재생 중인 음악은 메모리에 저장

| 컬럼 | 타입 | 제약/설명 |
| --- | --- | --- |
| sync_room_playlist_music_id | UUID | PK |
| room_id | UUID | FK(room) |
| music_id | UUID | FK(music) |
| order_index | INT | NOT NULL |