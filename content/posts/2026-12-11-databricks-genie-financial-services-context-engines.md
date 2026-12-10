---
title: "Databricks 금융용 Genie 출시: 사내 지표 정의와 데이터 출처를 연결한다"
slug: "databricks-genie-financial-services-context-engines"
date: 2026-12-11T04:10:00+09:00
draft: false
tags: ["Databricks","AI 에이전트","데이터 거버넌스"]
summary: "다섯 가지 금융 업무용 Context Engine을 공개했다. 조직별 지표 매핑과 검증이 도입의 핵심이다."
---

Databricks가 12월 10일 Genie for Financial Services를 출시했다. 신용 위험, 재무·자금 관리, 자금세탁방지, 보험 인수, 투자 리서치를 대상으로 다섯 가지 Context Engine을 제공한다. 각 패키지에는 업무 용어와 지표의 기본 정의, 도메인 지식, 에이전트, 벤치마크 질문이 들어 있다.

## 같은 이름의 지표라도 회사마다 정의가 다르다

예를 들어 순이자마진을 조회할 때 어떤 원장과 기간을 쓰는지, 어떤 항목을 분모에서 제외하는지는 회사가 정해야 한다. Genie Code의 설치 스킬은 패키지 정의를 실제 데이터에 연결하는 작업을 돕고, 제품은 Unity Catalog의 원천 데이터로 답변을 추적할 수 있게 한다. 기존에 계약한 외부 금융 데이터도 연동할 수 있지만 제품을 도입하면 공급자 데이터 사용권이 자동으로 생긴다고 볼 수는 없다.

첫 적용은 기존 산출물이 있는 내부 조회가 적합하다. 같은 질문을 기준일과 권한이 다른 계정으로 각각 확인하고, 원장 숫자와 출처가 맞는지 점검할 수 있다. 답변 근거를 추적할 수 있다는 설명이 감독기관 검증이나 의사결정 정확성을 대신하지는 않는다.

출처: [Databricks 기술 블로그](https://www.databricks.com/blog/genie-for-financial-services), [공식 출시 발표](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-genie-financial-services).
