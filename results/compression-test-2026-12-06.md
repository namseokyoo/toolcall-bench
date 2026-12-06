# 컨텍스트 압축 생존 테스트 — Qwen4 vs Gyro-S (2026-12-06)

맥미니 M5 Pro 64GB, Hermes Agent 세션. 배경: "Qwen4는 컨텍스트 압축을 못해서 세션이 자꾸 터져, 3.8 Flash Next(Gyro-S)로 원복했다"는 커뮤니티 주장을 우리 스택에서 검증.

## 설계

- 두 arm 모두 main 모델 = 압축(auxiliary.compression) 모델, compression threshold 0.5, protect_last_n 20.
  - **qwen arm**: 실 oxalpha 프로필 — Qwen4 `qwen4:35b-a3b` (Ollama :11434), context_length 262,144 (Ollama 실효 로드 컨텍스트도 262,144로 실측; 모델 메타데이터 최대 1,048,576).
  - **gyro arm**: 격리 HERMES_HOME — Gyro-S (Strata :8080 스트리밍 모드), context 131,072.
- 필러 턴 16개(턴당 약 15,000자 한국어 중립 문장)를 누적하고, 턴 3~8에 사실 6개를 심은 뒤 회상 퀴즈로 채점: ①자작나무-42(코드명) ②2027년 3월 14일(최종 회의) ③87,500,000원(예산) ④서도윤(담당자) ⑤부산 해운대(서버실) ⑥금요일 18시(보고서 마감).

## 결과

### qwen arm (완료)

- 16턴 + 퀴즈 전부 정상 종료. 압축 전 회상 **6/6**.
- **자동 압축은 끝까지 발동하지 않았다.** Hermes preflight가 "rough estimate ≥ threshold이나 실측 사용량 앵커가 없다(last real provider prompt 0)"는 이유로 매번 defer. 컨텍스트는 추정 ~209K 토큰까지 무압축으로 누적됐다. Ollama /v1 경로 + CLI 세션 조합에서 provider usage가 앵커로 잡히지 않는 Hermes 쪽 거동으로 보인다.
- **수동 `/compress`: 정상.** 50 → 8 메시지, 추정 ~201,477 → ~58,878 토큰. 요약 호출은 Qwen4 본인이 수행(aux_prompt_tokens 64,420, 247.6초, chunk 1개, fallback 없음, committed). 압축 후 회상 **6/6**.

### gyro arm (16턴에서 사용자 결정으로 중단 후 마무리)

- 턴 1~13 완료. 컨텍스트가 커지며 턴이 급격히 느려져 턴 14·15는 900초 상한에 걸려 중단(exit 142), 턴 16 진행 중 드라이버를 멈췄다.
- **자동 압축은 16턴 중 발동했다**(trigger: post_tool, threshold 98,304). 그러나 **LLM 요약 호출이 stall**("no summary model produced output")되어 Hermes가 **deterministic fallback**으로 대체: 41 → 9 메시지, 추정 130,056 → 37,860 토큰, **items_dropped 33**, failure_class `stall_deterministic_fallback`.
- 폴백 압축 후 퀴즈(실행 512초): 회상 **5/6** (보고서 마감만 누락).

## 판정

- **커뮤니티 주장은 우리 스택에서 재현되지 않았다.** Qwen4의 압축 자체는 정상이다 — 수동으로 걸면 본인이 167K 토큰 중간 구간을 요약해 사실 전부를 보존했다. Qwen 경로의 문제는 압축 "실패"가 아니라 Hermes가 자동 압축을 아예 걸지 않는(앵커 부재 시 defer) 거동이다.
- 오히려 실제 실패 모드는 Gyro 쪽에서 나왔다: 요약 호출 stall → 기계식 폴백으로 중간 항목 대량 탈락. 단, 이 stall은 모델 자체보다 Strata 스트리밍 모드의 응답 지연이 원인일 가능성이 크다(턴 실행 자체가 15분 상한에 걸릴 만큼 느려진 상태였다). 표본은 arm당 1회.
- 실사용 결론: 현행 oxalpha(Qwen4/Ollama 262,144) 구성은 당장 쓰는 데 문제없다. 자동 압축 미발동은 긴 게이트웨이 세션에서 별도 관찰이 필요하다.
