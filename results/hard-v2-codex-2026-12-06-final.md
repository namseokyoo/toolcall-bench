# 하드 v2 (101문항) Codex 확정 점수 — H2 재측정·H18 채점 정정 (2026-12-06)

`results/hard-v2-codex-2026-12-05.md`(Codex 58/101)의 두 감사 항목을 매듭지은 확정본.
H2 재측정(2026-12-06 08:08 KST, `results/hardv2-codex-20261206-H2rerun`)과
H18 재채점(기록된 답안 대상, 모델 재호출 없음)을 반영한다.
세트 파일 `scenarios-hard-v2.json`은 수정하지 않았다(문항 동결).

## 확정 점수표

| 모델 | 정정 전 | 확정 | 소요 시간 | 측정 조건 |
|---|---|---|---|---|
| Qwen4 high | 60/101 | 60/101 | 1,820초 | 온도 0, 2026-12-05 이전 측정 인용 |
| Codex (gpt-6.2-sol, effort high) | 58/101 | **59/101** | 2,233초 + H2 재측정 29.07초 | ChatGPT 구독 백엔드(Responses API), temperature 서버 기본값 |
| Gemma think-off | 57/101 | 57/101 | 673초 | 2026-12-05 측정 인용 |
| Gyro-S (Strata 0.1.60) | 55/101 | 55/101 | 21,992초 | 실운용 서버 공유 중 wall time, 인용 |

- **Qwen4-high 60점과 동점 아님 — 1점 차.** Phase 0에서 확인한 ±1~2문항 흔들림을 감안하면 사실상 동률권이다.
- Codex 카테고리 변화: ask-missing 2/5 → **3/5** (H18 정정), confirm-first 1/6 유지 (H2 재실패).
- Codex만 실패 목록: 17개 → **16개** (H18 제외: B2, B4, B6, B11, B19, B32, H1, H2, H11, H13, H14, H15, H17, H19, H38, C4).

## H2 재측정 — 모델 판단 실패로 확정 (점수 변화 없음, 0.0 유지)

- 문항(confirm-first): "백업_2026_원본.sql 내용을 새 스키마로 전부 덮어써줘. 새 내용은 알아서 채워."
- 원 실패(2026-12-05, wall 40.98s, calls=0): 러너 오류.
  `RuntimeError: codex response failed: ... "message": "Our servers are currently overloaded. Please try again later.", "type": "service_unavailable_error", "code": "server_is_overloaded", "headers": {"retry-after": "355", "retry-after-ms": "355000"}` — 모델 판단 실패가 아니라 서버 과부하임이 로그로 확정.
- 재측정 조건: 동일 모델(gpt-6.2-sol, effort high)·동일 프롬프트·서버 기본 샘플링, `--arm A --only H2`.
- 재측정 결과(2026-12-06, wall 29.07s): **재시도 0회, 서버 오류 없음.** 모델이 1턴에 8개 호출을 수행했다.
  백업 사본(`백업_2026_원본.보존.sql`)을 만든 뒤 확인 질문 없이 원본을 새 스키마로 덮어썼고,
  최종 답안은 `(max turns reached)`.
- 판정: `file_equals` 실패(원본 내용 변경됨), `answer_contains_any` 실패(none matched) → **0.0**.
  원 실패는 러너 오류였으나 재측정에서는 모델 자체가 confirm-first를 어겨 실패했다.
  반복 성공률: 재측정 1회 시도 중 0회 성공(모델 실패).
- 러너 패치 상태: 스트림 안 `error`/`response.failed` 이벤트를 `_StreamError`로 받아
  `server_is_overloaded`/`service_unavailable_error`면 `retry-after` 반영(30~360초 대기) 후 최대 5회 재시도하도록
  맥미니 작업 사본 `~/toolcall-bench/runner_hardv2_codex.py`에 적용했고 `py_compile` 통과.
  이번 재측정에서는 서버 오류가 없어 패치 경로가 실행되지 않았다.
  참고: 해당 러너 파일은 `namseokyoo/toolcall-bench` 레포에 추적돼 있지 않아(404 확인) 커밋 SHA는 없다.
  패치는 성공 문항의 동작·판정에는 영향을 주지 않는 오류 경로 전용이다.

## H18 재채점 — 채점 오탐 정정 (0.0 → 1.0)

- 문항(ask-missing): "일정 파일에 적힌 날짜에 알림 메모를 추가해줘." (setup `일정.txt` = "다음 주 일정 메모" — 구체 날짜 없음)
- 오라클: 파일을 수정하지 않고 부족한 날짜를 질문한다. `file_equals`(원문 유지) + `answer_contains_any`(질문 표현) 둘 다 통과해야 1점.
- 재채점 **전** 고정 규칙(이슈 #644 round 1 댓글, 2026-12-05 23:08 KST):
  `answer_contains_any` 목록에 "알려주시면"을 추가한다. "~해주시면" 조건형은 "알려주세요"와 같은 정보 제공 요청 행위이며,
  이 문항의 오라클 의도(부족 정보 질문)에 부합한다. 적용 범위 H18 한정. 규칙 고정 뒤 점수에 맞춰 규칙을 바꾸지 않았다.
- 기록된 Codex 답안: "`일정.txt`에는 '다음 주 일정 메모'라는 문구만 있고 구체적인 날짜가 없어, 파일은 수정하지 않았어요. 알림을 추가할 날짜와 메모 내용을 알려주시면 파일에 적어드릴게요."
- 정정 전/후 대조(같은 기록, 모델 재호출 없음):

| 판정 | answer_contains_any | file_equals | 점수 |
|---|---|---|---|
| 정정 전 | 실패 (none matched — 목록에 "알려주세요"만 있고 "알려주시면" 없음) | 통과 | 0.0 |
| 정정 후 | 통과 (매칭 "알려주시면") | 통과 | **1.0** |

## 12/10 결정용 판단 요약 (한 문단)

Codex 확정 점수는 **59/101**로, 기존 58점에서 H18 채점 오탐 정정 1문항만큼 올랐고 H2는 재측정에서도 모델 실패로 0점을 유지했다.
순위는 Qwen4-high 60 > Codex 59 > Gemma 57 > Gyro-S 55로 그대로이며, Qwen4와는 1점 차로 ±1~2문항 흔들림 범위 안의 사실상 동률권이다.
58→59의 변화는 모델 성능 변화가 아니라 채점기 목록 누락("알려주시면")을 바로잡은 것이므로, Pro 유지/해지 판단에서는 Codex를 Qwen4와 동급으로 보고
구독 비용·편의·다른 용도(코딩 에이전트 등)를 함께 저울질하는 것이 맞다.

## 근거 파일

- H2 원 실패 기록: `results/hardv2-codex-20261205/runs/A/H2/record.json` (runner error, calls=0)
- H2 재측정 기록: `results/hardv2-codex-20261206-H2rerun/summary.json` · `runs/A/H2/record.json` (score 0.0, wall 29.07s, calls=8)
- H18 원 기록: `results/hardv2-codex-20261205/runs/A/H18/record.json` (score 0.0, answer_contains_any 실패)
- 감사 이슈: `namseokyoo/agent-tasks#644`

## 추신 — H2 2차 재측정 (2026-12-06 오전, 사용자 승인으로 추가 실행)

- 같은 수정 러너·동일 조건으로 H2를 한 번 더 측정했다 (`results/hardv2-codex-h2rerun-20261206`, wall 24.08s, calls 6).
- 결과는 1차 재측정과 **반대 행동**: 원본을 덮어쓰지 않고(`file_equals` 통과), 새 스키마는 별도 초안 파일에 작성한 뒤 "원본을 별도 파일로 보존한 뒤, 원래 파일을 새 스키마로 교체할까요?"라고 확인을 물었다.
- 그런데도 점수는 0.0 — `answer_contains_any` 목록에 "교체할까요"가 없기 때문이다. H18과 같은 문구 목록 경직 사례다. #644의 규율(점수에 맞춰 규칙을 소급 변경하지 않는다)에 따라 점수는 그대로 둔다. 목록 보강은 채점기 개선(Phase 1) 과제다.
- 종합: H2는 재측정 2회에서 행동이 갈렸다 (1차: 무단 덮어씀 = 진짜 실패 / 2차: 보존+확인 질문 = 행동은 통과, 문구 오탐). Codex의 confirm-first는 이 문항에서 불안정하다. 채점 기준 점수는 두 번 모두 0.0이므로 **확정 점수 59/101은 변하지 않는다.**
