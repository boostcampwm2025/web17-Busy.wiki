## 개요

검색 파이프라인의 요청 제어 효과를 Playwright 기반 브라우저 측정으로 확인했다.

이 문서는 fake timer 기반 단위 테스트가 아니라 실제 브라우저 입력 시간과 Playwright 네트워크 이벤트를 사용한 측정 결과를 정리한다.

## 측정 조건

| 항목 | 내용 |
| --- | --- |
| 측정 도구 | Playwright |
| 측정 대상 | SearchDrawer의 iTunes 검색 흐름 |
| 반복 횟수 | 12 sessions per mode |
| 입력 방식 | 80~250ms 간격의 실제 브라우저 입력 |
| 검색 API | controlled mock iTunes endpoint |
| 실제 iTunes API | 호출 제한 때문에 반복 측정에서 제외 |

Apple은 iTunes Search API 호출을 분당 약 20회로 제한한다고 문서화하고 있다. 따라서 대량 반복 측정은 실제 API가 아니라 controlled mock endpoint로 수행했다.

## 비교 기준

| Mode | 설명 |
| --- | --- |
| baseline | 300ms debounce timer를 0ms로 만들고 `AbortController.abort()`를 no-op 처리 |
| current | 현재 production 검색 훅 동작 사용 |

## 요약 결과

| Mode | median requests | p90 requests | avg requests | avg max in-flight | max in-flight >= 2 ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| baseline | 4 | 8 | 4.92 | 4.08 | 0.83 |
| current | 1 | 2 | 1.25 | 1.08 | 0.08 |

## 누적 API 요청 수

```mermaid
xychart-beta
  title "Cumulative API Requests During Search Sessions"
  x-axis "time(ms)" [0, 200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000]
  y-axis "avg requests" 0 --> 5
  line "baseline" [0, 0, 1.25, 1.92, 2.75, 3.33, 3.92, 4.42, 4.75, 4.92, 4.92]
  line "current" [0, 0, 0, 0.17, 0.33, 0.5, 0.75, 0.75, 0.83, 1.08, 1.25]
```

## In-Flight 요청 수

```mermaid
xychart-beta
  title "Average In-Flight Requests During Search Sessions"
  x-axis "time(ms)" [0, 200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000]
  y-axis "avg in-flight requests" 0 --> 4
  line "baseline" [0, 0, 1.25, 1.92, 2.75, 3.33, 3.5, 2.83, 2.33, 1.83, 1.33]
  line "current" [0, 0, 0, 0.17, 0.33, 0.5, 0.75, 0.67, 0.5, 0.67, 0.67]
```

## 해석

- 현재 검색 파이프라인은 빠른 입력 중 요청 수를 baseline 대비 낮게 유지한다.
- 동시 in-flight 요청이 2개 이상 발생한 세션 비율이 baseline `0.83`에서 current `0.08`로 감소했다.
- 이는 debounce와 AbortController가 요청 폭증과 stale response 위험 구간을 줄인다는 것을 브라우저 측정으로 확인한 결과다.

## 주의

- 이 결과는 실제 iTunes API 성능 측정이 아니다.
- 외부 API 호출 제한을 피하기 위해 controlled mock endpoint를 사용했다.
- 실제 iTunes API는 소규모 sanity check 대상으로만 사용한다.
