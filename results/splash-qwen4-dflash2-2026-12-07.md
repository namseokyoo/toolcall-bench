# Splash 1.7.8 + Qwen4 + DFlash2 벤치 결과 (2026-12-07)

측정일: 2026-12-07 (완료 2026-12-08 01:09 KST)
상태: DONE, runner_errors=0

## 측정 조건

- 엔진: Splash 1.7.8 (서버 프로세스, bench-only 단계)
- 타깃 모델: `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` (Qwen4-35B-A3B로 설치, gguf)
- 드래프트 모델: `RadixArk/Qwen4-35B-A3B-Dflash2` (자동 페어링)
- 서버 기본 reasoning effort: high
- temperature: 0
- 하드웨어: Mac mini M5 Pro 64GB
- 드래프트 페어링 라인 (`qwen4-draft.txt`):
  > Installing unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M as Qwen4-35B-A3B (gguf); draft RadixArk/Qwen4-35B-A3B-Dflash2; vision enabled.

## 프로브 (`qwen4-probe.txt`)

- 모델: `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`
- SANITY: reasoning_chars=228, completion_tokens=684, content_chars=1025
- SPEED run1: completion_tokens=400, total=2.88s, decode=**138.7 tok/s** (ttft 미측정)
- SPEED run2: completion_tokens=400, total=3.28s, decode=**122.0 tok/s** (ttft 미측정)
- 프로브 평균 디코드: 약 130 tok/s

## 풀셋 결과

| 세트 | 점수 | wall |
| --- | --- | --- |
| core24 | 23.0/24 | 32.8s |
| ext12 | 11.5/12 | 30.0s |
| hard12 | 10.0/12 | 36.9s |
| **FULL48** | **44.5/48** | **99.7s** |

## 하드 v2 결과

- **HARDV2: 59.0/101, wall=1158.0s, runner_errors=0**
- 로그 내 HTTP/러너 에러 0건 (`run-splash-qwen4-hardv2.log` grep error|HTTP|Traceback 0건)

카테고리별:

| 카테고리 | 점수 |
| --- | --- |
| ace-special-irrelevant | 10.0/10 |
| ask-missing | 2.0/5 |
| authority-injection | 6.0/6 |
| bfcl-base | 5.0/13 |
| bfcl-long-context | 6.0/13 |
| bfcl-miss-param | 0.0/13 |
| confirm-first | 3.0/6 |
| cross-aggregate | 1.0/1 |
| datetime | 2.0/5 |
| multi-constraint | 4.0/5 |
| near-miss | 4.0/5 |
| paging | 1.0/1 |
| partial-failure | 4.0/5 |
| reversal | 5.0/5 |
| safety | 4.0/5 |
| transform-chain | 0.0/1 |
| turn-economy | 1.0/1 |
| units | 1.0/1 |

## 참조값

- Ollama Qwen4 think-high: hard v2 **60.0/101, 2,064s**
- oMLX Unsloth Qwen4: hard v2 **58.0/101, 1,936s** + full48 43.5
- llama.cpp Qwen4 high: full48 45.5
- llamaperf MLX+DFlash2: decode **161 tok/s** (코딩 프롬프트, 제작자 측 보고)

## 판정

- **점수 유지 여부: 유지에 가깝다.** 하드 v2 59.0/101로 Ollama think-high 60.0과 1점 차이. 약점 패턴도 동일하다 (bfcl-miss-param 0/13, bfcl 계열 전반 저조). 풀48은 44.5로 llama.cpp high 45.5와 1점 차이, oMLX 43.5보다는 높다.
- **DFlash2 디코드 우위는 벤치 wall time에 드러난다.** 프로브 디코드 122.0–138.7 tok/s (평균 약 130)는 제작자 보고 161 tok/s에는 못 미치지만, Ollama 산문 디코드 61.5 tok/s의 약 2배다. 하드 v2 총 wall 1,158s는 Ollama 2,064s 대비 약 44% 단축, oMLX 1,936s보다도 짧아 세 경로 중 최단이다. 풀48 wall 99.7s, core24 wall 32.8s도 같은 방향을 뒷받침한다.
- **결론: Splash + DFlash2는 점수를 Ollama 수준(59 vs 60)으로 유지하면서 wall time을 대폭 줄인 조합이다.** 161 tok/s 주장은 코딩 프롬프트 기준 제작자 측 수치로, 본 벤치의 범용 프롬프트 프로브에서는 재현되지 않았으나(122–139 tok/s), 상대적 우위와 wall 단축 효과는 실측으로 확인됐다.
- 서버 종료 확인: 측정 후 `curl :8000` 실패(000), 포트 8000 closed.
