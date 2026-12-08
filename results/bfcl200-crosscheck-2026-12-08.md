# BFCL 200 교차검증 — Qwen4 Splash 실측 추가 (2026-12-08)

공식 BFCL AST 200문항 부분집합으로 로컬 3종(Qwen4 Splash, Gyro-S, Gemma)과 gpt-6.2-astra max를 동일 조건에서 교차검증한 결과.

## 측정 조건

- 평가기: 공식 bfcl-eval **2025.8.6.2**, AST 체커 채점
- 부분집합: AST 200문항, 카테고리별 ID 0–49 고정 (simple 50 / multiple 50 / parallel 50 / parallel_multiple 50)
- 온도 0, 10스레드
- astra: Codex 백엔드를 로컬 프록시(codex_proxy.py)로 연결해 측정
- Qwen4: Splash 벤치 인스턴스 **:8001** + 심 프록시(splash_proxy.py) 경유, 모델 `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` + DFlash2, reasoning effort high
- 생성 1,000문항 소요 약 12분 14초, 채점은 생성 완료 후 `score_subset.py`로 재실행 (생성 중 찍힌 중간 요약 파일은 전 항목 0.0의 미완성본이라 최종 채점으로 대체)

## 비교표 (정확도, %)

| 모델 | simple | multiple | parallel | parallel_multiple | overall |
|---|---:|---:|---:|---:|---:|
| **Qwen4-35B-A3B (Splash)** | 98 | 92 | 86 | 84 | **90.0** |
| Qwen3.8-Flash-Next Gyro-S | 96 | 90 | 84 | 86 | 89.0 |
| Gemma 4 26B | 98 | 96 | 80 | 80 | 88.5 |
| gpt-6.2-astra max | 84 | 76 | 70 | 72 | 75.5 |

정답 수: Qwen4 180/200, Gyro-S 178/200, Gemma 177/200, astra 151/200.

## Qwen4 Splash 오류 분포 (오답 20건)

| error_type | 건수 | 비고 |
|---|---:|---|
| wrong_count | 9 | 호출 개수 부족·과다 (parallel_multiple 5, multiple 2, parallel 2) |
| cannot_find_match | 7 | parallel 4, parallel_multiple 3 — 함수 매칭 실패 |
| decoder_failed | 2 | multiple 1, parallel 1 — 호출 형식을 못 만듦 |
| value_error:others | 1 | multiple — 값 오류 |
| type_error:nested | 1 | simple — 중첩 타입 오류 |

카테고리별 오답: simple 1건, multiple 4건, parallel 7건, parallel_multiple 8건.
Qwen4의 실패는 대부분 병렬 호출 개수·매칭 문제에 몰려 있고, 산문 답변으로 호출 자체를 안 한 경우는 2건에 불과하다.

## astra 실패 양상 (오답 49건)

- 산문 답변으로 호출 자체를 안 한 decoder_failed 5건
- parallel에서 호출 개수 부족(wrong_count)이 최대 부류
- 선택 파라미터에 임의 값을 채우는 value_error 다수

## 해석

- **Qwen4 Splash가 90.0%로 4자 중 1위**, 로컬 모델 중 처음 이 부분집합에서 90%대에 도달했다. Gyro-S(89.0%), Gemma(88.5%)와는 1.0–1.5%p 차로 근소하게 앞서고, astra(75.5%)와는 14.5%p 차이 난다.
- **홀드아웃 공인 벤치에서도 로컬이 앞선다.** BFCL은 사전 학습 데이터와 겹치지 않는 공개 벤치이고, 동일 AST 200문항·동일 채점기로 측정한 결과 로컬 3종이 모두 astra를 13.0–14.5%p 앞섰다. 격차는 simple(로컬 96–98% vs astra 84%)보다 parallel·parallel_multiple(로컬 80–86% vs astra 70–72%)에서 더 크다.
- astra의 격차는 능력 부족이라기보다 실패 양상의 문제다. 호출을 아예 안 하거나 개수를 틀리거나, 정해진 선택지 대신 임의 값을 채우는 식의 "호출 규격" 실패가 대부분이다. 반면 Qwen4는 호출 자체는 대부분 만들고, 병렬 호출의 개수·매칭에서 틀리는 쪽에 가깝다.

## 원본 파일

- 맥미니 `~/agent-work/bfcl/result/qwen4-35b-a3b-FC/BFCL_v3_*_result.json`
- 맥미니 `~/agent-work/bfcl/score/qwen4-35b-a3b-FC/BFCL_v3_*_score.json`, `score_summary_qwen4-35b-a3b-FC.json`
- 생성 로그: 맥미니 `~/agent-work/bfcl/qwen4-gen2.log`
