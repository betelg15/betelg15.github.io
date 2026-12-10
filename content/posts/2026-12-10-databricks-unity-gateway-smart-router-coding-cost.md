---
title: "Databricks Smart Router: 코딩 에이전트 운영비를 줄인 모델 라우팅"
date: 2026-12-10T15:03:01+09:00
slug: databricks-unity-gateway-smart-router-coding-cost
tags: [AI, Databricks, 모델 라우팅]
draft: false
---

Databricks가 Unity Gateway의 **Smart Router**를 공개했습니다. 코딩 에이전트가 매번 같은 대형 모델을 호출하는 대신, 팀이 허용한 모델 중에서 작업에 맞는 모델을 선택합니다. Databricks는 Claude Code와 Codex를 연결해 평가했습니다.

## 94%와 50%는 다른 수치

사내 코딩 벤치마크에서는 비교 대상 Opus 5.5보다 **과제당 비용이 94% 낮았다**고 밝혔습니다. 반면 **최대 50%**는 실제 운영에서 나온 절감 폭입니다. 약 800명의 엔지니어가 2주 동안 라우팅을 켠 주와 끈 주를 각각 경험한 실험에서, 긴 세션은 비용이 약 절반 줄었고 일반적인 대화형 세션은 3분의 1 이상 줄었다고 보고했습니다. 평가한 품질·생산성 지표에서는 하락이 관찰되지 않았다는 결과입니다. 모두 공급사의 실험이며 다른 팀에서도 같은 폭으로 절감된다는 보장은 아닙니다.

## 토큰 가격보다 끝낸 작업당 비용을 볼 것

게이트웨이를 운영한다면 먼저 허용된 모델만 넣고, 기존 고정 모델과 비교해 **성공한 과제 한 건당 총비용**과 재시도, 응답 지연, 사람의 수정 여부를 함께 보는 편이 좋습니다. 토큰 가격이 낮아도 실패 후 반복 호출이 늘면 실제 비용은 높아질 수 있습니다. 워크스페이스·지역별 이용 가능 여부와 과금은 도입 전에 별도로 확인해야 합니다.

출처: [Databricks 엔지니어링 발표](https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router).
