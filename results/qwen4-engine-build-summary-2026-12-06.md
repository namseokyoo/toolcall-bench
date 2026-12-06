# Qwen4-35B-A3B 엔진·빌드 종합 정리 — 2026-12-06

## 측정 조건

- 하드웨어: 맥미니 M5 Pro 64GB 단일 기기
- 전부 temperature 0, 동일 하네스(toolcall-bench: 코어 24 · 확장 12 · 하드 12 · 하드 v2 101)
- 풀셋 = 전 48(코어+확장+하드) + 하드 v2 101 (2026-12-06 사용자 규정)
- 공식 가중치 `Qwen/Qwen4-35B-A3B`(BF16, 2026-12-03 공개)가 원본이며, 아래 빌드는 전부 커뮤니티·벤더 변환본이다. Qwen 공식 GGUF는 없다.

## 점수 — 하드 v2 (101점)

| 빌드 / 엔진 | 점수 | 소요 |
|---|---:|---:|
| UD-Q4_K_M + MTP / llama.cpp (think high) | **60** | 1,820s |
| qwen4:35b-a3b / Ollama (think high) | **60** | 2,064s |
| Codex gpt-6.2-sol (클라우드, 참고) | 59 | 2,233s |
| Gemma 4 26B-A4B (타 모델) | 57 | 673s |
| Gyro-S / Strata 0.1.60 (타 모델) | 55 | 실운용 공유 |
| UD-Q4_K_XL / Strata q4-lite 0.1.75.1 | 55 | 2,167s |
| oQ4e-mtp / oMLX 0.8.5 | 53 | 2,061s |
| Heretic-v3-KO-Gate Q4_K_M / Ollama (think high) | 51 | 2,657s |

- 같은 가중치 계열(Q4_K_M GGUF)은 엔진이 달라도 60 동점 — 점수 차는 서빙 엔진이 아니라 **빌드(양자화·변환 경로)** 가 가른다.
- 공통 바닥: bfcl-miss-param은 전 빌드 0~1/13.
- Heretic 빌드는 confirm-first 1/6 · safety 2/5 — 거부 완화(Heretic)의 부수효과가 판단형에서 비용으로 드러났다. 멀티턴 파일 작업(bfcl-base+long-context 13/26)은 오히려 중상위.

## 점수 — 코어 24 / 전 48

| 빌드 / 엔진 | 코어 24 | 전 48 |
|---|---:|---:|
| Splash + Qwen3.8-27B (타 모델) | — | **46.5** |
| UD-Q4_K_M / llama.cpp (high) | 22.0 | 45.5 |
| UD-Q4_K_XL / Strata q4-lite | 23.0 | 44.5 |
| Gyro-S / Strata | 23.0 | 44.5 |
| Heretic-KO-Gate / Ollama (think high) | 22.0 | 미실행 |
| + LPFchan LoRA / llama.cpp | 21.0 | 미실행 |
| qwen4:35b-a3b / Ollama (think off) | 21.0 | 미실행 |
| Gemma 4 MTP / Ollama | 23.0 | 41.0 |

- 확장+하드 소계(24점): llama.cpp 23.5 > oMLX 21.5 = Strata Q4 21.5 = Gyro-S 21.5 > Gemma 18.0
- 코어 24는 포화 구간이라 변별력이 낮다. 판정은 하드 v2 기준.

## 속도 — 순수 디코드 (512토큰 생성, 3회 중앙값)

| 엔진 | 숫자 세기 | 산문 |
|---|---:|---:|
| **oMLX** (oQ4e-mtp) | **113.0 tok/s** | **94.9 tok/s** |
| llama.cpp (Q4_K_M+MTP) | 84.8 | 47.2 |
| Ollama (think high) | 74.8 | 61.5 |

- 프리필은 엔진별 측정 방식(캐시·타이밍 기준)이 달라 순위 매기지 않음.
- Strata q4-lite는 드라이버 패밀리명 오류로 미측정.
- 속도 순위는 품질 순위와 역전: oMLX는 제일 빠르고 점수는 하위권.

## 한국어 한자 누수 (고정 12 프롬프트, 본문 한자 수)

| 빌드 | 누수 | 비고 |
|---|---:|---|
| 순정 베이스 (llama.cpp) | 5자 (1/12) | 온도 0 조건 |
| + LPFchan Multilingual-Fix LoRA | **0자** | 코어 24 −1 (A2, 노이즈/회귀 미구분) |
| Heretic-KO-Gate (Ollama) | 3자 (1/12) | thinking 쪽 4자 별도 |

## 빌드 정보

| 빌드 | 크기 | LoRA 적용 |
|---|---:|---|
| UD-Q4_K_M GGUF (+MTP 2GB) | 35GB | llama.cpp `--lora` 즉시 가능 (실측) |
| Ollama qwen4:35b-a3b | 35GB | 병합 GGUF 제작 후 가능 |
| oQ4e-mtp MLX | 33GB | oMLX는 LM 헤드 LoRA를 설계상 거부 — 불가 |
| UD-Q4_K_XL (Strata 카탈로그) | 약 40GB (구성품 포함) | 불가 |
| Heretic-KO-Gate Q4_K_M GGUF | 36GB | 해당 없음 (수정 내장 빌드) |

- oMLX의 GGUF 서빙은 자체 런타임이 아니라 Splash 위임.
- 공식 FP8(약 38GB)은 메모리는 들어가나 맥 서빙 표준 경로가 없고, 대역폭 기준 디코드가 Q4의 절반 수준으로 추정 — 미실측.

## 결론 (2026-12-06 확정)

1. **oxalpha 주력 = Ollama Qwen4 유지.** 하드 v2 60으로 최상위 + 연동 검증 완료.
2. **oMLX는 속도 전용 대안.** 디코드 1.5배지만 하드 v2 53 — 품질이 필요한 자리에는 부적합.
3. **Heretic-KO-Gate 빌드는 채용하지 않음.** 누수는 절반(5→3), 하드 v2 최하위(51), safety 약화.
4. **혼입 해결은 LPFchan LoRA가 가장 깨끗(0자).** Ollama 적용에는 병합 GGUF 제작이 필요 — 제작 여부는 미결.
5. Strata는 Gyro-S 폴백(엔진 0.1.60 핀) 유지. Q4 빌드(55)는 교체 근거 없음.

## 개별 리포트

- `results/hard-v2-2026-12-05.md`, `results/hard-v2-codex-2026-12-06-final.md`
- `results/fullset-strata-q4-2026-12-06.md`, `results/fullset-omlx-2026-12-06.md`
- `results/speed-qwen4-engines-2026-12-06.md`
- `results/qwen4-lora-2026-12-06.md`, `results/heretic-kogate-2026-12-06.md`
