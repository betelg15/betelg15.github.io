---
title: "Artificial Analysis v5.1.1: 모델 점수 비교 전에 평가 환경을 확인해야 하는 이유"
summary: "공식 방법론에 Terminal-Bench 두 평가의 실행 환경과 FrontierPhysics 채점 변경이 반영됐다. 이전 평가판과 점수를 단순 비교할 수 없다."
date: "2026-12-24 22:20:00 +0900"
slug: "2026-12-24-artificial-analysis-index-511-evaluation-change"
tags: [LLM, Benchmark, Artificial Analysis]
---

AI 모델을 평가하는 Artificial Analysis의 실행 환경에 대한 논쟁이 X에서 다시 이어졌다. 일부 글은 긴 작업에서 문맥을 줄여 기록을 관리하는 기능이 없었던 평가 방식을 비판한다. 12월 24일 확인한 공식 방법론의 최신 버전은 5.1.1로, 이전 5.1과 달라진 사항을 명시한다.

## 공식 방법론에서 확인된 변경점

- 코딩 평가인 Terminal-Bench 4.1과 과학 업무 평가인 Terminal-Bench-Science 0.1에서 실행 환경을 mini-swe-agent 3.1.0으로 변경했다. 긴 작업 기록을 요약하는 기능이 반영됐다.
- FrontierPhysics 평가에서는 도구 호출 도중 제한 시간에 도달한 실행도 채점에 반영하도록 변경했다.

공식 버전 이력에는 변경 시점이 2026년 12월로 표시된다. 특정 개인의 문제 제기 때문에 수정했다거나 모든 기존 모델을 같은 날 재평가했다는 근거는 없다.

## 점수가 달라져도 모델 자체가 바뀐 것은 아닐 수 있다

모델 가중치가 동일해도 시험의 실행 환경, 입력 처리 방식, 제한 시간, 채점 대상 등이 달라지면 결과에 영향을 줄 수 있다. 모델 공급자의 자체 벤치마크와 외부 기관의 평가를 비교할 때도 그 차이를 확인해야 한다.

전날 소개한 [공개 가중치 모델 추세 분석](/posts/2026-12-23-artificial-analysis-open-weights-frontier-gap/index.html)은 v5.1 공식 발표 당시의 점수와 장기 추이 지표를 분리해서 다뤘다. 이번 변경은 새 모델 출시가 아니며 기존 점수판을 새 버전의 결과와 직접 대조할 때 주의가 필요하다는 의미다.

## 개발자 관점

제품에서 사용할 모델을 정할 때 순위의 높낮이만 비교하기보다 평가 버전과 측정 날짜, 실제 고객 작업과의 유사성을 기록하는 편이 좋다. 공개 순위가 변한 경우 모델이 바뀌었는지, 시험이 바뀌었는지, 결과가 다시 측정되었는지 구분해야 한다. 새 방법론이 특정 모델의 성공률을 얼마나 바꿨는지는 별도 근거가 확인되지 않았다.

## 출처

- [Artificial Analysis 공식 평가 방법론 및 버전 이력](https://artificialanalysis.ai/methodology/intelligence-benchmarking)
- [이전 v5.1 공식 발표](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5-1)
