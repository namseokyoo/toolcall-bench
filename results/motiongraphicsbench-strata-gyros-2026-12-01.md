# MotionGraphicsBench — Qwen3.8-Flash-Next Gyro-S on Strata (2026-11-30 ~ 12-01)

벤치: MotionGraphicsBench (Figma/Stanford, arXiv 2611.10592). 과제 100개, pass@1.
Gemma 4·Splash 측정과 동일 데이터셋·동일 공식 파이프라인 사용.

## 조건
- 기기: Mac mini M5 Pro 64GB
- 서빙: Strata 앱 0.2.16 / Control 0.1.62 / 엔진 0.1.60, Gyro-S (`qwen3.8-flash-next-gyro-gyro-s`), 스트리밍 모드, DFlash2 draft, 컨텍스트 128K — 실운용 중인 :8080 서버를 그대로 사용
- 생성: LiteLLM hosted_vllm 경유, temperature 0, max_output_tokens 32768, **reasoning_effort low**, 과제당 제한 1800초 (공식 기본값 900초의 2배)
- **왜 low인가**: medium으로는 측정이 성립하지 않았다. Scissor 스모크가 900초 제한을 소진했고, 캘리브레이션에서 가장 단순한 Volume Up조차 medium 출력 13,211토큰·약 27분이 걸렸다 (low: 2,126토큰·3분 36초, 판정은 양쪽 다 통과). medium 100개 환산 약 40시간이라 low를 채택했다. 공식 Qwen3.8 Flash-Next (xhigh) 34.0%와는 추론 단계가 달라 직접 비교할 수 없다

## 결과: pass@1 8.0% (8/100)
| 구분 | 개수 |
|---|---|
| 통과 | 8 — Vip Badge, Video Tutorial, Healthy Food, Heart, Volume Up, Ring, Playing Game, Volume Knob |
| 검증 탈락 | 78 |
| 렌더 실패 (GSAP 실행 오류) | 9 — 예: Walmart는 숫자 ID를 그대로 셀렉터로 써서 무효 셀렉터 오류 |
| 생성 실패 | 5 — 전부 1800초 제한 시간 초과 (Rainbow, Female Manager Holding Megaphone, Newton Cradle 등). 공식 기본 제한(900초)이었다면 실패는 더 많았을 것 |

검증 탈락 78개의 검사 통과율: 평균 44.8%, 중앙값 43.7%. 절반 이상 통과하고 탈락한 과제가 38개, 75% 이상이 16개, 0%는 6개 — Splash Qwen3.8-27B(평균 45.9%, ≥50% 38개)와 사실상 같은 근접 실패 프로파일이다. 통과 전환율에서만 16 대 8로 갈렸다.

## 소요 시간과 속도 관찰
- 총 21시간 10분 (2026-11-30 09:22 ~ 12-01 06:32), 과제당 평균 약 12.7분
- 입력 프롬프트가 토큰 기준 7천~9.7만으로 크고, low에서도 출력이 과제당 2천~1.2만 토큰
- 실효 디코드는 약 8~12 tok/s로 관찰됐다 — 2026-11-04 toolcall-bench 실측 중앙값 25.5 tok/s의 절반 이하. 원인 후보: 스트리밍 모드의 엑스퍼트 SSD 읽기 (Strata #7391에서 같은 가설이 보고됨), 사고 텍스트에서 DFlash2 수락률 저하. 메모리 압박은 아니었다 (여유 81%)

## 세 모델 비교 (전부 동일 하네스, 조건 상이)
| 모델 | 조건 | pass@1 | 검증 탈락 검사 통과율 평균 |
|---|---|---|---|
| Gemma 4 26B-A4B MTP | Ollama, 사고 끔 (사고 켜면 생성 미종료) | 3.0% | 25.7% |
| Gyro-S (이 측정) | Strata, reasoning low | 8.0% | 44.8% |
| Qwen3.8-27B | Splash, reasoning medium | 16.0% | 45.9% |

## 산출물 위치 (맥미니)
- `~/agent-work/motion-bench/repo/outputs/full-strata-gyros/`
- 캘리브레이션: `outputs/calib-strata/` (medium), `outputs/calib-strata-low/` (low)
- 통과 과제 영상: `outputs/videos-gyros/`
