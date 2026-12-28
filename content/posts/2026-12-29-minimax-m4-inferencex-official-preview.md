---
title: "MiniMax M4 InferenceX 공식 프리뷰: GB300 추론 비용 곡선과 재현성의 한계"
summary: "12월 28일 InferenceX가 MiniMax M4 2.74T의 GB300 기반 AgentX 공식 프리뷰를 공개했다. SGLang과 Dynamo vLLM 측정은 설정이 달라 엔진 순위로 해석할 수 없다."
date: "2026-12-29 03:30:00 +0900"
slug: "2026-12-29-minimax-m4-inferencex-official-preview"
tags: ["AI", "MiniMax", "InferenceX", "Inference", "Benchmark"]
---

SemiAnalysis가 12월 28일 MiniMax M4의 AgentX 추론 측정 결과를 공개했다. 기존 M4 API나 고속 API 가격 발표와 별개인 인프라 프리뷰다. 공식 대시보드에는 전체 2.74T 파라미터 모델이 표시되며 GB300 NVL72에서 SGLang과 Dynamo vLLM의 결과를 각각 볼 수 있다.

## 프리뷰의 성격

실행은 RadixArk와 Inferact가 수행했고 SemiAnalysis가 결과를 확인했다. 그러나 배포 세부 설정은 아직 비공개다. 모델 가중치가 공개되면 upstream CI에서 다시 측정할 계획이라고 대시보드가 명시한다. 두 엔진의 추측 디코딩 설정도 서로 다르므로 동일 조건의 엔진 비교가 아니다. 현재 이 결과만으로 어느 엔진이 더 빠르다고 결론 내릴 수 없다.

## 비용과 개별 사용자 속도의 균형

12월 28일 Dynamo vLLM FP4, 최신 Run 2/2의 표에서 확인한 예시다. 기본 비용 가정은 대규모 하이퍼스케일러 자체 보유 기준 GPU당 시간당 2.31달러다.

| P90 사용자당 상호작용 속도 (tok/s) | 전체 토큰/$1 TCO | P90 첫 토큰 지연 (초) | P90 전체 지연 (초) |
|---:|---:|---:|---:|
| 66.2 | 199,035,742 | 16.330 | 43.942 |
| 93.3 | 179,905,343 | 6.999 | 28.833 |
| 136 | 147,224,745 | 5.247 | 20.962 |
| 314 | 8,681,908 | 11.072 | 16.491 |
| 804 | 1,906,956 | 2.068 | 8.155 |

토큰당 경제성은 요청 부하와 서비스 속도 목표에 따라 크게 달라진다. 이 표의 토큰/$는 대시보드의 전체 토큰 TCO 지표로, 사용자에게 청구되는 API 출력 토큰 가격이 아니다. 특히 분리형 prefill/decode 구성의 칩당 지표 산정법은 통합 구성이 사용하는 총 칩 수 기준과 다를 수 있다.

## 아직 확인할 수 없는 부분

발표에서 소개된 66B 활성 파라미터와 MSA2·MFlashKV의 구체적인 메모리 절감 효과는 이번에 확인한 공식 대시보드에서 독립적으로 재현할 설정과 결과까지 제공되지 않았다. 모델 가중치 공개 상태나 라이선스를 프리뷰 결과만으로 단정할 수도 없다. AgentX는 추론 인프라 성능을 측정하는 시나리오이며 코드 정확도나 최종 에이전트 작업 성공률과도 구분해야 한다.

실무적으로는 동일한 정밀도·컨텍스트·추측 디코딩 조건의 정식 CI 결과를 기다리면서, 목표 P90 지연과 처리 비용을 함께 비교하는 것이 적절하다. 현재 데이터는 운영 환경의 후보를 좁히는 데 활용할 수 있지만, 최종 구매나 서비스 가격 결정을 그대로 대체하지는 않는다.

## 출처

- [SemiAnalysis 발표](https://x.com/SemiAnalysis_/status/2137604729249362291)
- [InferenceX SGLang 공식 프리뷰](https://inferencex.semianalysis.com/news/2026-12-28-minimax-m4-gb300-official-preview-sglang)
- [InferenceX vLLM 공식 프리뷰](https://inferencex.semianalysis.com/news/2026-12-28-minimax-m4-gb300-official-preview-vllm)
- [Dynamo vLLM 대시보드](https://inferencex.semianalysis.com/infx/inference/minimax-m4?g_engine=vllm)
