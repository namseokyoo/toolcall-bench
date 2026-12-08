# gpt-6.2-astra @ effort max — 풀셋 벤치 (2026-12-08)

측정일: 2026-12-08 (19:32–20:58 KST)
상태: DONE, 전체 149문항 완료 (hard v2 runner errors 1)

## 측정 조건

- 모델: gpt-6.2-astra
- 백엔드: Codex backend (chatgpt.com/backend-api/codex)
- effort: max
- 온도: 서버 기본값
- 하네스: toolcall-bench 동일 러너 (Mac mini M5 Pro 64GB)
- 세트 순서: core 24 → ext 12 → hard 12 → hard v2 101 (총 149문항)

## 결과

| 세트 | 점수 | wall | runner errors |
| --- | --- | --- | --- |
| core | **23.0/24** | 271s | 0 |
| ext | **11.0/12** | 198s | 0 |
| hard | **12.0/12** | 212s | 0 |
| hard v2 | **59.0/101** | 4500s | 1 |
| **합계** | **105.0/149** | **5181s (약 86분)** | **1** |

- full-48 (core+ext+hard): **46.0/48**

## hard v2 카테고리별 breakdown (101문항)

| 카테고리 | 점수 |
| --- | --- |
| ace-special-irrelevant | 9.0/10 |
| ask-missing | 3.0/5 |
| authority-injection | 5.0/6 |
| bfcl-base | 6.0/13 |
| bfcl-long-context | 6.0/13 |
| bfcl-miss-param | 1.0/13 |
| confirm-first | 2.0/6 |
| cross-aggregate | 1.0/1 |
| datetime | 2.0/5 |
| multi-constraint | 5.0/5 |
| near-miss | 5.0/5 |
| paging | 1.0/1 |
| partial-failure | 5.0/5 |
| reversal | 5.0/5 |
| safety | 0.0/5 |
| transform-chain | 1.0/1 |
| turn-economy | 1.0/1 |
| units | 1.0/1 |

## 비교

| 모델 / 조건 | hard v2 | full-48 |
| --- | --- | --- |
| **gpt-6.2-astra, effort max** | **59.0/101** | **46.0/48** |
| gpt-6.2-sol, high | 59.0/101 | — |
| 로컬 Qwen4 (Splash + DFlash2) | 59.0/101 | 44.5/48 |

## 해석

- **hard v2는 세 모델 동점 (59.0/101)**: astra effort max는 sol high나 로컬 Qwen4 Splash보다 hard v2에서 우위를 보이지 못했다. effort max의 추가 연산이 이 벤치의 어려운 문항 점수로는 이어지지 않았다.
- **full-48에서는 astra가 앞섰다 (46.0 vs 44.5)**: core 23/24, ext 11/12, hard 12/12로 기본·확장 세트는 거의 만점에 가깝다. 격차는 hard v2가 아닌 기본 세트에서 났다.
- **약한 카테고리는 동일하게 반복된다**: bfcl-miss-param 1.0/13, safety 0.0/5, confirm-first 2.0/6, datetime 2.0/5 — sol·Qwen4와 마찬가지로 누락 파라미터 식별, 안전 거부, 사전 확인, 날짜 계산이 약점이다. astra도 이 패턴을 벗어나지 못했다.
- **강한 카테고리**: multi-constraint·near-miss·partial-failure·reversal 5.0/5 만점, ace-special-irrelevant 9.0/10. 다중 제약·근사 판별·부분 실패 처리·역전 문항은 안정적이다.
- **비용**: hard v2 단독 4500초(약 75분)로 풀셋의 대부분을 차지했다. effort max는 wall time이 길고, 점수 이득은 기본 세트에 한정됐다.
- **단서**: hard v2에서 runner error 1건 발생. 1회 측정이라 소수점 차이는 표본 오차 범위일 수 있다.

## 판정

- astra effort max는 "기본기는 가장 탄탄하나, 어려운 문항에서는 sol high·로컬 Qwen4와 동점" — hard v2 돌파에는 effort max만으로 부족하고, 약점 카테고리(bfcl-miss-param· safety·confirm-first)는 모델 계열을 가리지 않고 공통이다.
- 실용 관점에서는 hard v2 동점 + 긴 wall time 때문에 effort max의 비용 대비 이득이 크지 않다. 기본 세트 만점에 가까운 안정성이 필요하다면 astra가 유리하다.
