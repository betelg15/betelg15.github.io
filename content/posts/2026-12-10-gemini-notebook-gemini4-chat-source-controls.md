---
title: "Gemini Notebook에 Gemini 4 적용: 유료 채팅 개선과 웹 검색 끄기"
date: 2026-12-10T17:11:26+09:00
slug: "gemini-notebook-gemini4-chat-source-controls"
tags: ["Google", "Gemini Notebook", "문서 검색", "Gemini 4"]
draft: false
---

Google이 Gemini Notebook 채팅에 Gemini 4 추론 모델을 적용했다. **채팅 품질과 속도 개선은 Google AI 구독자**에게 순차 배포되고, **웹 검색을 끄는 설정은 모든 사용자**가 사용할 수 있다. 웹 검색을 끄면 올려 둔 문서만 답변의 출처로 사용하므로, 회의록이나 계약서처럼 외부 자료가 섞이면 안 되는 질문에 유용하다.

## 93%는 오류가 줄어든 비율이다

Google의 NotebookBench 평가에서 Gemini 4 응답은 Gemini 3보다 약 10번 중 9번 더 선호됐고, 환각으로 분류된 오류는 93% 줄었다. 모든 답변이 93% 정확하다거나 모든 주제에서 오류가 같은 비율로 줄었다는 뜻은 아니다. Google은 일반 답변 완료가 13%, 복잡한 질문 완료가 33% 이상 빨라졌다고 설명했다. 빠른 후속 질문을 별도 경로로 처리하는 Gemini Decisions API는 향후 몇 주 안에 제공할 예정이라 이번 속도 수치와 구분해야 한다.

실제로 써 볼 때는 답변만 읽기보다 인용을 눌러 원문의 문장과 수치를 확인해 보자. 같은 질문에서 웹 검색을 켜고 끈 답변을 나란히 보면, 외부 맥락이 필요한 조사와 내부 자료로만 판단해야 하는 작업을 구분하기 쉽다.

[Google 공식 발표와 평가 조건](https://blog.google/innovation-and-ai/products/gemini-notebook/better-quality-speed-gemini-notebook/)
