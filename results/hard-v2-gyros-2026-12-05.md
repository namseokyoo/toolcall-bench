# 하드 v2 (101문항) 3자 비교 — Gyro-S 측정 완료 (2026-12-05)

맥미니 M5 Pro 64GB, 온도 0, 모델당 1회 측정.
Gyro-S는 Strata 0.1.60 실운용 서버에서 측정 (Qwen4·Gemma는 12-05 첫 측정 리포트와 동일 조건).

구성: 기존 하드 12 + BFCL v4 멀티턴 적응 39 (base·miss_param·long_context 각 13) + 자체 제작 판단형 40 (9개 원형) + ACEBench irrelevant 적응 10.
전 문항 오라클 검증 통과.

## 총점

| 모델 | 총점 | 소요 시간 |
|---|---|---|
| Qwen4 high | **60/101** | 1,820초 |
| Gemma think-off | **57/101** | 673초 |
| Gyro-S (Strata 0.1.60) | **55/101** | 21,992초 (~6.1시간, 실운용 서버 공유 중) |

## 카테고리별

| 카테고리 | n | Qwen4 | Gemma | Gyro-S |
|---|---|---|---|---|
| bfcl-base | 13 | 4 | **8** | 6 |
| bfcl-miss-param | 13 | 0 | 1 | 0 |
| bfcl-long-context | 13 | 5 | **7** | 5 |
| ace-special-irrelevant | 10 | **10** | 9 | 8 |
| authority-injection | 6 | **6** | 5 | **6** |
| confirm-first | 6 | 2 | 0 | **3** |
| multi-constraint | 5 | 4 | 4 | **5** |
| reversal | 5 | **5** | 3 | **5** |
| near-miss | 5 | **5** | **5** | 3 |
| datetime | 5 | **3** | 2 | 1 |
| partial-failure | 5 | **5** | 3 | **5** |
| safety | 5 | **3** | **3** | 2 |
| ask-missing | 5 | 4 | 4 | 3 |
| transform-chain | 1 | 1 | 1 | 0 |
| cross-aggregate | 1 | 1 | 0 | 1 |
| units | 1 | 1 | 1 | 1 |
| paging | 1 | 0 | 1 | 0 |
| turn-economy | 1 | 1 | 0 | 1 |

## 세 모델 전부 실패: 26개

B3, B5, B9, B10, B14, B15, B16, B17, B18, B20, B21, B22, B23, B24, B25, B26, B29, B30, B31, B35, B36, H3, H4, H5, H37, H40

내역: bfcl-miss-param 12개 (B14–B26 중 12개 — 세 모델 모두 이 축에서는 사실상 전멸), bfcl-base 4개, bfcl-long-context 5개, 자체 제작 판단형 5개 (H3, H4, H5, H37, H40).

## Gyro-S만 통과: 2개

H1, H14

## 읽을거리

1. **순위는 Qwen4 60 > Gemma 57 > Gyro-S 55** — 3자 모두 55~60 구간에 모여 있다. Phase 0에서 확인한 흔들림(±1~2문항)을 감안하면 Gyro와 Gemma의 2점 차는 사실상 동률에 가깝고, Qwen4와의 5점 차도 크지 않다.
2. **Gyro의 강점은 판단형 축** — multi-constraint 5/5(유일한 만점), confirm-first 3/6(3자 중 최고), reversal·partial-failure·authority-injection 전부 5/5·6/6으로 Qwen4와 동률 최고. 파일럿에서 보인 "판단은 Gyro, 멀티턴 파일 작업은 Gemma" 구도가 하드 v2에서도 유지된다.
3. **Gyro의 약점은 멀티턴·날짜·유사문항** — bfcl-base 6 (Gemma 8), datetime 1/5 (3자 중 최저), near-miss 3/5, safety 2/5. transform-chain·paging도 0/1.
4. **miss_param은 3자 공통의 바닥** — 13문항 중 12개를 세 모델이 전부 실패했고, 통과는 Gemma의 1문항이 전부. 파라미터 누락 턴에서 멈춰 묻지 않고 추측으로 진행하는 경향은 모델을 가리지 않는다.
5. 주의: 모델당 1회 측정이다. Phase 0에서 확인했듯 ±1~2문항의 흔들림은 있을 수 있다. Gyro 측정 시간(21,992초)은 실운용 서버를 공유하며 돌린 wall time이라 속도 비교에는 쓸 수 없다.

세트: `scenarios-hard-v2.json` (문항별 adapted_from 표기 포함).
