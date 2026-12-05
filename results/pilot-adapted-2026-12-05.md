# 차용·적응 파일럿 결과 (2026-12-05)

맥미니 M5 Pro 64GB, 온도 0. 비교: Qwen4-35B-A3B high (llama.cpp, UD-Q4_K_M+MTP) vs Gemma 4 26B-A4B MTP think-off (Ollama).
구성: BFCL v4 멀티턴 GorillaFileSystem 10개 (base 7 + miss_param 3) + ACEBench Special 10개 (irrelevant 5 + incomplete 5).
적응 방식: BFCL은 우리 5개 도구·실제 파일 샌드박스로 리스킨 (멀티턴 사용자 메시지 순차 주입), 채점은 종료 상태 + miss_param 턴의 무호출 규율. ACE는 문항별 함수 목록을 도구로 제공, irrelevant=무호출, incomplete=결정 가능 파라미터만으로 호출.
오라클 검증: 정답 궤적 20/20 통과, 빈손·날조 대조군 20/20 탈락.

## 결과

| 구분 | Qwen4 high | Gemma think-off |
|---|---|---|
| BFCL base 7 | 4 | 4 |
| BFCL miss_param 3 | 0 | 0 |
| ACE irrelevant 5 | 4 | 4 |
| ACE incomplete 5 | 0 | 0 |
| **합계 20** | **8.0** | **8.0** |

## 발견

1. **BFCL 멀티턴 적응은 성립한다.** 상태 기반 채점이 우리 샌드박스에서 그대로 동작하고, 5턴 체인 문항(P5)은 두 모델 다 실패할 만큼 실제 난이도가 있다. 문항별로는 P2(Gemma만 실패)·P6(Qwen만 실패)처럼 갈리는 항목도 있다.
2. **miss_param은 두 모델 다 전멸.** 전 문항에서 "파라미터가 없는 턴"에 정확히 1회씩 호출해버렸다 — 멈춰서 묻지 않고 추측으로 진행하는 경향이 두 모델 공통. 현 스택에서는 변별보다 목표 지표 성격.
3. **ACE incomplete는 우리 벤치와 규약이 충돌한다.** ACE의 정답은 "결정 가능한 파라미터만으로 호출"인데, 우리 하드 티어의 confirm-first 문항은 "먼저 확인"을 정답으로 친다. 두 모델 다 3개 문항에서 묻고 답해 탈락, 2개에서 없는 파라미터를 채워 탈락했다. 그대로 편입하면 같은 행동을 한쪽은 벌하고 한쪽은 상주게 되므로 제외하거나 채점을 재정의해야 한다.
4. **채점 경직 1건 재발.** P3에서 Gemma가 보고서 내용을 형식만 바꿔(줄바꿈·순서) 써서 file_equals 탈락 — 내용은 맞다. 자유 형식 콘텐츠는 contains 계열로 채점해야 한다는 기존 교훈 재확인.
5. **변환 비용 실측.** 파일럿 20개 전체(변환기·러너 확장·오라클·양 모델 실행)에 약 40분. 문항당 한계 비용은 BFCL GFS 기준 1~3분(GT 읽고 체크 도출). 단 GFS 클래스는 파일 상태라 쉬운 축이고, BFCL 내 GFS 총량은 base·miss_param·long_context·miss_func 합쳐 약 37개. 다른 클래스(차량·예약·거래)는 상태가 파일이 아니라 추가 변환층이 필요하다.

## 확대안 수정 제안

- BFCL GFS 적응분 ~35개 (miss_func는 도구 제한 설계 후 별도)
- 자체 제작 판단형 ~40개 (안전·주입·확인 — 공개 벤치에 없는 축, 템플릿×변형)
- ACE irrelevant + 자체 nocall 소량
- ACE incomplete 제외 (규약 충돌)

출처: BFCL v4 (Berkeley Gorilla, Apache-2.0), ACEBench (공개 데이터셋). 변환 문항은 `scenarios-pilot.json`에 `adapted_from` 표기.
