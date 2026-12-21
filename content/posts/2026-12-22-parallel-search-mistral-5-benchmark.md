---
title: "Parallel 검색 벤치마크: Mistral 5 Flash 81.2점, Nano는 검색 효과가 가장 컸다"
date: 2026-12-22 01:54:00 +0900
slug: "2026-12-22-parallel-search-mistral-5-benchmark"
tags: ["Parallel", "Mistral", "웹 검색", "벤치마크"]
summary: "동일한 검색 도구를 붙인 평가에서 Flash는 최고점, Nano는 가장 큰 점수 상승을 기록했다. 모델 자체의 성능 순위와는 다르다."
---

Parallel이 12월 18일 갱신한 검색 능력 순위에서 **Mistral 5 Flash**가 검색을 붙였을 때 81.2점으로 표의 최상단에 올랐다. **Mistral 5 Nano**는 78.8점으로 5위였지만, 검색을 사용하지 않은 조건의 21.9점에서 56.9점 올라 공개 표에서 상승폭이 가장 컸다. Flash의 검색 없는 점수는 29.5점이었다.

## 무엇을 시험했나

Parallel은 DSQA, HLE, 자체 기업 리서치 문항 WISER에서 모델당 각 100문항을 평가했다. 검색 조건에서는 Parallel Search Fast와 Extract를 제공하고 도구 예산을 고정했다. 코드를 실행할 수는 없었다. DSQA의 F1, HLE와 WISER의 정확도를 같은 비중으로 합산했다. **81.2는 서로 다른 세 지표를 합친 점수이며 단일 정답률이 아니다.** 공식 방법론도 신뢰구간이 겹치면 두 모델을 통계적으로 구분할 수 없다고 명시한다. Flash 81.2와 표의 2위 Claude Fable 5.2의 81.0을 보고 확실한 우열이 검증됐다고 보기 어렵다.

## 서비스에 적용할 때

표의 비용은 Flash 1,000과제당 45달러, Nano 31.3달러다. 평가에서 계산한 모델 추론 및 검색·추출 비용으로, 실제 서비스 청구액은 아니다. 채점 비용은 제외되며 일부 복구 시도는 기록에 빠질 수 있다. 이 결과를 제품에 적용하려면 모델에 붙일 실제 검색 도구를 고정하고, 업무 질문에서 답변뿐 아니라 출처 정확성, 지연, 재시도 비용까지 나란히 비교하는 편이 낫다.

## 출처

- [Parallel Search Capability Leaderboard와 평가 방법](https://parallel.ai/leaderboard)
- [Parallel의 결과 공유](https://x.com/p0/status/2135028841848746256)
