# 검색 파이프라인 Playwright 실측 결과

## 개요

검색 파이프라인의 요청 제어 효과를 Playwright 기반 브라우저 측정으로 확인했다.

이 문서는 fake timer 기반 단위 테스트가 아니라 실제 브라우저 입력 시간과 Playwright 네트워크 이벤트를 사용한 측정 결과를 정리한다.

## 측정 조건

| 항목 | 내용 |
| --- | --- |
| 측정 도구 | Playwright |
| 측정 대상 | SearchDrawer의 iTunes 검색 흐름 |
| 반복 횟수 | 50 sessions per mode |
| 입력 방식 | 80~250ms 간격의 실제 브라우저 입력 |
| 측정 윈도우 | 3000ms |
| 버킷 간격 | 200ms |
| Mock 응답 지연 | 900ms |
| 검색 API | controlled mock iTunes endpoint |
| 실제 iTunes API | 호출 제한 때문에 반복 측정에서 제외 |

Apple은 iTunes Search API 호출을 분당 약 20회로 제한한다고 문서화하고 있다. 따라서 대량 반복 측정은 실제 API가 아니라 controlled mock endpoint로 수행했다.

## 비교 기준

| Mode | 설명 |
| --- | --- |
| baseline | 300ms debounce timer를 0ms로 만들고 `AbortController.abort()`를 no-op 처리 |
| current | 현재 production 검색 훅 동작 사용 |

baseline은 과거 커밋으로 되돌리는 방식이 아니라 debounce와 abort 두 제어 메커니즘만 끈다. 나머지 검색 UI와 hook 흐름은 현재 production 코드와 동일하게 유지한다.

## 요약 결과

| Mode | median requests | p90 requests | avg requests | avg max in-flight | max in-flight >= 2 ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| baseline | 6 | 8 | 5.1 | 4.22 | 0.88 |
| current | 1 | 2 | 1.28 | 1.02 | 0.02 |

## 해석

- 평균 요청 수 `5.1 -> 1.28`, 약 74.9% 감소
- p90 요청 수 `8 -> 2`, 75% 감소
- 동시 in-flight 요청 2개 이상 발생 세션 비율 `0.88 -> 0.02`, 약 97.73% 감소
- debounce와 AbortController가 빠른 연속 입력 상황에서 요청 폭증과 stale response 위험 구간을 줄인다는 것을 브라우저 측정으로 확인

## 누적 API 요청 수

```mermaid
xychart-beta
  title "Cumulative API Requests During Search Sessions"
  x-axis "time(ms)" [0, 200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000, 2200, 2400, 2600, 2800, 3000]
  y-axis "avg requests" 0 --> 6
  line "baseline" [0, 0, 1.08, 1.82, 2.7, 3.4, 4.06, 4.58, 4.92, 5.08, 5.1, 5.1, 5.1, 5.1, 5.1, 5.1]
  line "current" [0, 0, 0, 0.16, 0.28, 0.46, 0.62, 0.72, 0.86, 1.08, 1.2, 1.28, 1.28, 1.28, 1.28, 1.28]
```

## In-Flight 요청 수

```mermaid
xychart-beta
  title "Average In-Flight Requests During Search Sessions"
  x-axis "time(ms)" [0, 200, 400, 600, 800, 1000, 1200, 1400, 1600, 1800, 2000, 2200, 2400, 2600, 2800, 3000]
  y-axis "avg in-flight requests" 0 --> 4
  line "baseline" [0, 0, 1.08, 1.82, 2.7, 3.4, 3.62, 3.16, 2.62, 1.94, 1.36, 0.72, 0.32, 0.08, 0, 0]
  line "current" [0, 0, 0, 0.16, 0.28, 0.46, 0.62, 0.64, 0.6, 0.72, 0.68, 0.58, 0.48, 0.34, 0.14, 0.02]
```

## 계산 방식

- time-series 차트는 fixed-window average를 사용
- 모든 시점 버킷에서 전체 세션을 같은 분모로 포함
- 종료된 세션은 누적 요청 수에서는 최종 요청 수를 유지
- 종료된 세션은 모든 요청이 settle된 뒤 in-flight 요청 수 0으로 반영
- `avg max in-flight`는 세션별 최대값의 평균
- in-flight 차트의 피크는 시점별 평균의 피크
- 따라서 `avg max in-flight`와 in-flight 차트 피크는 다를 수 있음

## 산출물

측정 실행 후 아래 로컬 산출물이 생성된다.

- `raw-baseline.json`
- `raw-current.json`
- `summary.csv`
- `summary.json`
- `report.md`
- `cumulative-api-requests.png`
- `in-flight-requests.png`

## 주의

- 이 결과는 실제 iTunes API 성능 측정이 아니다.
- 외부 API 호출 제한을 피하기 위해 controlled mock endpoint를 사용했다.
- 실제 iTunes API는 소규모 sanity check 대상으로만 분리한다.

