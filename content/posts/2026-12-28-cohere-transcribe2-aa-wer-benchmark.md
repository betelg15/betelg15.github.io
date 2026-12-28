---
title: "Cohere Transcribe 2 독립 평가: AA-WER 2.29%와 Nano의 비용 차이"
summary: "12월 28일 Artificial Analysis가 공개 가중치 음성인식 순위를 안내했다. OpenRouter 배치 API에서 얻은 단어 오류율, 속도, 비용은 로컬 실행 및 한국어 실측과 별개다."
date: "2026-12-28 16:00:00 +0900"
slug: "2026-12-28-cohere-transcribe2-aa-wer-benchmark"
tags: ["AI", "ASR", "Benchmark", "Cohere"]
---

## 새 소식은 모델 출시가 아니라 독립 비교 결과

12월 초에 공개된 Cohere Transcribe 2에 대해 12월 28일 Artificial Analysis가 자체 음성인식 평가 결과를 소개했다. 공식 비스트리밍 순위에서 공개 가중치 모델 20종 중 Salesforce SOV-Transcribe-1의 AA-WER 2.17%에 이어 Transcribe 2가 2.29%로 두 번째다. 이는 독립 평가 기관의 해당 날짜 집계이며, SOV와의 0.12%p 차이가 통계적으로 유의하다는 사실까지 확인한 것은 아니다.

## 같은 제공자의 두 모델 비교

| 모델 | AA-WER | 속도 계수 중앙값 | 1,000분당 예상 비용 |
| --- | ---: | ---: | ---: |
| Cohere Transcribe 2 | 2.29% | 293.9× | $1.50 |
| Cohere Transcribe 2 Nano | 2.80% | 376.1× | $0.48 |

12월 28일 확인한 Artificial Analysis의 OpenRouter API 측정값이다. Nano는 같은 지표에서 오류율이 0.51%p 높지만 표시된 비용은 약 68% 낮다. 60분의 음성을 단순히 단가로 환산하면 각각 약 0.09달러와 0.0288달러다. 실제 청구 정책이나 네트워크 처리 비용, 서비스의 최소 청구 조건은 별도로 확인해야 한다. 450M 파라미터 Nano는 로컬 실행 선택지도 제공하지만 위 표는 GPU 한 장이나 Mac에서 측정한 결과가 아니다.

## 평가 조건과 제한

AA-WER v2.2는 약 8시간의 평가 음성에서 AA-AgentTalk 50%, VoxPopuli 25%, Earnings22 25%를 합산한다. 이 평가에서는 긴 Earnings22 녹음 일부를 두 Cohere 모델의 처리 조건에 맞춰 약 9분으로 나눈다. 오류율은 기준 전사에 대한 단어의 누락·삽입·치환을 반영하며, 단순히 100에서 빼서 모든 한국어 문장의 정확도라고 해석할 수 없다.

속도 계수는 10분짜리 음성의 처리량을 측정한 최근 7일 중앙값이다. 실시간 대화에서 발화 종료 후 얼마나 빨리 자막이 확정되는지와는 다른 지표다. 순위에 표시된 모델별 제공 환경, 파일 길이, 텍스트 정규화도 결과에 영향을 준다.

## 실제 제품에서 확인할 것

음성 메모처럼 사후 확인할 수 있는 작업이라면 Nano의 비용과 처리량이 매력적일 수 있다. 회의록·업무 입력처럼 숫자와 고유명사 오류가 비용에 영향을 주는 경우에는 한국어 실사용 음성으로 별도 평가하고 숫자·단위·이름 오류 및 수정에 걸리는 시간을 함께 확인해야 한다. 긴 파일의 타임스탬프와 화자 구분 요구도 별도다. 이 글은 공개 평가를 검토한 것으로 API 호출이나 로컬 재현 테스트를 하지 않았다.

## 출처

- [Artificial Analysis 비스트리밍 STT 순위](https://artificialanalysis.ai/speech-to-text/non-streaming/)
- [AA-WER 평가 방법](https://artificialanalysis.ai/methodology/speech-to-text)
- [Cohere 모델 발표와 자체 평가](https://cohere.com/blog/transcribe-2)
- [평가기관의 X 소개](https://x.com/ArtificialAnlys/status/2137424155503218836)
