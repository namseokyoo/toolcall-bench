# Cohere Transcribe 2 / Nano vs Whisper — FLEURS Korean 실측 (2026-12-08)

측정일: 2026-12-08 (15:22–15:32 KST)
상태: DONE, runner_errors=0 (1차 실행은 torchcodec 누락으로 데이터 단계 실패 후 재실행)

## 측정 조건

- 하드웨어: Mac mini M5 Pro 64GB
- Cohere 경로: `transformers` main 브랜치 + torch MPS, `AutoModelForSpeechSeq2Seq`, language="ko" 명시, greedy decoding
- Whisper 베이스라인: mlx-whisper `mlx-community/whisper-large-v3-turbo`, language="ko"
- 데이터: FLEURS ko_kr test 처음 30개 클립, 총 오디오 380초
- 지표: CER = 문자 편집 거리 / 정답 문자 수 (공백·구두점 제거 후 비교), 1회 측정

## 결과

| 모델 | CER | wall (30 클립) | RTFx | 디바이스 | 모델 로드 |
| --- | --- | --- | --- | --- | --- |
| Transcribe 2 Nano (450M) | **2.35%** | 7.3s | 52.3x | mps | 67.2s |
| Transcribe 2 (2B) | **2.21%** | 10.8s | 35.3x | mps | 305.6s |
| whisper-large-v3-turbo (mlx) | 3.21% | 143.5s (첫 클립 로드 포함) | 2.6x (원시) / 46.2x (정상 상태) | mlx | 첫 클립에 포함 |

## 벤더 공식 수치와 비교 (FLEURS ko, 벤더 자체 측정)

| 모델 | 공식 CER | 우리 실측 CER |
| --- | --- | --- |
| Transcribe 2 | 2.28% | 2.21% |
| Transcribe 2 Nano | 2.67% | 2.35% |
| whisper-large-v3 | 2.69% | 3.21% (turbo, mlx) |

## 해석

- **정확도**: 우리 30클립 실측에서도 Cohere 두 모델이 Whisper turbo보다 낮았다 (2.21/2.35% vs 3.21%). 공식 전수 수치와 방향이 일치한다. 단, 30클립 소표본·정규화 차이(공백·구두점 제거)라는 단서가 붙는다.
- **속도**: 원시 wall만 보면 Whisper가 143.5s로 크게 뒤처지는 것처럼 보이나, 첫 클립 135.5s는 mlx 모델 로드 시간이다. 정상 상태(29개 클립) RTFx는 Whisper 46.2x로 Nano 52.3x와 비슷하고 2B 35.3x보다 빠르다. 파일 전사 기준 세 모델 모두 충분히 빠르다.
- **로드 시간**: 2B 첫 로드 305.6s는 단발성 사용에서 실질 비용이다 (MPS 웜업 포함 가능성, 재로드 미측정). Nano 67.2s도 가볍진 않다. 상주 서빙이면 상쇄된다.
- **한계**: 화자분리 없음 (공식 제한사항). WatchNote에 쓰려면 지금처럼 별도 분리 단계를 붙여야 한다. 긴 녹음·잡음 환경은 미측정.

## 판정

- Nano는 "정확도는 Whisper급 이상, 속도는 동급, 가볍다" — WatchNote 로컬 STT 후보로 실측 가치가 확인됐다.
- 2B는 정확도 최상이나 로드·속도 비용이 있어, 상주 서빙이 아니면 Nano가 실용적이다.
- 다음 단계: 긴 실제 녹음(수 분)으로 장문 안정성·로드 시간 재측정, faster-whisper 폴백과의 동일 조건 비교.

## Phase 2: 잡음 조건 실측 (동일 30클립, 2026-12-08 15:52–15:54 KST)

- 잡음: babble(다른 한국어 클립 4개 합성, 웅성거림) / pink noise, SNR 10 / 5 / 0 dB로 동일 정답 기준 CER 측정.
- Phase 1 로드 시간(2B 305.6s 등)에는 첫 다운로드가 포함돼 있었음 — Phase 2에서는 캐시 로드로 2B도 55초 안에 180클립 완료.

| 조건 | Nano | 2B | Whisper turbo |
| --- | --- | --- | --- |
| clean | 2.35% | 2.21% | 3.21% |
| babble 10dB | 3.50% | 4.42% | 4.42% |
| babble 5dB | 7.77% | 8.63% | 24.32% |
| babble 0dB | 56.56% | 50.78% | 53.00% |
| pink 10dB | 2.71% | 2.43% | 3.07% |
| pink 5dB | 3.14% | 2.64% | 4.42% |
| pink 0dB | 5.56% | 3.71% | 8.35% |

- **Pink 잡음**: 순위 유지(2B > Nano > Whisper), 열화도 완만. 0dB에서도 2B는 +1.5%p에 그쳤다.
- **Babble(웅성거림)**: 10dB·5dB에서는 Nano가 제일 낮았고, Whisper는 5dB에서 24.32%로 무너졌다 (Cohere 두 모델 ~8%). 0dB에서는 세 모델 모두 50%대로 붕괴 — 목소리와 웅성거림이 동급이면 알아들을 수 없는 수준이다.
- 단서: 30클립 소표본이라 Nano vs 2B의 작은 차이(10dB에서 0.9%p)는 표본 오차 범위일 수 있다.
- **종합 판정**: 실사용(잡음 환경)에서는 Cohere 계열이 Whisper보다 강건하고, 특히 웅성거림에서 격차가 크다. Nano가 정확도·속도·잡음 강건성의 균형이 제일 좋다.

## Phase 3: Nano 홈서버 실측 (Ryzen 3 2200G, CPU fp32, 2026-12-08 16:33–16:36 KST)

- 동일 30클립(FLEURS ko, 380초). 설치 우여곡절: transformers[audio]가 CUDA 빌드 torchaudio를 끌어와 `libcudart.so.13` 오류로 1차 실패 → uv 재설치는 버전 동일로 교체 안 됨 → venv 재생성 후 CPU 인덱스에서 torch·torchaudio를 먼저 설치해 해결.
- **CER 2.35%** — 맥미니 MPS 결과와 동일. 정확도는 하드웨어를 따라가지 않는다(모델 그대로).
- **속도: RTFx 3.8x** (전사 wall 98.8초), 클립당 중앙값 3.07초. 맥미니 MPS 52.3x 대비 약 14배 느리다.
- 모델 로드 82.6초 — 첫 다운로드가 포함돼 있어 재로드는 더 빠를 것으로 추정(미측정).
- **판정**: WatchNote 비동기 전사 용도로는 쓸 만하다(실시간의 ~4배). 단, 같은 CPU에서 pyannote 화자분리를 함께 돌리면 전사 속도가 더 떨어지므로 순차 처리나 부하 분산이 필요하다.
