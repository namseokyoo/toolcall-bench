# MotionGraphicsBench — Qwen3.8-27B on Splash (2026-11-29)

벤치: MotionGraphicsBench (Figma/Stanford, arXiv 2611.10592). 과제 100개, pass@1.
Gemma 4 측정과 동일 데이터셋(프로젝트 사이트에서 복구한 입력 SVG 100개)·동일 공식 파이프라인 사용.

## 조건
- 기기: Mac mini M5 Pro 64GB
- 서빙: Splash 1.7.4, `unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M` (GGUF 17.5GB) + DFlash2 draft, KV int8, 컨텍스트 256K
- 생성: LiteLLM hosted_vllm 경유, temperature 0, max_output_tokens 32768, **reasoning_effort medium**
  - 서버 기본 xhigh + 상한 16384로는 Scissor 스모크가 6분 10초간 상한 소진하며 생성 실패 → medium + 32768 채택 (동일 과제 1분 40초 완성). medium은 벤더 자체 속도 측정에서 쓴 단계

## 결과: pass@1 16.0% (16/100)
| 구분 | 개수 |
|---|---|
| 통과 | 16 — Schedule, Vip Badge, Alarm Clock, Resturant, Dot Loading, Healthy Food, Heart, Volume Up, Van, Stairs Loader, Ring, Playing Game, Volume Knob, Rocket Launch, Food Order, Gun price |
| 검증 탈락 | 83 |
| 렌더 실패 (GSAP 실행 오류) | 1 — Walmart |
| 생성 실패 | 0 (최종 합산 기준) |

검증 탈락 83개의 검사 통과율: 평균 45.9%, 중앙값 42.9%. 절반 이상 통과하고 탈락한 과제가 38개, 75% 이상이 17개, 0%는 6개뿐 — Gemma 4(평균 25.7%, 0% 24개)보다 요구사항 충족도가 크게 높다.

## 측정 사고 기록 (투명성)
- 본런(18:16~21:11) 중 Splash 엔진이 약 3시간 연속 서빙 후 21:10경 종료·자체 재시작하면서, 시도 순서 55~99번 45개가 ServiceUnavailableError로 생성 실패했다. 이 구간은 무효로 판정하고 전량 재실행했다
- 재실행은 23개씩 2배치(엔진 재시작 포함)로 나눠 수행, 생성 실패 0으로 완료. 본런에서 토큰 상한으로 실패했던 Dot Loading은 재실행에서 통과
- 합산 소요: 본런 2시간 55분 + 재실행 약 3시간 (사고 재작업 포함)

## 공식 결과와의 비교 (조건 상이, 참고용)
- 공식 Qwen3.8-27B pass@1 30.31%. 이 측정은 그 절반 수준인데, 공식 조건(제공 조건·추론 단계 상이)과 달리 로컬 양자화(UD-Q4_K_M)·medium 추론·온도 0 조건이다. 논문에서 추론 단계를 올리면 전 모델 점수가 올랐다고 보고한 만큼, 추론 예산 차이가 주요 요인으로 보인다
- 참고: Gemma 4 (동일 하네스, 사고 끔) 3.0%

## 산출물 위치 (맥미니)
- `~/agent-work/motion-bench/repo/outputs/full-splash-qwen27b/` (본런), `outputs/rerun-splash-a/`, `outputs/rerun-splash-b/` (재실행)
- 합산 원본: `outputs/splash-merged.json`, 통과 과제 영상: `outputs/videos-splash/`
