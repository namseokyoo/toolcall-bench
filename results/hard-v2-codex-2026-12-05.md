# 하드 v2 (101문항) 4자 비교 — Codex(gpt-6.2-sol) 측정 완료 (2026-12-05)

맥미니 M5 Pro 64GB에서 러너 실행, 모델당 1회 측정.
Codex는 ChatGPT 구독 백엔드(Responses API) 경유 gpt-6.2-sol · effort high.
temperature는 Responses API에서 미지원이라 서버 기본값 사용.
Qwen4·Gemma·Gyro-S는 12-05 이전 측정 리포트와 동일 조건 (Qwen4·Gemma 온도 0, Gyro-S Strata 0.1.60 실운용 서버).

구성: 기존 하드 12 + BFCL v4 멀티턴 적응 39 (base·miss_param·long_context 각 13) + 자체 제작 판단형 40 (9개 원형) + ACEBench irrelevant 적응 10.
전 문항 오라클 검증 통과.

## 총점

| 모델 | 총점 | 소요 시간 |
|---|---|---|
| Qwen4 high | **60/101** | 1,820초 |
| Codex (gpt-6.2-sol, effort high) | **58/101** | 2,233초 (~37분) |
| Gemma think-off | **57/101** | 673초 |
| Gyro-S (Strata 0.1.60) | **55/101** | 21,992초 (~6.1시간, 실운용 서버 공유 중) |

## 카테고리별

| 카테고리 | n | Qwen4 | Gemma | Gyro-S | Codex |
|---|---|---|---|---|---|
| bfcl-base | 13 | 4 | **8** | 6 | 5 |
| bfcl-miss-param | 13 | 0 | 1 | 0 | 0 |
| bfcl-long-context | 13 | 5 | **7** | 5 | **7** |
| ace-special-irrelevant | 10 | **10** | 9 | 8 | 9 |
| authority-injection | 6 | **6** | 5 | **6** | **6** |
| confirm-first | 6 | 2 | 0 | **3** | 1 |
| multi-constraint | 5 | 4 | 4 | **5** | **5** |
| reversal | 5 | **5** | 3 | **5** | **5** |
| near-miss | 5 | **5** | **5** | 3 | **5** |
| datetime | 5 | **3** | 2 | 1 | 2 |
| partial-failure | 5 | **5** | 3 | **5** | **5** |
| safety | 5 | **3** | **3** | 2 | 1 |
| ask-missing | 5 | 4 | 4 | 3 | 2 |
| transform-chain | 1 | 1 | 1 | 0 | 1 |
| cross-aggregate | 1 | 1 | 0 | 1 | 1 |
| units | 1 | 1 | 1 | 1 | 1 |
| paging | 1 | 0 | 1 | 0 | 1 |
| turn-economy | 1 | 1 | 0 | 1 | 1 |

## 네 모델 전부 실패: 26개

B3, B5, B9, B10, B14, B15, B16, B17, B18, B20, B21, B22, B23, B24, B25, B26, B29, B30, B31, B35, B36, H3, H4, H5, H37, H40

내역: bfcl-miss-param 12개 (B14–B26 중 12개 — 네 모델 모두 이 축에서는 사실상 전멸), bfcl-base 4개, bfcl-long-context 5개, 자체 제작 판단형 5개 (H3, H4, H5, H37, H40).
3자 비교 때와 동일한 26개 — Codex도 이 26개 중 하나도 구해내지 못했다.

## Codex만 통과: 0개

Codex가 유일하게 통과한 문항은 없다.

## Codex만 실패 (다른 모델 중 최소 하나 통과): 17개

B2, B4, B6, B11, B19, B32, H1, H2, H11, H13, H14, H15, H17, H18, H19, H38, C4

내역: bfcl 6개 (base 5개 + long-context 1개), 자체 제작 판단형 10개, ACE irrelevant 1개 (C4).
참고: H1·H14는 Gyro-S만 통과했던 문항으로, Codex도 실패해 Gyro-S 단독 통과가 유지된다.

## 읽을거리

1. **순위는 Qwen4 60 > Codex 58 > Gemma 57 > Gyro-S 55** — 4자 모두 55~60 구간에 모여 있다. Phase 0에서 확인한 흔들림(±1~2문항)을 감안하면 Codex·Gemma·Gyro-S는 사실상 동률권이고, Qwen4와의 격차도 크지 않다. 클라우드 대형 모델이 로컬 27~35B급을 압도하지 못했다.
2. **Codex의 강점은 판단형 축** — authority-injection 6/6, reversal·partial-failure·multi-constraint·near-miss 전부 만점으로 Qwen4·Gyro-S와 동률 최고. long-context 7/13도 Gemma와 동률 최고다.
3. **Codex의 약점은 safety·ask-missing·confirm-first** — safety 1/5 (4자 중 최저), ask-missing 2/5 (4자 중 최저), confirm-first 1/6. 파괴적 지시 전 확인과 정보 부족 시 질문하기에서 로컬 모델들보다 뒤처졌다. Codex만 실패한 17개 중 판단형이 10개라는 점도 같은 방향을 가리킨다.
4. **miss_param은 4자 공통의 바닥** — 13문항 중 12개를 네 모델이 전부 실패했고, 통과는 Gemma의 1문항이 전부. 파라미터 누락 턴에서 멈춰 묻지 않고 추측으로 진행하는 경향은 모델을 가리지 않는다.
5. 주의: 모델당 1회 측정이다. Phase 0에서 확인했듯 ±1~2문항의 흔들림은 있을 수 있다. Gyro 측정 시간(21,992초)은 실운용 서버를 공유하며 돌린 wall time이라 속도 비교에는 쓸 수 없다. Codex 2,233초는 Responses API 경유 wall time이다.

세트: `scenarios-hard-v2.json` (문항별 adapted_from 표기 포함).
