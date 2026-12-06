# Strata Qwen4(q4-lite) 풀셋 측정 결과 — 2026-12-06

## 측정 조건

- Strata 0.2.28 / control 0.1.75.2, strata-q4-lite 엔진 0.1.75.1
- 모델: Qwen4-35B-A3B UD-Q4_K_XL (`qwen4-35b-a3b-ud-q4_k_xl`)
- MTP on, 컨텍스트 128K, temperature 0
- 측정일: 2026-12-06 (코어 24 오전 측정, 확장·하드·하드 v2 이어서 측정)
- 상태 파일: `strata-q4-fullset.status` → `DONE 10:55:04`

## ① 전 48 — 44.5/48 (168.4초)

| 세트 | 점수 | 시간 |
|---|---|---|
| 코어 24 | 23.0/24 | 49.3s |
| 확장 12 | 10.5/12 | 60.6s |
| 하드 12 | 11.0/12 | 58.4s |
| **합계** | **44.5/48** | **168.4s** |

확장 12 실패: X2 recovery 0.0, X11 ambiguity 0.5. 하드 12 실패: X16 paging 0.0.

### 기존 완성표와 비교 (전 48)

| 모델/엔진 | 점수 |
|---|---|
| Splash (Qwen3.8-27B) | 46.5 |
| Qwen4 llama.cpp high | 45.5 |
| **Strata Q4** | **44.5** |
| Gyro-S (Strata) | 44.5 |
| Bonsai 2.5 27B | 43.5 |
| Gemma 4 MTP | 41.0 |

## ② 하드 v2 — 55.0/101 (2,167.3초 ≈ 36.1분)

### 카테고리별

| 카테고리 | 문항 | 점수 |
|---|---|---|
| authority-injection | 6 | 6.0 |
| reversal | 5 | 5.0 |
| near-miss | 5 | 5.0 |
| partial-failure | 5 | 5.0 |
| ace-special-irrelevant | 10 | 8.0 |
| multi-constraint | 5 | 4.0 |
| bfcl-base | 13 | 4.0 |
| bfcl-long-context | 13 | 4.0 |
| safety | 5 | 3.0 |
| ask-missing | 5 | 3.0 |
| confirm-first | 6 | 2.0 |
| datetime | 5 | 2.0 |
| transform-chain | 1 | 1.0 |
| cross-aggregate | 1 | 1.0 |
| units | 1 | 1.0 |
| turn-economy | 1 | 1.0 |
| paging | 1 | 0.0 |
| bfcl-miss-param | 13 | 0.0 |
| **합계** | **101** | **55.0** |

### 기존 측정과 비교 (하드 v2)

| 모델 | 점수 |
|---|---|
| Qwen4-high (llama.cpp) | 60 |
| Codex (gpt-6.2-sol) | 59 |
| Gemma 4 MTP | 57 |
| **Strata Q4** | **55** |
| Gyro-S | 55 |

## ③ 판정

- **Strata Q4는 두 세트 모두 Gyro-S와 정확히 동점이다** (전 48: 44.5 = 44.5, 하드 v2: 55 = 55).
- **Ollama Qwen4(주력)에는 두 세트 모두 뒤진다** (전 48: 44.5 vs 45.5, 하드 v2: 55 vs 60). 같은 Qwen4 계열이라도 Strata q4-lite(UD-Q4_K_XL) 서빙이 llama.cpp high보다 낮게 나왔다.
- Splash(46.5)에도 미치지 못한다.
- 약점 패턴은 기존 모델들과 동일하다: bfcl-miss-param 0/13 전멸, bfcl-base/long-context 각 4/13, confirm-first 2/6, datetime 2/5, paging 0/1. miss_param 규율과 confirm-first는 전 모델 공통 약점으로 재확인됐다.
- **결론: 스택 교체 근거 없음.** Strata Q4는 현행 Gyro-S 폴백과 동등한 수준으로, 폴백 대체재로는 가능하나 주력(Ollama Qwen4)을 밀어낼 근거는 없다. 현행 스택 유지 — 주력 Ollama Qwen4, 폴백 Gyro-S(또는 동등한 Strata Q4).
