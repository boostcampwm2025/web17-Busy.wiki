## 목적

- **알림 서버 상태의 source of truth를 TanStack Query cache로 단일화**
- `useNotiStore` 기반 수동 fetch/cache/rollback 제거
- Header, Sidebar, Drawer, Mobile Overlay가 동일한 알림 cache를 읽도록 정리
- 루트 client effect에서 polling observer 1개 유지

## 기존 구조와 변경 후 구조 비교

### 기존 구조

```mermaid
flowchart TD
    RootLayout["app/layout.tsx"] --> NotiPollingGate["NotiPollingGate"]
    NotiPollingGate --> UseNotiPolling["useNotiPolling"]
    UseNotiPolling --> NotiStore["useNotiStore"]

    Header["Header"] --> NotiStore
    Sidebar["Sidebar"] --> NotiStore
    NotiDrawerContent["NotiDrawerContent"] --> NotiStore

    NotiStore --> Fetch["updateNotis()"]
    Fetch --> ApiGet["GET /noti"]

    NotiDrawerContent --> StoreActions["readNoti / readAllNotis / deleteAllNotis"]
    StoreActions --> ApiMutation["PATCH/DELETE /noti"]
    StoreActions --> NotiStore

    NotiStore --> LocalCache["notis<br/>unreadCount<br/>status<br/>errorMessage"]
```

#### 기존 구조의 문제

- 알림 서버 상태를 Zustand store가 직접 cache
- fetch status, unread count, rollback, polling 책임이 store에 집중
- TanStack Query cache와 분리된 별도 서버 상태 저장소 존재
- polling hook과 gate가 얇은 wrapper 형태로 분리
- drawer가 닫혀 있어도 `NotiDrawerContent` mount 가능

```mermaid
flowchart LR
    Server["Server /noti"] --> Store["useNotiStore"]
    Store --> Header["Header badge"]
    Store --> Sidebar["Sidebar badge"]
    Store --> Drawer["NotiDrawerContent"]

    Store -. 직접 관리 .-> State["notis<br/>unreadCount<br/>status<br/>errorMessage<br/>rollback"]
```

### 변경 후 구조

```mermaid
flowchart TD
    RootLayout["app/layout.tsx"] --> QueryProvider["QueryProvider"]
    QueryProvider --> RootClientEffects["RootClientEffects"]

    RootClientEffects --> NotificationObserver["useNotificationsQuery<br/>refetchIntervalMs: 5000"]
    NotificationObserver --> QueryCache["queryKeys.notifications.all"]
    QueryCache --> ApiGet["GET /noti"]

    Header["Header"] --> HeaderQuery["useNotificationsQuery"]
    Sidebar["Sidebar"] --> SidebarQuery["useNotificationsQuery"]
    NotiDrawerContent["NotiDrawerContent"] --> DrawerQuery["useNotificationsQuery"]
    NotiDrawerContent --> Mutations["useNotificationMutations"]

    HeaderQuery --> QueryCache
    SidebarQuery --> QueryCache
    DrawerQuery --> QueryCache
    Mutations --> QueryCache
    Mutations --> ApiMutation["PATCH/DELETE /noti"]

    Sidebar --> IsOpen{"isNotificationOpen"}
    IsOpen -->|"true"| NotiDrawerContent
    IsOpen -->|"false"| NoMount["Drawer content not mounted"]
```

#### 변경 후 구조의 특징

- 알림 서버 상태의 source of truth를 TanStack Query cache로 단일화
- unread count는 query data에서 파생
- optimistic update, rollback, invalidation은 mutation hook에서 처리
- polling observer는 `RootClientEffects`에서 유지
- `NotiPollingGate`, `useNotiPolling`, `useNotiStore` 제거
- drawer가 열릴 때만 `NotiDrawerContent` mount

```mermaid
flowchart LR
    Server["Server /noti"] --> QueryCache["TanStack Query Cache<br/>queryKeys.notifications.all"]

    QueryCache --> Header["Header badge"]
    QueryCache --> Sidebar["Sidebar badge"]
    QueryCache --> Drawer["NotiDrawerContent"]

    OverlayStore["useNotiOverlayStore"] --> Overlay["MobileNotiOverlay<br/>open/close only"]
```

### 책임 비교

| **책임** | **기존 구조** | **변경 후 구조** |
| --- | --- | --- |
| **알림 목록 저장** | `useNotiStore.notis` | `queryKeys.notifications.all` |
| **unread count** | `useNotiStore.unreadCount` | query data에서 파생 |
| **알림 조회** | `useNotiStore.updateNotis()` | `useNotificationsQuery()` |
| **polling** | `NotiPollingGate` → `useNotiPolling` → store action | `RootClientEffects` → `useNotificationsQuery(refetchIntervalMs)` |
| **단건 읽음** | store action 내부 처리 | `useNotificationMutations` |
| **전체 읽음** | store action 내부 처리 | `useNotificationMutations` |
| **전체 삭제** | store action 내부 처리 | `useNotificationMutations` |
| **rollback** | Zustand 이전 상태 복구 | Query cache snapshot 복구 |
| **모바일 overlay open/close** | `useNotiOverlayStore` | `useNotiOverlayStore` 유지 |
| **drawer mount** | 닫혀도 content mount 가능 | open 상태에서만 content mount |

### 구조 변화 요약

```mermaid
flowchart LR
    Before["Before<br/>Zustand server-state cache"] --> After["After<br/>TanStack Query cache"]

    Before --> B1["useNotiStore"]
    Before --> B2["useNotiPolling"]
    Before --> B3["NotiPollingGate"]

    After --> A1["useNotificationsQuery"]
    After --> A2["useNotificationMutations"]
    After --> A3["RootClientEffects"]

    B1 -. 제거 .-> A1
    B2 -. 통합 .-> A3
    B3 -. 통합 .-> A3
```

## 전체 구조

```mermaid
flowchart TD
    RootLayout["app/layout.tsx"] --> QueryProvider["QueryProvider"]

    QueryProvider --> RootClientEffects["RootClientEffects"]
    QueryProvider --> Header["Header"]
    QueryProvider --> Sidebar["Sidebar"]
    QueryProvider --> MobileNotiOverlay["MobileNotiOverlay"]

    RootClientEffects --> NotificationsQuery["useNotificationsQuery<br/>refetchIntervalMs: 5000"]
    Header --> NotificationsQueryBadge["useNotificationsQuery<br/>unreadCount"]
    Sidebar --> NotificationsQueryBadge
    MobileNotiOverlay --> NotiDrawerContent["NotiDrawerContent"]
    Sidebar --> NotiDrawerContent

    NotiDrawerContent --> NotificationsQueryDrawer["useNotificationsQuery<br/>notifications/status/error"]
    NotiDrawerContent --> NotificationMutations["useNotificationMutations"]

    NotificationsQuery --> QueryCache["queryKeys.notifications.all"]
    NotificationsQueryBadge --> QueryCache
    NotificationsQueryDrawer --> QueryCache
    NotificationMutations --> QueryCache

    QueryCache --> NotiApi["/noti API"]
```

## Query Key

**`queryKeys.notifications.all`**

```mermaid
flowchart LR
    Key["queryKeys.notifications.all"] --> Cache["Notification Query Cache"]
    Cache --> Data["NotiResponseDto[]"]
```

> 알림 목록, unread count, drawer 표시 데이터는 모두 이 query key의 cache를 기준으로 파생합니다.
> 

## 조회 명세

### Hook

`useNotificationsQuery({ refetchIntervalMs?: number })`

### 역할

- 로그인 상태일 때 알림 목록 조회
- `NotiResponseDto[]`를 query cache에 저장
- unread count 파생
- drawer 표시용 fetch status 파생
- 선택적으로 polling interval 설정

```mermaid
flowchart TD
    Hook["useNotificationsQuery"] --> Auth["useAuthStore"]
    Auth --> Enabled{"isAuthenticated && !isAuthLoading"}

    Enabled -->|"false"| NoLogin["status: no-login<br/>query disabled"]
    Enabled -->|"true"| Fetch["fetchNotis()"]

    Fetch --> Api["GET /noti"]
    Api --> Cache["queryKeys.notifications.all"]
    Cache --> Derived["notifications<br/>unreadCount<br/>status<br/>errorMessage"]
```

### 반환값

| **값** | **설명** |
| --- | --- |
| **`notifications`** | 알림 목록. query data가 없으면 빈 배열 |
| **`unreadCount`** | `notifications`에서 `isRead === false`인 항목 수 |
| **`status`** | `no-login`, `loading`, `success`, `error` |
| **`errorMessage`** | 알림 조회 실패 메시지 |
| **`query result`** | TanStack Query의 기본 query result |

## Mutation 명세

### Hook

`useNotificationMutations()`

### 제공 기능

| **기능** | **API** | **cache 처리** |
| --- | --- | --- |
| **단건 읽음** | `PATCH /noti/:id` | 해당 알림 `isRead: true`로 optimistic update |
| **전체 읽음** | `PATCH /noti` | 모든 알림 `isRead: true`로 optimistic update |
| **전체 삭제** | `DELETE /noti` | 알림 cache를 빈 배열로 optimistic update |

## Optimistic Update 흐름

```mermaid
sequenceDiagram
    participant UI as NotiDrawerContent
    participant Mutation as useNotificationMutations
    participant Cache as Query Cache
    participant API as /noti API

    UI->>Mutation: readNoti / readAllNotis / deleteAllNotis
    Mutation->>Cache: cancelQueries
    Mutation->>Cache: previousNotifications snapshot
    Mutation->>Cache: optimistic setQueryData
    Mutation->>API: mutation request

    alt success
        API-->>Mutation: success
        Mutation->>Cache: invalidateQueries
    else error
        API-->>Mutation: error
        Mutation->>Cache: rollback previousNotifications
        Mutation->>Cache: invalidateQueries
    end
```

## 화면별 책임

| **화면/컴포넌트** | **책임** | **서버 상태 보유 여부** |
| --- | --- | --- |
| **`RootClientEffects`** | 알림 polling observer 유지 | 없음 |
| **`Header`** | 모바일 알림 badge 표시 | 없음 |
| **`Sidebar`** | 데스크탑 알림 badge 표시, 알림 drawer mount 제어 | 없음 |
| **`NotiDrawerContent`** | 알림 목록 표시, 읽음/삭제 mutation 실행 | 없음 |
| **`MobileNotiOverlay`** | 모바일 overlay open/close UI | 없음 |
| **`useNotiOverlayStore`** | 모바일 overlay UI 상태만 관리 | 서버 상태 아님 |

## Root Client Effects

기존에는 알림 polling을 위해 별도 `NotiPollingGate`와 `useNotiPolling` wrapper가 존재했습니다. 변경 후에는 루트 client side-effect를 `RootClientEffects`로 통합합니다.

```tsx
export default function RootClientEffects() {
  useNotificationsQuery({ refetchIntervalMs: NOTI_POLLING_INTERVAL_MS });

  return (
    <>
      <PwaRegister />
      <SpotifyTokenFromHash />
      <AuthBootstrap />
      <PrivacyConsentGate />
    </>
  );
}
```

```mermaid
flowchart TD
    RootClientEffects["RootClientEffects"] --> NotificationPolling["Notification polling observer"]
    RootClientEffects --> PwaRegister["PwaRegister"]
    RootClientEffects --> SpotifyTokenFromHash["SpotifyTokenFromHash"]
    RootClientEffects --> AuthBootstrap["AuthBootstrap"]
    RootClientEffects --> PrivacyConsentGate["PrivacyConsentGate"]

    NotificationPolling --> QueryCache["queryKeys.notifications.all"]
```

### `RootClientEffects`에 포함한 것

| **항목** | **이유** |
| --- | --- |
| **`PwaRegister`** | service worker 등록 side-effect |
| **`SpotifyTokenFromHash`** | URL hash 기반 token 저장 side-effect |
| **`AuthBootstrap`** | auth query 결과를 auth store에 반영 |
| **`PrivacyConsentGate`** | 개인정보 동의 필요 시 modal open |
| **`notification polling`** | 알림 query observer 유지 |

### `RootClientEffects`에 포함하지 않은 것

| **항목** | **이유** |
| --- | --- |
| **`PwaInstallBanner`** | 실제 UI를 렌더링 |
| **`AuthLoginQueryHandler`** | Suspense fallback과 query/hash 처리 흐름 유지 |
| **`ModalContainer`** | modal UI 렌더링 |
| **`ToastProvider`** | provider 및 toast UI |
| **`MobileNotiOverlay`** | 모바일 알림 overlay UI |

## Drawer Mount 정책

알림 drawer가 닫혀 있을 때 `NotiDrawerContent`를 mount하지 않습니다.

```tsx
{isNotificationOpen && <NotiDrawerContent onNavigate={handleCloseDrawer} />}
```

```mermaid
flowchart TD
    Sidebar["Sidebar"] --> IsOpen{"isNotificationOpen"}

    IsOpen -->|"false"| NoMount["NotiDrawerContent not mounted"]
    IsOpen -->|"true"| Mount["NotiDrawerContent mounted"]

    Mount --> Query["useNotificationsQuery"]
    Mount --> Mutation["useNotificationMutations"]
```

### 기대 효과

- 닫힌 drawer에서 불필요한 알림 목록 map/sort 계산 방지
- 닫힌 drawer에서 mutation hook 생성 방지
- 알림 목록 UI 책임을 drawer open 상태에 맞게 제한

## Source of Truth

```mermaid
flowchart LR
    Server["Server /noti"] --> QueryCache["TanStack Query Cache<br/>queryKeys.notifications.all"]

    QueryCache --> Header["Header badge"]
    QueryCache --> Sidebar["Sidebar badge"]
    QueryCache --> Drawer["NotiDrawerContent"]

    OverlayStore["useNotiOverlayStore"] --> MobileOverlay["MobileNotiOverlay open/close"]
```

### 원칙

- 알림 목록은 Query cache에서만 관리
- unread count는 Query data에서 파생
- Zustand에는 알림 서버 상태를 저장하지 않음
- Zustand는 overlay open/close 같은 UI 상태만 관리

## 제거된 구조

```mermaid
flowchart TD
    RemovedStore["useNotiStore 제거"]
    RemovedPollingHook["useNotiPolling 제거"]
    RemovedGate["NotiPollingGate 제거"]

    RemovedStore --> Reason1["서버 상태 직접 cache 제거"]
    RemovedPollingHook --> Reason2["얇은 wrapper 제거"]
    RemovedGate --> Reason3["RootClientEffects로 통합"]
```

### 제거 파일

| **파일** | **제거 이유** |
| --- | --- |
| **`useNotiStore.ts`** | 알림 서버 상태를 Zustand에서 관리하지 않도록 제거 |
| **`useNotiPolling.ts`** | `useNotificationsQuery`만 감싸는 얇은 wrapper 제거 |
| **`NotiPollingGate.tsx`** | 루트 side-effect를 `RootClientEffects`로 통합 |

## 변경 후 데이터 흐름

```mermaid
sequenceDiagram
    participant Root as RootClientEffects
    participant Header as Header/Sidebar
    participant Drawer as NotiDrawerContent
    participant Query as Query Cache
    participant API as /noti API

    Root->>Query: useNotificationsQuery(refetchIntervalMs: 5000)
    Query->>API: GET /noti
    API-->>Query: NotiResponseDto[]

    Header->>Query: unreadCount 구독
    Drawer->>Query: notifications 구독

    Drawer->>Query: optimistic update
    Drawer->>API: read/delete mutation
    API-->>Drawer: success/error
    Drawer->>Query: invalidate or rollback
```

## 검증 기준

- [ ]  `pnpm -C apps/web check-types` 통과 확인
- [ ]  알림 badge unread count 표시 확인
- [ ]  데스크탑 Sidebar 알림 drawer open/close 확인
- [ ]  모바일 Header 알림 overlay open/close 확인
- [ ]  단건 읽음 optimistic update 확인
- [ ]  전체 읽음 optimistic update 확인
- [ ]  전체 삭제 optimistic update 확인
- [ ]  API 실패 시 rollback 확인