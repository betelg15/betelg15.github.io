---
title: "Southwest의 Agentforce 하루 2만 건: 50% 자체 처리와 실제 해결은 어떻게 다른가"
summary: "Salesforce가 항공사 상담 에이전트의 일일 상호작용과 자체 처리 수치를 공개했다. 세션 해결률·이관률과 구분해 읽어야 한다."
date: "2026-12-23 06:30:00 +0900"
slug: "2026-12-23-salesforce-southwest-agentforce-containment-metrics"
tags: [AI Agent, Salesforce, Observability, FDE]
---

Salesforce는 12월 22일 공식 X에서 미국 항공사 Southwest의 Agentforce 운영 지표를 소개했다. 하루 약 2만 건의 상호작용 중 약 50%가 에이전트 안에서 답변·처리된다는 설명이다. 항공 예약·상담처럼 정확한 절차가 중요한 업무에서 모델의 생성 응답뿐 아니라 규칙 및 운영 관측을 병행한 사례다.

## 수치가 의미하는 것

| 항목 | 공개 수치 또는 상태 |
| --- | --- |
| 일일 Agentforce 상호작용 | 약 20,000건 |
| 에이전트 내 응답 및 처리 | 약 50% |
| 평가 기간, 중복 이용자, 세션별 분모 | 게시물에서 미공개 |
| 완전 해결률, 재문의율, 실제 운영 비용 | 이번 발표에서 미공개 |

이 수치를 고객 1만 명이 매일 상담을 완전히 해결했다는 뜻으로 바꿔 읽으면 안 된다. Salesforce의 공식 지표 문서는 상호작용을 대화의 턴 단위로 집계하고, 세션의 주요 요청을 대부분 또는 완전히 해결하면서 이관되지 않은 경우를 별도 deflection 지표로 정의한다. 완전 해결만 집계하는 task resolution rate와도 구분한다. X 발표에서 말한 containment가 이 특정 공식 지표와 일치하는지는 밝혀지지 않았다.

## 운영 설계의 핵심

10월 13일 고객 사례에서 Southwest는 Agent Script로 업무 절차를 명시하고, Observability와 Testing Center로 실제 대화의 품질과 위험을 확인한다고 설명했다. Salesforce FDE가 도입에 참여했지만 고객사가 개발 과정의 주도권을 유지했다는 점도 소개한다.

기업용 에이전트를 평가할 때 단순 응답량에 더해 상담 이관, 재문의, 요청 완전 해결, 잘못된 작업 수행 여부 등을 서로 구분해 보는 것이 타당하다. 이번 자료는 공급사의 운영 사례 공개이며, 독립 감사나 다른 항공사의 일반적 성과를 입증하는 벤치마크는 아니다.

## 출처

- [Salesforce 공식 X 발표](https://x.com/salesforce/status/2135465515992707437)
- [Salesforce Southwest 고객 사례, 2026년 10월 13일](https://www.salesforce.com/customer-stories/southwest-airlines/agentic-self-service/)
- [Salesforce Agentforce Observability 공식 지표 정의](https://help.salesforce.com/s/articleView?id=ai.generative_ai_agent_analytics_measure_formulas.htm&language=en_US&type=5)
