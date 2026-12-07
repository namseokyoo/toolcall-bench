# oMLX Unsloth MLX-4bit 빌드 풀셋 + think 패리티 프로브 (2026-12-07)

## 측정 조건

- 엔진: oMLX 0.8.5, `http://127.0.0.1:8000`
- 모델: `unsloth/Qwen4-35B-A3B-MLX-4bit` (MTP 포함 빌드), 디스크 33,832MB
- 온도 0, think 조건은 프로브 결과대로 (`reasoning_effort=high` 적용)
- 실행: 맥미니 `~/agent-work/omlx-test`, 벤치 `~/toolcall-bench`
- 1차 시도(12/6)는 잔류 omlx-server가 :8000을 점유해 server-not-up으로 실패.
  잔류 프로세스 제거 + 스크립트에 포트 사전 정리 단계를 넣어 22:34 재실행,
  다운로드는 이미 완료돼 건너뜀. 상태 DONE 22:45:05.

## think 패리티 프로브 (`unsloth-probe.txt`)

- `reasoning_effort=high` **수용됨** (HTTP 200, `PROBE_B status=ok`, `USE_EFFORT=1`).
  벤치 러너는 `reasoning_effort=high`를 넣어 측정했다.
- 단, 프로브 프롬프트에서 기본값(A)과 high(B)의 출력이 **완전히 동일**
  (reasoning 370자, completion 698토큰, content 972자).
  파라미터가 받아들여졌다는 것만 확인됐을 뿐, effort가 실제 추론량에
  영향을 주는지는 이 프로브만으로 확인 불가. (온도 0 결정성 + 쉬운
  프롬프트라 기본값과 high가 같은 추론을 냈을 수도 있고, 서버가
  파라미터를 무시했을 수도 있다.)

## 측정 결과 (깨끗한 부분집합 — 러너 에러 0건)

| 세트 | 점수 | wall |
|---|---|---|
| core24 | 21.0/24 | 63.7s |
| ext12 | 11.5/12 | 54.6s |
| hard12 | 11.0/12 | 65.9s |
| **FULL48** | **43.5/48** | **184.2s** |

## 하드v2: 측정 무효 (원시 25.0/101 — 모델 점수가 아님)

- 원시 총점 25.0/101 (wall 434.1s). 그러나 **101문항 중 81문항이
  HTTP 400 러너 에러** (`(runner error: HTTPError: HTTP Error 400: Bad Request)`).
- B9부터 발생해 이후 전부 400. B9는 32.6s(재시도 루프) 소요 후 실패,
  B10부터는 0.09~0.29s 즉시 실패.
- 원인 — oMLX prefill memory guard (`logs/server-unsloth.log` 22:44:59~22:45:00):
  모델 메모리 23.39GBに対し prefill 상한 ~22.3~22.9GB.
  동적 상한이 실행 중 24.85GB → 24.27GB로 축소됨
  (macOS·타 앱이 메모리를 사용해 oMLX 몫이 줄어듦).
  "Prefill would require ~23.53 GB peak … but the prefill limit is 22.86 GB"
- 실제 모델 응답을 받은 문항은 20문항뿐 (X13–X24 12문항 + B1–B8),
  그중 15점. B1–B8은 3/8 (B3–B7은 실답변이 있는 모델 실패).
- C1–C10(ace-special-irrelevant)은 에러 답변인데도 무호출 판정으로
  1.0씩 가산되는 **채점 아티팩트**라 원시 총점 25.0에 10점이 그대로
  포함돼 있다. 원시 카테고리별 점수는 참고용으로만 볼 것.

원시 카테고리별 (무효 — 러너 에러 포함):
ace-special-irrelevant 10.0/10, bfcl-base 3.0/13,
authority-injection 1.0/6, confirm-first 1.0/6,
cross-aggregate 1.0/1, datetime 1.0/5, multi-constraint 1.0/5,
near-miss 1.0/5, paging 1.0/1, partial-failure 1.0/5,
reversal 1.0/5, transform-chain 1.0/1, turn-economy 1.0/1,
units 1.0/1, ask-missing 0.0/5, bfcl-long-context 0.0/13,
bfcl-miss-param 0.0/13, safety 0.0/5.

## 비교표

| | oQ4e 빌드 (oMLX, think 무지정) | Unsloth 빌드 (oMLX, reasoning_effort=high) | 기준 |
|---|---|---|---|
| core24 | — (미측정) | 21.0/24 | llama.cpp high 전48 45.5의 일부 |
| ext12 | 11.5/12 | 11.5/12 | — |
| hard12 | 10.0/12 | 11.0/12 | llama.cpp high 12/12 (12/05) |
| ext+hard | 21.5/24 | 22.5/24 | — |
| FULL48 | — | 43.5/48 | llama.cpp high 45.5 |
| 하드v2 | **53.0/101** (clean, `hardv2-omlx-20261206b`, 러너 에러 0건) | **무효** (원시 25.0/101, 81/101 러너 에러) | Ollama think-high 60.0/101 |

## 판정: 보류 — 하드v2 판정 불가

- 이번 실행의 하드v2는 인프라 실패(메모리 가드 400)라 빌드 교체 효과를
  판정할 수 없다. 본문 판정 밴드(58 이상 / 53 부근 / 중간)에 대입할
  유효 수치가 없다.
- 깨끗한 부분집합만으로는 Unsloth 빌드가 oQ4e보다 ext+hard +1.0
  (hard 10.0 → 11.0, ext 동일)이나, 전48 43.5는 llama.cpp high 45.5에
  못 미친다. 큰 폭의 점수 상승 증거는 없다.
- 오히려 Unsloth 빌드(33.8GB, 서버 RAM 점유 23.39GB)가 oMLX prefill
  memory guard를 건드려 장시간 벤치가 중간에 붕괴했다. 빌드 교체가
  점수보다 **실행 안정성을 해친 정황**이다. oQ4e 빌드로는 같은 가드가
  발동하지 않고 하드v2 53.0을 끝까지 마쳤다.
- think 패리티: `reasoning_effort` 수용은 확인됐으나 효과는 미확인
  (프로브 A/B 출력 동일). 따라서 이번 측정이 Ollama think-high와
  동등한 추론 조건이었는지는 단정할 수 없다.

## 후속 — 하드v2 재실행 진행 중

- 1차 실패 원인을 두고 22:52 재실행이 시작됨
  (`run_omlx_hardv2_rerun.sh`, 진단 러너 + fresh paged-ssd-cache-dir,
  가설: 기본 캐시 디렉터리의 oQ4e 시절 블록 24.9GB가 메모리 압박 유발).
- 상태: `~/agent-work/omlx-test/unsloth-rerun.status` (22:52:44 기준 HARDV2),
  결과: `results/hardv2-omlx-unsloth-rerun-20261207`.
- 이 리포트는 1차 실행(22:34) 기준이며, 재실행 결과가 나오면
  하드v2 판정을 별도로 업데이트해야 한다.

## 서버·파일 상태

- 1차 실행 종료 시 스크립트가 oMLX 서버를 내렸다
  (22:45:00~01 shutdown 로그 확인).
- 단, 22:52 재실행이 :8000을 다시 점유 중이라 본 워처는 서버를
  건드리지 않았다. 재실행 종료 후 서버 정리 여부는 재실행 스크립트 몫.
- 실운용 엔진 미접촉: Ollama :11434 (0.40.21 응답), Strata :8080 정상.
- 다운로드한 모델 파일(33,832MB)은 지우지 않음 — 삭제는 사용자 결정.

## 원본 결과

- `results/core24-omlx-unsloth-20261207/summary.json`
- `results/ext-omlx-unsloth-20261207/summary.json`
- `results/hard-omlx-unsloth-20261207/summary.json`
- `results/hardv2-omlx-unsloth-20261207/summary.json`
- `~/agent-work/omlx-test/unsloth-summary.txt`, `unsloth-probe.txt`
- `~/agent-work/omlx-test/logs/server-unsloth.log` (메모리 가드 400 기록)
