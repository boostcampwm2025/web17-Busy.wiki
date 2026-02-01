## 1) 배경(문제 상황)

### 문제 1. 내 댓글만 즉시 보이고, 다른 유저 댓글은 새로고침해야 반영됨

컨텐츠 상세 모달에서 댓글을 작성하면 **내 댓글은 Optimistic UI로 즉시 렌더링**되지만,

동시에 다른 사용자가 댓글을 달아도 **현재 모달에는 자동 반영되지 않음**.

- 사용자는 “같은 글을 보고 있는데 댓글이 왜 안 뜨지?”라는 혼란을 느낄 수 있음
- 특히 Sync Room이나 협업 기능이 포함된 서비스 방향과 UX가 충돌

### 문제 2. 댓글 리스트가 stale(오래된 상태)로 남아있음

상세 모달을 열어둔 상태에서 서버 상태가 바뀌면(다른 유저 댓글 추가/삭제/수정)

**모달 내부의 댓글 리스트가 지속적으로 최신화되지 않는 구조**였음.

---

## 2) 해결 목표

- 상세 모달이 열려 있는 동안 **서버의 최신 댓글 상태를 주기적으로 반영**
- 내 댓글 작성은 **즉시 반영(Optimistic UI)** 하되,
    - 서버의 실제 저장 결과와 정합성이 맞도록 **후속 동기화(refetch)** 수행
- 네트워크/성능 비용을 과도하게 올리지 않으면서도, UX를 안정적으로 개선

---

## 3) 왜 Polling을 선택했나?

### 선택지 비교

### A. WebSocket(실시간 push)

- 장점: 실시간 동기화 품질 최고
- 단점: 서버/인프라/재연결/상태 복구 등 구현 비용 큼
    
    (특히 알림/피드/댓글 등 다수 도메인까지 확장 시 설계 난이도 급상승)
    

### B. Polling(주기적 GET)

- 장점: 구현이 단순하고 안정적, 서버 구조 변경이 최소
- 단점: 실시간성은 WebSocket 대비 낮음, 폴링 주기 관리 필요

> **현재 단계에서는 Polling이 MVP 요구사항 대비 비용/효과가 가장 좋다고 판단**했고,
> 

향후 Phase에서 WebSocket(또는 SSE)로 확장 가능하도록 구조를 유지했다.

---

## 4) 구현 설계

## 4.1 “Optimistic UI + Polling” 결합 전략

### 1) 댓글 작성은 Optimistic UI로 즉시 반영

- 사용자가 댓글을 입력하고 전송하면,
    - 서버 응답을 기다리지 않고 UI 리스트에 즉시 추가

### 2) 서버 응답 성공 시 “정합성 보정”

- 서버가 발급한 실제 `commentId`를 받아서
    - optimistic 임시 id(`tmp-...`)를 실제 id로 교체
- 그 후 `refetchComments()`로 서버 상태를 다시 가져와
    - 동시 댓글(다른 사용자 댓글)까지 반영

### 3) 상세 모달이 열려있는 동안 Polling으로 최신화

- 모달 `enabled=true` 동안만 폴링 실행
- 유저가 댓글 입력 중이거나 전송 중이면 폴링 skip
    
    → 입력 경험 방해 및 flicker 감소
    

---

## 4.2 폴링 주기 최적화(탭 비활성 시 polling 완화)

문제:

- 브라우저 탭이 백그라운드일 때도 동일 주기로 폴링하면 리소스 낭비

해결:

- `document.visibilityState === 'hidden'`인 경우 폴링 주기를 늘림
    - 기본 `pollMs=5000` → 숨김 상태에서는 최대 30초 수준으로 완화

---

## 5) 코드 구조 및 주요 로직

### 5.1 모달-레벨: `PostCardDetailModal.tsx`

- 상세 모달은 `usePostReactions()` 훅을 통해
    - `comments`, `commentsLoading`, `submitComment`, `refetchComments` 등을 사용한다.

```tsx
const reactions = usePostReactions({
  enabled: Boolean(enabled && postId),
  postId: postId ?? '',
  initialIsLiked,
  initialLikeCount,
});

```

---

### 5.2 댓글 동기화 훅: `usePostReactions.ts`

### A) 최초 댓글 로드

- 모달이 열릴 때 1회 `getComments(postId)` 수행

### B) 폴링 로직(모달 열린 동안만)

- `enabled`일 때만 setTimeout 기반 스케줄링 실행
- 입력 중/전송 중이면 poll skip
- 온라인 상태가 아닐 경우도 poll skip

```tsx
// 댓글 폴링 (모달 열린 동안만)
useEffect(() => {
  if (!enabled) {
    clearTimer();
    return;
  }

  const schedule = () => {
    clearTimer();
    const effective = getEffectivePollMs(pollMs);

    timerRef.current = window.setTimeout(() => {
      // 입력 중/전송 중이면 skip
      if (commentText.trim().length > 0 || isSubmittingComment) {
        schedule();
        return;
      }

      if (!onlineRef.current) {
        schedule();
        return;
      }

      void refetchComments().finally(schedule);
    }, effective);
  };

  ...
  schedule();
  return () => { clearTimer(); ... };
}, [...]);

```

### C) Optimistic + 정합성 보정

1. 임시 댓글을 즉시 추가
2. 서버 성공 시 id 교체
3. refetch로 다른 사용자 댓글까지 반영

```tsx
// optimistic
setComments((prev) => [...prev, optimistic]);

try {
  const res = await createComment({ postId, content });
  setComments((prev) => prev.map((c) => (c.id === tmpId ? { ...c, id: res.id } : c)));
  await refetchComments();
} catch {
  // rollback
  setComments((prev) => prev.filter((c) => c.id !== tmpId));
}

```

### D) 중복 방지 merge 전략(임시 댓글 유지)

폴링으로 서버 댓글을 받아오면, 임시 댓글이 사라질 수 있음 → merge로 방지

- 서버 결과에 없는 `tmp-*` 댓글은 유지
- 서버에서 동일 id를 받으면 임시 댓글 제거

```tsx
const mergeComments = (server, local) => {
  const tmp = local.filter((c) => isTmp(c.id));
  const serverIds = new Set(server.map((c) => c.id));
  const remainingTmp = tmp.filter((c) => !serverIds.has(c.id));
  return [...server, ...remainingTmp];
};

```

---

## 6) 결과(개선 효과)

- 상세 모달을 닫지 않아도 **다른 사용자가 작성한 댓글이 주기적으로 반영**
- 댓글 작성은 즉시 보이면서도, 서버 상태와 정합성을 유지
- 탭 비활성/입력 중에는 폴링 빈도를 줄여 **불필요한 트래픽과 UX 방해를 최소화**

---

## 7) 한계 및 추후 개선

- Polling은 실시간 push가 아니므로 “즉시”가 아니라 “수 초 내 반영”
- 대규모 트래픽/동시 접속이 증가하면 비용이 증가할 수 있음

추후 고도화 옵션:

- WebSocket/SSE 기반 실시간 댓글 push
- “댓글 버전/ETag” 기반 delta fetch로 트래픽 절감
- 댓글 이벤트만 별도 채널로 분리