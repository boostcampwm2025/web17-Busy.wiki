대상 코드:

- `apps/web/src/hooks/search/useItunesSearch.ts`
- `apps/web/src/hooks/search/useUserSearch.ts`
- `apps/web/src/hooks/search/useSearchDrawer.ts`
- `apps/web/src/hooks/useDebouncedValue.ts`

---

## 1. 배경: 검색 UI에서 발생하는 문제 정의

검색 입력은 “키 입력 이벤트”가 매우 잦고, 외부 API 호출( iTunes / 유저 검색 / YouTube )은 네트워크 지연이 존재한다. 이 조합에서 다음 문제가 발생한다.

### 1) 요청 폭증(Request Storm)

사용자가 `a → ab → abc` 처럼 빠르게 입력하면 **키 입력마다 API를 호출**하게 된다.

- 불필요한 트래픽 증가
- 외부 API rate limit 위험 증가
- FE 스레드/렌더링 부하 증가
- 실제로는 사용자가 최종 입력을 완료하기 전에 “중간 입력”에 대한 결과가 대부분 의미가 없음

### 2) 레이스 컨디션(Race Condition) / “늦게 온 응답이 최신 결과를 덮어씀”

네트워크 응답은 **요청 순서대로 오지 않는다.**

- `abc` 요청이 먼저 끝나고, `ab` 요청이 늦게 끝나면
    
    UI가 `ab` 결과로 **되돌아가는** 문제가 생긴다.
    
- 사용자 입장에서는 “검색 결과가 튀는 현상”으로 체감

### 3) 불필요한 로딩 깜빡임(UX Flicker)

입력마다 즉시 요청하면 `loading → success → loading → success`가 짧은 간격으로 반복될 수 있다.

- UI가 불안정해 보이고, 결과가 안정적으로 정착하지 않음

---

## 2. 선택: Debounce + AbortController 조합을 쓴 이유

### A) Debounce: “최종 입력”에만 요청을 보내기

**Debounce**는 입력이 일정 시간 동안 멈출 때까지 요청을 지연시킨다.

- 중간 입력 값에 대한 호출을 줄인다.
- 사용자가 타이핑을 멈춘 순간의 “의미 있는 query”에만 요청한다.
- rate limit/비용/부하 감소

적용 코드:

- `useDebouncedValue(value, delayMs)`
- `useItunesSearch`, `useUserSearch`에서 `useDebouncedValue(query, debounceMs)` 사용

### B) AbortController: “이전 요청을 취소”해서 레이스를 제거

**AbortController**는 이전 fetch 요청을 즉시 취소한다.

- 최신 query가 들어오면 이전 요청은 의미가 없으니 취소하는 게 맞다.
- 레이스 컨디션(늦은 응답이 최신 UI를 덮어씀)을 원천적으로 차단한다.
- 네트워크/브라우저 리소스 절약

적용 코드:

- `useItunesSearch`에서 `abortRef.current?.abort()`로 이전 요청 취소
- `searchItunesSongs({ signal })`로 fetch에 Abort signal 전달

> “Debounce만 써도 되는 거 아닌가?”
> 
> 
> Debounce는 요청 수를 줄여주지만, **이미 나간 요청의 ‘늦게 도착하는 응답’ 문제**는 해결하지 못한다.
> 
> 따라서 **Debounce(요청 수 감소) + Abort(레이스 방지)** 조합이 가장 안정적이다.
> 

---

## 3. 구현 상세: 각 훅이 맡는 책임

## 3.1 `useDebouncedValue.ts` — 입력 이벤트를 안정화

```tsx
useEffect(() => {
  const timer = window.setTimeout(() => setDebounced(value), delayMs);
  return () => window.clearTimeout(timer);
}, [value, delayMs]);

```

- `value`가 바뀔 때마다 타이머를 새로 예약
- 타이머가 끝날 때만 `debounced` 갱신
- effect cleanup에서 이전 타이머 해제 → “마지막 입력만 반영”

결과:

- 검색 API 호출은 `debounced` 값 변화에만 반응하게 됨

---

## 3.2 `useItunesSearch.ts` — Debounce + AbortController로 외부 API 안정화

### 1) 검색 조건 가드(불필요한 요청 차단)

```tsx
if (!enabled || trimmedQuery.length === 0 || trimmedQuery.length < minQueryLength) {
  setStatus('idle');
  setResults([]);
  setErrorMessage(null);
  return;
}

```

- Drawer가 닫혔거나(enabled=false) 검색어가 너무 짧으면 호출하지 않음
- UX: “검색어 입력 중” 상태에서 무의미한 로딩/요청 방지

### 2) 이전 요청 취소

```tsx
abortRef.current?.abort();
abortRef.current = null;

```

- 새 query가 들어오면 직전 요청을 즉시 취소
- 레이스 컨디션 제거

### 3) 새로운 AbortController 생성 + signal 전달

```tsx
const controller = new AbortController();
abortRef.current = controller;

const data = await searchItunesSongs({ ..., signal: controller.signal });

```

### 4) “컴포넌트 언마운트/비활성화” 안전 처리(alive flag)

```tsx
let alive = true;
...
if (!alive) return;
...
return () => {
  alive = false;
  controller.abort();
};

```

- abort 되었거나 unmount된 뒤에 setState가 실행되는 상황 방지
- React warning 및 메모리 누수 가능성 감소

### 5) AbortError는 에러 UI로 처리하지 않음

```tsx
if (err?.name === 'AbortError') return;

```

- 취소는 “정상 흐름”이므로 error 상태로 만들지 않는다
- 검색 결과가 자연스럽게 유지됨

---

## 3.3 `useUserSearch.ts` — debounce + infinite scroll 조합 최적화

- 동일하게 `useDebouncedValue`로 요청 빈도 제어
- `minQueryLength` 미만이면 `canFetch=false`로 무한스크롤 fetch 자체를 막음
- `useInfiniteScroll`의 `resetKey`를 `trimmedQuery`로 둬서
    
    검색어가 바뀌면 리스트/커서가 초기화됨
    

> 유저 검색은 iTunes처럼 abort를 직접 쓰지 않지만,
> 
> 
> 무한 스크롤 구조에서는 “resetKey 기반 초기화 + fetchFn 가드(canFetch)”로 요청 범위를 통제한다.
> 
> (필요하면 user search에도 AbortController를 붙일 수 있지만, 현재 구조에서도 폭증/중복 문제는 상당히 줄어듦)
> 

---

## 4. 기대 효과(정량/정성)

### 성능/비용

- 요청 수 감소: (입력 길이 × 타이핑 속도) 만큼 발생하던 호출이 “최종 입력” 중심으로 축소
- 외부 API rate-limit 위험 감소
- 네트워크/CPU 사용량 감소

### UX

- 결과 튐 현상 감소(Abort로 레이스 차단)
- 로딩 깜빡임 완화(debounce로 안정화)
- 검색 결과가 “입력 완료 후” 더 예측 가능한 타이밍에 노출

---

## 5. 설계 선택의 근거 요약(왜 이 조합인가?)

- **Debounce**: “불필요한 요청”을 원천적으로 줄인다 (입력 이벤트 특성상 필수)
- **AbortController**: “불필요한 응답”이 UI를 덮는 레이스를 제거한다 (네트워크 특성상 필수)
- 둘을 결합하면 검색 경험이 **빠르면서도 안정적**이 된다.

