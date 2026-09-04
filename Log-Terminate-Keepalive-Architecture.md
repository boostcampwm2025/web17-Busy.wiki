## 목적

탭 종료 시점 로그 전송(`flushOnTerminate`)이 왜 `sendBeacon`이 아니라 `fetch keepalive`를
쓰는지, 그리고 그 효과를 왜 로컬에서 직접 검증할 수 없는지 설명한다. `logQueue.ts`를 고치거나
`e2e/log-terminate-keepalive-measurement.spec.ts`를 다시 쓰려는 사람을 위한 문서.

관련 코드:

- `apps/web/src/utils/logQueue.ts`
- `apps/web/e2e/log-terminate-keepalive-measurement.spec.ts`
- `apps/web/e2e/support/log-terminate-proxy-server.mjs`
- `apps/api/src/common/guards/auth.guard.ts`

## 핵심 결론

| 질문 | 결론 |
| --- | --- |
| API 선택 | `sendBeacon` 대신 `fetch keepalive`. `/api/logs`가 `AuthGuard`로 `Authorization: Bearer` 헤더를 요구하는데(쿠키 폴백 없음), `sendBeacon`은 커스텀 헤더를 못 붙인다 |
| 로컬 검증 가능 여부 | 불가 — `page.close()`는 요청 취소를 재현 못 해 항상 성공, `context.close()`는 keepalive 요청까지 함께 끊어 항상 실패 |
| 실제 성공률 | 배포 후 실측 필요 (미해결, `#441` TODO) |

## API 선택: fetch keepalive vs sendBeacon

`/api/logs`는 `AuthGuard`가 `Authorization` 헤더 존재를 필수로 검사하고 쿠키 기반 폴백이
없다. `sendBeacon(url, body)`은 커스텀 헤더를 붙일 수 없는 API라 이 엔드포인트에는 애초에
쓸 수 없다.

`fetch(url, { keepalive: true, headers: {...} })`는 `sendBeacon`과 같은 생존 보장(요청을
시작한 문서가 파괴돼도 브라우저가 전송을 이어간다)을 받으면서 임의 헤더를 붙일 수 있어 이
자리에 채택했다. 두 API 모두 페이지 전체가 공유하는 약 64KB 전역 할당량을 쓴다는 제약은
동일하다.

요구사항 배경과 64KB 처리 방침 등 전체 트레이드오프는 이슈 `#441` 본문에 있다. 이 문서는
그 결정을 다시 설명하지 않고 위치만 가리킨다.

## 메커니즘: keepalive 요청이 왜 살아남는가

브라우저는 진행 중인 `fetch`/XHR 요청을 그 요청을 시작한 **Document**가 소유한다고
본다(WHATWG Fetch 스펙). 탭이 닫히면 Document가 파괴되고, 스펙의 요청 처리 알고리즘은 "이
요청을 시작한 environment settings object(≈ Document)가 폐기됐는가"를 확인해 폐기됐다면
요청을 취소한다.

`keepalive: true` 플래그가 붙은 요청은 이 취소 대상에서 예외로 취급된다 — Document가
사라져도 브라우저가 네트워크 계층에서 전송을 계속 이어간다. `flushOnTerminate`가 응답을
기다리지 않고 fire-and-forget으로 던지는 이유도 여기 있다: 응답이 올 때는 이미 그걸 받을
Document(자바스크립트 실행 컨텍스트)가 없을 수 있다.

## 왜 로컬로 이 효과를 검증할 수 없는가

측정에는 "탭을 실제로 닫았을 때"에 해당하는 신호가 필요한데, Playwright가 제공하는 두 종료
API 모두 이 신호로 못 쓴다.

```mermaid
flowchart TD
  BC["Playwright BrowserContext<br/>(격리된 프로필, Page 여러 개를 담을 수 있음)"]
  BC --> P1["Page 1<br/>(스펙의 browsing context 1개)"]
  BC --> P2["Page 2"]
  P1 --> D1["Document<br/>(keepalive 요청 소유)"]

  PC["page.close()"] -->|"Page 1만 파괴"| P1
  CC["context.close()"] -->|"프로필 전체 파괴<br/>(모든 Page + 내부 세션/네트워크 상태)"| BC
```

- **`page.close()`가 너무 관대하다.** 스펙 레벨의 "Document 폐기"를 실제로 재현하지
  않는다 — pre-`#489` 코드로 스왑해도(`git show 517f9ae:...logQueue.ts`) 동일하게 100%
  성공으로 나와, 이 API 자체가 취소를 흉내 내지 못한다는 걸 확인했다.
- **`context.close()`가 너무 가혹하다.** Playwright의 `BrowserContext`는 스펙의
  "browsing context"와 다른, Playwright 자체 개념(여러 Page를 담는 격리된 프로필)이다.
  `context.close()`는 그 프로필 전체를 찢어서 keepalive가 타는 네트워크 세션까지 함께
  끊어버린다 — CDP 스로틀링이 실제로 걸려 있는 상태에서도(별도로 확인) 0ms/600ms 지연 모두
  항상 실패로 나왔다.
- **`sendBeacon`으로 바꿔도 동일한 패턴이 나왔다** — `page.close()`는 항상 성공,
  `context.close()`는 항상 실패. API 선택이 변수가 아니라 Playwright 종료 API 자체의
  한계라는 뜻이다.
- 남은 방법은 실제 OS 키 입력(`xdotool`)으로 진짜 탭을 닫는 것뿐이었으나, 시도 중 테스트
  환경(WSLg)의 GPU 프로세스가 멈춰 시스템 전체가 정지했다. 더 파고들지 않고 이 방향을
  접었다 — 자세한 경위는 `coverage/local-notes/decisions/decision-log.md`
  `2026-09-04 - #441 keepalive` 항목 참고.

결론적으로 로컬에서는 "keepalive가 있을 때 없을 때보다 나은가"의 근사조차 만들 신뢰할 방법이
없다. `e2e/log-terminate-keepalive-measurement.spec.ts`가 재는 건 `page.close()` 기준
생존율이며, 이건 실제 탭 종료의 하한도 상한도 아니라는 걸 문서와 코드 주석 양쪽에 명시해
둔다.

## 새로 측정하거나 고칠 때

1. `page.close()`/`context.close()` 결과를 "실제 탭 종료 성공률"로 인용하지 않는다 — 둘 다
   근사가 아니라 각자 다른 방향으로 어긋난 극단값이다.
2. 실제 성공률이 필요하면 배포 환경의 서버 수신 로그(`sentOnTerminate` vs 서버 도착 수
   대조)로 확인한다. 로컬 측정 하네스로는 대체할 수 없다.
3. `/api/logs` 도착을 관찰할 때 `page.route`로 가로채지 않는다 — CDP 세션이 `page.close()`로
   끊기면 `continue`를 못 받은 요청이 실제와 무관하게 막힐 수 있다. CDP를 안 거치는 별도
   프로세스(`log-terminate-proxy-server.mjs` 같은)로 관찰한다.
4. CDP 지연 시뮬레이션은 종료 직전에만 건다 — 페이지 로드 중에 걸면 주기 flush(3000ms)가
   `pagehide`보다 먼저 버퍼를 비워 측정을 오염시킨다.

## 관련 이슈

- `#441` 탭 종료 순간 로그 전송 보장 (keepalive fetch)
- `#490` 탭 종료 keepalive 로컬 근사 측정 하네스 추가
