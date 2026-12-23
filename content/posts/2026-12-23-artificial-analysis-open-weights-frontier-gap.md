---
title: "Artificial Analysis: 미국 오픈 가중치 모델의 추격, 6개월 격차는 무엇을 뜻하나"
summary: "12월 23일 공유된 Progress Index 추세는 미국 공개 가중치 모델의 성능 격차가 줄었다고 설명한다. 최신 Intelligence Index 점수와 장기 추세 지표의 차이, 라이선스 조건을 확인했다."
date: "2026-12-23 20:10:00 +0900"
slug: "2026-12-23-artificial-analysis-open-weights-frontier-gap"
tags: [LLM, Benchmark, Open Weights]
---

공개 가중치 모델도 빠르게 발전하고 있다. 12월 23일 Artificial Analysis의 분석을 인용한 소식에서는 미국의 선두 공개 가중치 모델과 전체 최고 성능 모델 사이의 시간 격차가 5월 약 13개월에서 최근 약 6개월로 줄었다고 전했다. 이는 미래의 출시 시점을 예측한 것이 아니라, 과거 최고 점수에 도달하는 데 걸린 시간에 대한 해석이다.

## 두 지표는 다르다

Artificial Analysis의 [Progress Index v1](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index)은 서로 다른 시기에 실시된 평가 결과를 공통 척도에 맞춰 장기 변화를 추적한다. 문항반응이론으로 과제 난이도와 모델 역량을 함께 추정하며, 동일 모델이 여러 평가를 수행한 결과가 척도 연결에 활용된다. [국가별 그래프](https://artificialanalysis.ai/trends/)에서는 각국의 공개 가중치 모델 중 해당 시점의 최고 점수와 각 모델의 최고 점수 설정을 표시한다.

반면 [Intelligence Index v5.1](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)은 현재 모델을 고르는 용도로 9개 평가를 종합한다. 버전이 바뀌면 평가 과제도 바뀌므로 이전 버전과 점수를 그대로 비교할 수 없다.

## 12월 18일 공식 공개 점수

| 모델 | Intelligence Index v5.1 |
| --- | ---: |
| Claude Fable 5.2 (max) | 62 |
| Kimi K3.1 Pro | 43 |
| DeepSeek V4.1 Flash 1214 (max) | 38 |
| Mistral 5 Flash (max) | 37 |
| Amazon Ergo | 35 |

위 수치는 12월 18일 평가판 발표 자료의 스냅샷으로 최신 모델 전체를 재평가한 12월 23일 순위표는 아니다. 해당 발표는 선두 공개 가중치 모델 Kimi와 전체 선두 간 차이가 19점이라고 밝혔다. Kimi는 상업적 이용 제한이 있는 가중치이며, 당시 허용적인 이용 조건을 가진 공개 가중치 모델 중 최고 점수는 DeepSeek의 38점이었다. 가중치 공개는 자유로운 상업 이용이나 저렴한 실행을 보장하지 않는다.

## 해석할 때 주의할 점

13개월에서 6개월이라는 숫자는 장기 추세 분석의 추정치다. [원 발표](https://x.com/ArtificialAnlys/status/2135548220906598708)의 인용 요약과 공식 지표의 정의를 대조했지만 원 그래프의 데이터로 개월 수를 직접 재계산하지는 못했다. 최신 점수 차이가 절반이 되었다는 뜻도 아니다. 또한 전체 지표의 상대적 추세가 특정 서비스의 코딩, 검색, 한국어 처리, 비용, 지연시간에서 같은 차이로 나타난다고 볼 수 없다.

제품을 만들 때는 모델 사용 조건을 먼저 확인하고, 실제 고객 요청의 성공률, 응답 지연, 추론 자원, 처리 건당 비용을 같은 조건에서 비교하는 편이 타당하다. 모델을 선택하는 기준과 모델 산업의 추세를 읽는 기준을 구분해야 한다.

## 참고 자료

- [Artificial Analysis Progress Index 방법론](https://artificialanalysis.ai/methodology/progress-index)
- [Artificial Analysis AI Trends](https://artificialanalysis.ai/trends/)
- [Intelligence Index v5.1 공식 발표](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)
- [12월 23일 발표 인용 요약](https://agihunt.info/en/p/1a2a08a29be798d5b8d3204b6d9)
