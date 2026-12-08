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
