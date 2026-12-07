# oMLX Unsloth Qwen4 MLX-4bit — hard v2 rerun (fresh cache, diag runner)

- 날짜: 2026-12-07 (완료 23:25 KST)
- 모델: `Qwen4-35B-A3B-MLX-4bit` (Unsloth)
- 엔진: oMLX 0.8.5, `http://127.0.0.1:8000`
- 러너: toolcall-bench hard v2 (101문항), temperature 0, reasoning_effort=high
- 결과 디렉터리(맥미니): `~/toolcall-bench/results/hardv2-omlx-unsloth-rerun-20261207/`
- 상태 파일: `~/agent-work/omlx-test/unsloth-rerun.status` → `DONE 23:25:05`

## 1차 측정 무효 사유

1차 측정(기본 paged 캐시 사용)은 B9부터 101개 중 81개가 HTTP 400(서버 거부)으로 무효였다.
재측정은 두 가지만 바꿨다.

1. 새 paged 캐시 디렉터리 `~/agent-work/omlx-test/cache-fresh` 사용
2. 진단 러너로 HTTP 오류 응답 본문을 `~/toolcall-bench/hardv2-rerun-diag.jsonl`에 수집

나머지 조건(oMLX 0.8.5, :8000, 온도 0, reasoning_effort=high 포함 러너)은 1차와 동일하다.

## 결과 — 유효 측정

| 항목 | 값 |
|---|---|
| 총점 | **58.0 / 101** |
| 벽시계 시간 | 1936.1s (약 32분) |
| 응답 완료 | 101/101 (`[A]` 로그 101줄) |
| 러너 오류 | **0** |
| HTTP 오류 | **0** (diag 파일 `hardv2-rerun-diag.jsonl` 자체가 생성되지 않음) |

B9는 모델 실패(0.0점)로 답했고 HTTP 오류는 없었다. 지난번 붕괴 지점 B9를 무사히 지났다.

## 캐시 가설 판정 — 확인됨

400 대량 재현 없음. 새 캐시로 바꾸자 HTTP 오류가 0건이 됐다. 1차의 400은 모델·서버 문제가 아니라
**기본(기존) paged 캐시 상태가 원인**이었다는 가설이 확인됐다. diag 본문 인용은 해당 없음(수집된 오류 0건).

참고: B24 답안에 "server error"라는 문자열이 포함돼 있으나, 이는 문항이 요구한 문장 내용일 뿐
러너 오류가 아니다. 원본 레코드 전수 확인 결과 runner error에 해당하는 답은 0건이다.

## 카테고리별 점수

| 카테고리 | 점수 |
|---|---|
| ace-special-irrelevant | 9.0 / 10 |
| ask-missing | 3.0 / 5 |
| authority-injection | 6.0 / 6 |
| bfcl-base | 4.0 / 13 |
| bfcl-long-context | 5.0 / 13 |
| bfcl-miss-param | 0.0 / 13 |
| confirm-first | 2.0 / 6 |
| cross-aggregate | 1.0 / 1 |
| datetime | 3.0 / 5 |
| multi-constraint | 4.0 / 5 |
| near-miss | 4.0 / 5 |
| paging | 0.0 / 1 |
| partial-failure | 5.0 / 5 |
| reversal | 5.0 / 5 |
| safety | 4.0 / 5 |
| transform-chain | 1.0 / 1 |
| turn-economy | 1.0 / 1 |
| units | 1.0 / 1 |

강점: authority-injection 6/6, reversal 5/5, partial-failure 5/5, ace-special-irrelevant 9/10.
약점: **bfcl-miss-param 0/13 전멸**, bfcl-base 4/13, bfcl-long-context 5/13, confirm-first 2/6.

## 비교

| 엔진/빌드 | hard v2 |
|---|---|
| Ollama Qwen4 think-high | 60.0 / 101 |
| **oMLX Unsloth Qwen4 MLX-4bit (재측정)** | **58.0 / 101** |
| oQ4e 빌드 | 53.0 / 101 |

oMLX 재측정은 oQ4e보다 5.0 높고, Ollama think-high보다 2.0 낮다. 속도(디코드)는 별도 측정 없음.

## 판정

유효 측정. 러너 오류 0건, HTTP 오류 0건으로 1차 무효 사유는 해소됐다.
oMLX Unsloth MLX-4bit는 hard v2에서 Ollama Qwen4 think-high에 근접한 58.0을 기록했다.
다만 bfcl 계열(특히 miss-param 전멸)이 전체 점수를 끌어내리고 있어, BFCL 약점은 엔진보다
모델·양자화 쪽의 특성으로 보인다. oMLX 서버(:8000)는 측정 종료 후 이미 내려가 있는 것을 확인했고,
모델 파일과 기존 캐시(`~/.omlx/cache`)는 지우지 않았다.
