# Post Components Architecture

## 목적

이 문서는 `components/post`가 어떤 계층으로 나뉘어 있고, 새 화면을 추가하거나 기존 것을 고칠 때
어디에 무엇을 둬야 하는지 설명한다.

관련 코드:

- `apps/web/src/components/post/`
- `apps/web/src/hooks/post/`
- `apps/web/ARCHITECTURE.md`

## 핵심 결론

`components/post`엔 진입점 컴포넌트가 셋 있다. 각각 상태를 조립만 하는 **컴포지션 루트**고,
실제 로직은 훅에, 실제 마크업은 `partials/`에 있다.

| 진입점 | 책임 | 소유하는 핵심 훅 |
| --- | --- | --- |
| `PostCard.tsx` | 피드 카드 한 장 | `usePostLikeMutation` |
| `PostCardDetailModal/` | 상세 모달(데스크탑 풀모달 + 모바일 바텀시트) | `usePostReactions`, `usePostEditing` |
| `ContentWriteModal/` | 새 게시글 작성 모달 | `useContentWrite` |

동시에 그려지지 않는 레이아웃(데스크탑 vs 모바일)은 같은 파일에 두지 않는다. 여러 곳에서 반복되는
시각 패턴(이미지 blur-배경+contain vs cover, 재생/이동 버튼 오버레이)은 컴포넌트로 분리한다.
여러 필드를 묶어 다루는 상태(수정 폼, 스와이프 제스처, 곡 선택)는 전용 훅으로 뽑아 컴포넌트가
그 훅의 반환 타입 하나만 받게 한다.

## 폴더 구조

```
components/post/
  PostCard.tsx
  partials/
    PostActions.tsx
    PostContentPreview.tsx
    PostHeader/
      PostHeader.tsx
      PostOwnerMenu.tsx        수정·삭제 드롭다운
    PostMedia/
      PostMedia.tsx            조립
      PostMediaOverlay.tsx     재생/좌우 이동 버튼
      PostMediaInfoBox.tsx     곡 정보 / 전체재생 뱃지
      SlideImage.tsx           modal(blur+contain) / card(cover) 패턴
      post-media-styles.ts

  PostCardDetailModal/
    PostCardDetailModal.tsx    컴포지션 루트. 훅 조립 + 레이아웃 3개 선택
    partials/
      PostDetailDesktopModal.tsx
      PostDetailMobileSheet.tsx
      PostContentEditor.tsx
      PostDetailActions.tsx
      PostDetailBody.tsx
      PostDetailCommentComposer.tsx
      LikedUsersOverlay.tsx

  ContentWriteModal/
    ContentWriteModal.tsx      컴포지션 루트
    partials/
      ContentWriteHeader.tsx
      ContentWriteFooter.tsx
      PostContentField.tsx
      CoverImgUploader.tsx
      SelectedMusicList.tsx
      MusicSearch/
        MusicSearch.tsx        조립
        MusicSearchInput.tsx
        MusicSearchResults.tsx
        PlaylistRecommendSection.tsx
        PlaylistSectionInner.tsx

hooks/post/
  usePostReactions.ts          좋아요/댓글. PostReactions 타입 export
  use-post-editing.ts          본문 인라인 수정. PostEditing 타입 export
  use-post-detail-mobile-redirect.ts
  usePostMedia.ts              어떤 슬라이드가 활성인지
  use-post-media-swipe.ts      스와이프 제스처(터치 좌표·타이머)
  useContentWrite.ts           작성 폼 조립
  use-post-music-selection.ts  곡 추가·제거·순서
  use-post-cover-image.ts      커버 파일 선택 + blob URL 수명
  use-post-mutations.ts        생성·수정·삭제
  use-post-like-mutation.ts
```

## 변경 전 구조: 상세 모달이 레이아웃 둘 + 수정 폼을 다 들고 있었다

```mermaid
flowchart TD
  PostCardDetailModal["PostCardDetailModal.tsx (311줄)"]
  PostCardDetailModal --> Mobile["모바일 바텀시트 JSX"]
  PostCardDetailModal --> Desktop["데스크탑 풀모달 JSX"]
  PostCardDetailModal --> Edit["수정 폼 JSX + isEditing/editedContent state"]
  PostCardDetailModal --> Redirect["모바일 전환 감지 effect"]
  PostCardDetailModal --> Reactions[usePostReactions]
  PostCardDetailModal --> Detail[usePostDetail]

  Mobile -.같이 그려지지 않음.- Desktop
```

`Mobile`과 `Desktop`은 `lg:hidden` / `hidden lg:flex`로 항상 배타적으로 그려지는데도 한 파일에
나란히 있었다. 수정 폼 상태(`isEditing`, `editedContent`, `isSaving`)도 같은 파일 안에서 관리됐다.

## 변경 후 구조: 컴포지션 루트 + 레이아웃 분리 + 훅 반환 타입 그대로 전달

```mermaid
flowchart TD
  Root["PostCardDetailModal.tsx (127줄)<br/>훅 조립만"]

  Root --> Reactions["usePostReactions() → PostReactions"]
  Root --> Editing["usePostEditing() → PostEditing"]
  Root --> Swipe["useSwipeToDismiss() → swipe"]
  Root --> Redirect[usePostDetailMobileRedirect]

  Root -->|"post, reactions, swipe"| MobileSheet[PostDetailMobileSheet]
  Root -->|"post, reactions, editing"| DesktopModal[PostDetailDesktopModal]

  DesktopModal --> ContentEditor[PostContentEditor]
  DesktopModal --> Actions[PostDetailActions]
  DesktopModal --> Media[PostMedia]

  MobileSheet -.같이 그려지지 않음.- DesktopModal
```

`PostReactions`/`PostEditing`은 각 훅의 반환 타입을 그대로 export한 것이다. 컴포넌트는 이 타입을
받아 필요한 필드를 그 자리에서 구조분해한다 — `currentMusicId`/`isLiked`처럼 낱개 prop을 나열하지
않는다.

```ts
// usePostReactions.ts
export type PostReactions = {
  isAuthenticated: boolean;
  isLiked: boolean;
  likeCount: number;
  toggleLike: () => void;
  comments: CommentItem[];
  // ...
};
```

## 왜 낱개 prop이 아니라 훅 반환 타입을 통째로 넘기는가

기준은 **소유자가 있는 그룹인가**다.

- `reactions`/`editing`/`swipe`는 훅이 만들어서 반환하는 객체를 그대로 전달한다. 필드가 늘어도
  훅 하나만 고치면 되고, 호출부는 그 훅을 다시 부르지 않고 부모가 이미 받아온 값을 재사용한다.
- 반대로 `currentMusicId`/`isPlayingGlobal`/`onPlay`/`onPlayAll`처럼 부모가 여러 소스(player
  store, 콜백)에서 끌어모아 새로 만드는 값은 묶지 않는다. 묶으면 렌더마다 새 객체 리터럴이 생겨
  이 저장소가 여러 곳에서 쓰는 `memo`와 충돌하고, 그 그룹을 누가 책임지는지도 불명확해진다.

플레이리스트 쪽 `Header`가 `usePlaylistDetailQuery`를 직접 구독하는 것도 같은 원칙이다 —
prop으로 12개를 내려받는 대신, 필요한 훅을 스스로 부른다.

## `'use client'` 경계

`'use client'`는 컴포넌트가 훅을 쓰는지가 아니라 **서버 컴포넌트가 그 모듈을 직접 import하는지**로
결정한다. 아래는 이 앱에서 서버 컴포넌트가 실제로 client 모듈을 import하는 지점 전부다.

```mermaid
flowchart LR
  Layout["app/layout.tsx (server)"] --> ModalContainer
  Layout --> QueryProvider
  Layout --> RootClientEffects
  Home["app/(home)/page.tsx (server)"] --> FeedView
  PostPage["app/post/[id]/page.tsx (server)"] --> FeedView
  ProfilePage["app/profile/[id]/page.tsx (server)"] --> ProfileView
  ProfilePosts["app/profile/[id]/posts/page.tsx (server)"] --> ProfilePostsFeed

  ModalContainer -.mount 시.-> ContentWriteModal
  ModalContainer -.mount 시.-> PostCardDetailModal
  FeedView --> FeedList --> PostCard
  ProfilePostsFeed --> PostCard
```

`ModalContainer`/`FeedList`(→ `FeedView`)/`ProfilePostsFeed` 셋이 이미 `'use client'` 경계다.
`components/post` 아래 모든 파일은 이 셋을 거쳐야만 렌더되므로, 그 밑에서 지시어를 다시 붙일
필요가 없다 — 이미 클라이언트 그래프 안이다.

이 폴더 안에 `'use client'`가 있는 파일은 지금 0개다. 훅을 쓰는 파일(`PostCard`, `PostCardDetailModal`,
`ContentWriteModal`, `MusicSearch`, `PostHeader`, `PostMedia`, `PostDetailCommentComposer`)도 마찬가지다
— 경계가 아니라 경계 **아래**이기 때문이다.

새 진입점(서버 컴포넌트가 새로 import하는 지점)을 추가할 때만 그 파일에 `'use client'`를 붙인다.
`next build`가 이 판단의 실제 심판이다 — 서버 컴포넌트가 훅 쓰는 모듈을 정적 생성에 끌어들이려
하면 빌드가 실패한다.

## 새 화면을 추가할 때

1. 마크업이 한 화면 안에서 동시에 그려지지 않는 두 상태로 나뉘면(반응형 레이아웃, 로딩/에러/성공
   같은 상호배타 상태) 처음부터 별도 컴포넌트로 쪼갠다.
2. 여러 필드를 묶어 다루는 상태가 생기면 전용 훅으로 뽑고 반환 타입을 export한다. 그 타입을
   그대로 자식에 넘긴다 — 필드를 하나씩 나열하지 않는다.
3. 부모가 여러 소스에서 새로 조립하는 값(콜백 + 외부 store 구독)은 묶지 않는다. 소유자가 없는
   그룹은 렌더마다 재생성되고 책임 소재가 불명확하다.
4. 컴포지션 루트에는 조립 로직만 남긴다. 마크업·스타일 문자열이 루트에 있으면 잘못 나뉜 것이다.
5. `'use client'`는 서버 컴포넌트가 새로 import하는 지점에만 붙인다. 이미 클라이언트 트리 안이면
   붙이지 않는다.
