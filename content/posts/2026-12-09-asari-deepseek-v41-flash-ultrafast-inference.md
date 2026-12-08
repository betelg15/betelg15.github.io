---
title: "Asari AI, DeepSeek V4.1 Flash 고속 추론 서비스 공개"
date: 2026-12-09T06:42:28+09:00
slug: asari-deepseek-v41-flash-ultrafast-inference
tags: ["Asari AI","DeepSeek","추론"]
draft: false
---

Asari AI가 기존 DeepSeek V4.1 Flash를 호스팅하는 고속 추론 서비스를 공개했다. 새 DeepSeek 가중치가 아니라, 같은 모델을 빠르게 구동하도록 최적화한 서버리스 제공 경로다.

[제품 페이지](https://asari.ai/#offering)는 AgentX에서 사용자당 초당 500토큰 이상을 표시한다. 지표는 요청 시작부터 완료까지의 시간을 반영하는 정규화된 응답 속도다. 출시 게시물의 **최대 1,400토큰/초**와는 같은 수치가 아니며, [요금 안내](https://asari.ai/pricing)에도 별도의 속도 표기가 있었다. 최대치의 동일 측정 조건이나 일반 요청에서의 재현은 확인되지 않았다.

공개 서버리스 단가는 100만 토큰당 입력 0.35달러, 캐시된 입력 0.007달러, 출력 1.40달러다. 코딩 에이전트에 붙이는 경우에는 짧은 프롬프트에서 나타나는 최고 속도보다 실제 작업 길이에서 첫 응답과 전체 완료가 얼마나 빨라지는지, 캐시 적중률이 달라질 때 과제당 비용이 어떻게 변하는지 보는 편이 낫다.

출처: [Asari AI 서비스 소개](https://asari.ai/#offering) · [Asari AI 요금](https://asari.ai/pricing)
