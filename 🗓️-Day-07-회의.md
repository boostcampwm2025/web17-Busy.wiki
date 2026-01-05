**2025.12.17**

**[10:00 - 20:00]**

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

⭐ **요약**

- GrooveSync 서비스의 핵심 기능(피드/게시/좋아요·댓글/보관함/알림/Sync 협업)을 지원하기 위한 **MySQL ERD 초안 설계**를 확정했다.
- 데이터베이스 테이블 설계 방향에 대해 다음 항목을 중심으로 논의했다.
    - **테이블 분리 기준:** 다대다 관계는 조인 테이블로 분리하여 정규화(예: post–music, playlist–music).
    - **PK 기준:** 주요 엔티티는 UUID 기반 PK 채택, 관계 테이블은 복합 PK로 중복 방지.
    - **메모리 vs DB 저장 범위:** “현재 재생 중인 음악/상태”는 메모리(인메모리/캐시) 중심으로 관리하되, 협업 플레이리스트 구성 자체는 DB 테이블로 관리.
    - **타입/길이 기준:** URI 및 URL 저장을 고려해 VARCHAR 길이를 상한 기준으로 선언(예: 2083).
- 도메인별 테이블 구성 및 책임을 다음과 같이 정리했다.
    - **사용자/소셜 그래프:** `user`, `follow`(복합 PK: following_user_id + followed_user_id, created_at 포함)
    - **게시물/상호작용:** `post`(카운트/타임스탬프/soft delete 포함), `post_music`(다곡+order_index), `like`(복합 PK), `comment`
    - **음악 메타데이터:** `music`(provider/track_uri/album_cover_url/title/artist_name/duration_ms)
    - **보관함/플레이리스트:** `playlist`, `playlist_music`(order_index로 순서 관리)
    - **알림:** `notification`(receiver/actor/type/related_id/is_read/created_at)
    - **Sync(실시간 협업):** `sync_room`(code UNIQUE), `sync_room_member`(복합 PK + role/joined_at), `sync_chat_message`, `sync_room_playlist_music`

✅ **작업 항목**

- **스키마 확정 작업**
    - `ENUM` 값 구체화: `user.provider`, `music.provider`, `notification.type`, `sync_room_member.role`
    - 인덱스/제약 확정:
        - 순서 조회 최적화: `(playlist_id, order_index)`, `(room_id, order_index)`
        - 댓글 조회 최적화: `(post_id, created_at)`
- **데이터 정합성 정책**
    - `like/comment`는 소스 테이블로 유지하고, `post.like_count/comment_count`는 캐시 컬럼으로 운용(업데이트 전략 합의 필요)
- **UUID 저장 방식 검토**
    - 로컬 검증: `CHAR(36)`
    - 성능 최적화 필요 시: `BINARY(16)` 전환 검토
- **Sync 상태 저장 정책**
    - “현재 재생 상태”는 메모리 관리 원칙 유지(테이블은 협업 플레이리스트 구성용)
- **후속 산출물**
    - 확정 ERD를 기반으로 DDL 작성 및 로컬 MySQL에서 테이블 생성/검증 진행

🧩 **VIBR 핵심 도메인 ERD**

<img width="948" height="1056" alt="image" src="https://github.com/user-attachments/assets/e4d9f8b1-1e48-4bc9-9389-ae7d0543a40d" />

---

