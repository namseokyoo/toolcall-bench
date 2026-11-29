# MotionGraphicsBench — Gemma 4 26B-A4B MTP (2026-11-29)

벤치: MotionGraphicsBench (Figma/Stanford, arXiv 2611.10592, HF `figma-ai/motion-graphics-bench`)
과제 100개: 정적 SVG + 모션 편집 프롬프트 → GSAP JS 프로그램 생성 → 렌더링 → 과제별 검증 프로그램 채점. pass@1.

## 조건
- 기기: Mac mini M5 Pro 64GB
- 모델: `gemma4:26b-a4b-it-mtp-q4_K_M` (Ollama), 공식 파이프라인(`benchmark_pipeline.py`, LiteLLM `ollama_chat`) 경유
- 파라미터: num_ctx 65536, max_output_tokens 16384, temperature 0, **think: false**
- 데이터셋: 공개 parquet에 input_svg가 3개만 동봉돼 있어, 나머지 97개는 프로젝트 사이트(motion-graphics-bench.github.io)가 서빙하는 입력 SVG로 복구. 동봉 3개와 바이트 단위 동일 검증 후 사용
- 소요: 약 1시간 52분 (과제당 평균 ~67초)

## 결과: pass@1 3.0% (3/100)
| 구분 | 개수 |
|---|---|
| 통과 | 3 — Rainbow(10887378), Healthy Food(12222863), Volume Up(4263946) |
| 검증 탈락 | 87 |
| 렌더 실패 (GSAP 실행 오류) | 8 |
| 생성 실패 (출력 상한 소진) | 2 — Happy Frog, Coffee |

검증 탈락 87개의 검사 통과율: 평균 25.7%, 중앙값 16.7%. 검사를 하나도 통과 못 한 과제가 24개, 절반 이상 통과하고도 탈락한 건 17개뿐 — 근소한 실패가 아니라 전반적으로 요구사항 구현이 크게 못 미친 결과.

렌더 실패 8개는 존재하지 않는 요소를 참조하는 등(`TypeError: Cannot read properties of null`) 실행 자체가 불가능한 프로그램.

## 사고(thinking) 조건 — 별도 발견
기본 설정(사고 켜짐)으로는 풀런이 성립하지 않았다. 표본 5과제 중 3개가 출력 상한(16,384토큰, 이후 32,768까지 올려 재시도)을 사고 과정에서 전부 소진하고 본문(프로그램)을 한 글자도 내지 못해 생성 실패. 1,500토큰 프로브에서 출력 전량이 thinking, content 0자를 직접 확인. 사고를 끄자 동일 과제가 47~106초에 완성된 프로그램을 출력했다. 이 수치는 사고 끈 조건의 측정이다.

## 공식 결과와의 비교 (조건 상이, 참고용)
- 공식 32개 모델 pass@1 범위 5.0~68.0%, 평균 약 30%. Gemma의 3%는 공식 최저(5%)보다도 아래
- 단, 공식 측정은 제공사 API·모델별 추론 설정 조건이고 이 측정은 로컬 Ollama·사고 끔·온도 0 조건이라 직접 등치할 수는 없다. 사고 켜짐 조건은 생성 실패가 다수라 그보다 나빴다
- 참고 앵커: Qwen3.8-27B 30.31%, Qwen3.8 Flash-Next (xhigh) 34.0% (공식)

## 산출물 위치 (맥미니)
- `~/agent-work/motion-bench/repo/outputs/full-gemma4-v2/` — 최종 report.json + 과제별 프로그램·프레임·검증 리포트
- `outputs/full-gemma4/` — 사고 켜짐 조건으로 중단한 v1 부분 결과 (표본 5과제)
- `outputs/probe-knife/`, `outputs/probe-knife-nothink/` — 사고 미종료 진단 프로브
