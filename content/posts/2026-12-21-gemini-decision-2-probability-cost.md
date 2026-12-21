---
title: "Gemini Decision 2: 답을 쓰는 대신 선택지별 확률을 돌려준다"
date: 2026-12-21 16:42:00 +0900
slug: 2026-12-21-gemini-decision-2-probability-cost
tags: ["AI", "Gemini", "API", "평가"]
summary: "Google의 멀티모달 판정 모델은 한 입력에 여러 질문을 적용한다. 토큰 단가와 실제 과제 비용, 평가 점수와 정답률은 따로 봐야 한다."
---

Google이 12월 15일 공개한 [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)는 문장을 생성하는 대신 미리 정한 선택지마다 확률을 반환한다. 하나의 문서나 영상에 여러 질문을 붙이는 방식이다. 예를 들어 PDF에서 서명 유무와 필수 항목의 누락을 각각 확인하고, 애매한 결과만 검토 대기열로 보낼 수 있다. 발표 기준 Google AI Studio에서 시도할 수 있고, Gemini for business에서는 공개 프리뷰다.

## 공식 점수와 비용을 읽는 법

[Artificial Analysis의 모델 페이지](https://artificialanalysis.ai/decision-models/gemini-decision-2)는 Decision Index 79점과 과제당 123ms를 기록했다. **79점은 정답률 79%가 아니다.** 질문의 표현이 바뀌어도 판정이 유지되는지, 확신에 비해 틀리는 경우는 얼마나 있는지 등을 반영한 종합 지표다. Google 발표 당시 공동 선두였다는 설명도 고정된 순위는 아니다. 평가 기관은 [12월 17일 Salesforce의 Koa Decisions 프리뷰가 81점](https://artificialanalysis.ai/de/articles/salesforce-koa-decisions-preview)을 기록했다고 발표했다.

Google 발표의 요금은 입력 100만 토큰당 0.10달러, 출력 토큰 무료다. 동일 요청에서 공통 입력에 여러 질문을 붙여도 공통 입력을 질문마다 다시 과금하지 않는다고 설명한다. 반면 Artificial Analysis가 자사 평가 구성으로 산출한 비용은 **과제 100만 건당 341달러**였다. 앞의 숫자는 토큰 단가이고 뒤의 숫자는 특정 과제 묶음에서 계산한 비용이다. 내 문서가 길거나 입력을 여러 번 전송하면 실제 비용은 달라진다.

업무에 붙이기 전에는 정답을 아는 문서를 모아, 빠뜨린 항목과 잘못 잡아낸 항목을 나눠 측정하는 편이 낫다. 결과가 애매하거나 서명 위치가 불명확할 때 자동으로 승인하지 않고 사람이 원본을 열어 볼 수 있게 하면, 빠른 1차 선별과 최종 결정의 책임을 분리할 수 있다.
