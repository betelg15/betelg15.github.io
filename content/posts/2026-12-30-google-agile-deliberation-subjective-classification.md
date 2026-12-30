---
title: "Google Agile Deliberation: 애매한 이미지 분류 기준을 사람과 AI가 함께 다듬는 방법"
summary: "12월 30일 Google AI가 다시 소개한 연구를 원 논문과 공식 연구 블로그로 확인했다. 18회의 사용자 실험에서 자동 기준 분해와 수동 프롬프트 수정 대비 F1 개선이 보고됐다."
date: "2026-12-30 18:10:00 +0900"
slug: "2026-12-30-google-agile-deliberation-subjective-classification"
tags: ["AI", "Google Research", "VLM", "Human-in-the-loop", "UX"]
---

## 팩트 체크: 신규 모델 출시가 아니라 연구 재소개

12월 30일 [Google AI의 X 게시물](https://x.com/GoogleAI/status/2137940655716356180)은 주관적인 시각 개념을 분류하는 Agile Deliberation을 소개했다. [공식 연구 블로그](https://research.google/blog/agile-deliberation-how-ai-helps-humans-define-the-gray-areas/)는 2026년 11월 4일자이며, [논문](https://arxiv.org/abs/2512.10821)의 초판은 2025년 12월 11일, 개정판은 2026년 4월 4일이다. 최신 모델을 새로 발표한 소식이 아니라 CVPR 2026 연구를 다시 살펴볼 계기다.

## 핵심 아이디어

예를 들어 사용자마다 '마음에 드는 인테리어'의 기준이 다르다. 처음부터 완전한 프롬프트를 만들기보다, 포함할 유형과 제외할 유형을 작은 개념으로 나눈 뒤 판단하기 어려운 예시를 검토한다. 예시를 보고 사람이 판단을 수정하면 시스템이 분류 지침을 갱신한다. 모델이 알아서 선호를 확정하는 방식과 달리, 결정권은 사용자에게 남긴다.

## 실험 결과와 한계

논문 초록은 90분씩 진행한 18회의 실제 사용자 세션에서 자동 개념 분해 기준선 대비 F1 7.5%, 수동 숙고 대비 3% 초과 개선을 보고한다. F1은 정밀도와 재현율을 함께 고려하는 지표다. 연구 참여자는 수동 방식보다 낮은 인지 부담도 보고했다. 실험은 제한된 주관적 이미지 분류 과제를 대상으로 했으므로 모든 이미지 분류 문제에서 동일한 개선을 보장하지 않는다. 이 글에서 별도 재현 실험은 수행하지 않았다.

## 제품 개발에 적용한다면

개인별 시각 취향을 반영하는 이미지 정리 도구에는 다음 검증 방식을 고려할 만하다.

- 초기 지침과 변경 이력을 별도로 보관한다.
- 확신이 낮은 사례뿐 아니라 서로 다른 해석이 가능한 사례를 함께 보여 준다.
- 사용자가 기준을 수정할 때 기존에 올바르게 처리한 예시도 고정된 검증 세트에서 다시 평가한다.
- 기준 조정 전후의 F1, 검토 시간, 수정 횟수를 함께 측정한다.

단순한 분류 정확도 개선만으로 제품이 쉬워졌다고 단정할 수 없다. 여러 사용자의 선호를 한 기준으로 합치기보다 개인별 기준과 명확한 확인 절차를 두는 편이 적합한지 실제 사용성 실험으로 확인해야 한다.

## 출처

- [Google AI X 게시물, 2026-12-30](https://x.com/GoogleAI/status/2137940655716356180)
- [Google Research, 2026-11-04](https://research.google/blog/agile-deliberation-how-ai-helps-humans-define-the-gray-areas/)
- [Wang et al., Agile Deliberation: Concept Deliberation for Subjective Visual Classification, CVPR 2026](https://arxiv.org/abs/2512.10821)
