---
title: "Salesforce Koa Decisions Preview: Decision Index 81점, 속도는 과제별 차이"
summary: "12월 17일 Artificial Analysis 평가에서 Koa Decisions가 Decision Index v2.1 81점으로 1위를 기록했다. 프리뷰 모델의 평가 결과와 응답 속도 한계를 구분한다."
date: "2026-12-25 04:00:00 +0900"
slug: "2026-12-25-salesforce-koa-decisions-preview-index"
tags: [Salesforce, DecisionModel, AI, 벤치마크]
---

## 발표와 평가 시점

Salesforce가 최근 공식 X에서 소개한 Koa Decisions (Preview)의 Decision Index 1위는 12월 17일 Artificial Analysis가 발표한 평가 결과를 가리킨다. 모델 자체의 첫 소개는 11월 6일로, 이번 소식은 새 모델의 최초 공개가 아니라 외부 평가에서의 성적이다.

Koa Decisions는 일반적인 장문 답변 생성보다 제한된 선택지 중 분류 결과를 정하는 유형의 모델이다. Salesforce는 기존 HyperClassifier를 발전시켜 고객 문의 분류와 업무 흐름 선택 등 정형화된 업무에 활용한다고 설명한다.

## 발표된 수치

Artificial Analysis의 12월 17일 평가 글에서 Decision Index v2.1 종합 점수는 81이었다. 문서 정보 추출·판단 과제인 AA-Paperclip에서는 87점을 기록했다. 지수에 포함된 과제의 대표 처리 시간은 Koa 251ms, GLiDE v1.3 351ms, Gemini Decision 2 123ms였다.

하지만 연구 논문에 대한 판단 과제만 보면 Koa의 중앙값은 12.7초였다. 비교된 GLiDE v1.3은 3.3초, Gemini Decision 2는 0.5초였다. 따라서 종합 순위 1위가 모든 과제에서 가장 빠르다는 뜻은 아니다. 251ms를 모든 요청에 대한 응답 시간 보장으로 읽어서도 안 된다.

## 이용 범위와 해석

평가기관은 128K 문맥과 텍스트·이미지·오디오 입력을 모델 특성으로 기재했으며, Agentforce Labs API를 통해 제한된 무료 프리뷰로 제공된다고 밝혔다. 단, 모델의 지원 입력과 실제 API에서 지원되는 입력 형식은 구분해야 한다. 접근 요건과 정식 가격, SLA 및 실제 API 동작은 직접 확인하지 않았다.

기업 개발 관점에서는 분류 정확도뿐 아니라 잘못 분류한 요청을 어떻게 사람이 확인할 수 있는지, 처리 시간의 편차가 업무 경험에 어떤 영향을 주는지 평가할 필요가 있다. 제품 도입 결정에 단일 종합 점수만 사용하는 것은 충분하지 않다.

## 출처

- [Salesforce 공식 발표, 11월 6일](https://www.salesforce.com/news/stories/koa-decisions-salesforce-decision-models/)
- [Artificial Analysis 독립 평가, 12월 17일](https://artificialanalysis.ai/articles/salesforce-koa-decisions-preview/)
- [Salesforce 공식 X 게시물](https://x.com/salesforce/status/2136084587990122882)

수치는 평가 기관이 공개한 결과이며 자체 재측정하지 않았다.
