---
title: "OpenRouter Verified ZDR·TEE 공개: 저장하지 않는 것과 읽을 수 없는 것은 다르다"
date: "2026-12-22 23:00:00 +0900"
slug: 2026-12-22-openrouter-verified-zdr-tee-privacy-boundaries
summary: "Verified ZDR 127개 모델과 TEE 16개 모델을 발표했다. 별도 안전 보존 정책과 OpenRouter의 평문 처리 경계를 구분한다."
tags: [AI API, OpenRouter, Privacy, Confidential Computing]
---

OpenRouter는 12월 21일 Verified ZDR와 TEE 추론 엔드포인트를 함께 발표했다. 고객 데이터가 포함될 수 있는 AI SaaS를 개발할 때 두 기능의 보호 범위를 별도로 이해할 필요가 있다.

## Verified ZDR와 TEE의 차이

| 구분 | 발표 내용 | 주의할 점 |
| --- | --- | --- |
| Verified ZDR | 공개 첫날 127개 모델. 공급자의 데이터 무보존 약속에 검증 절차 추가 | 분기별 외부 감사 경로와 대형 공급자의 별도 보안 평가 경로가 있음 |
| Safety Retention | 악용 방지를 위한 제한적 보존 여부를 별도로 표시 | Verified ZDR 여부와는 독립적으로 확인해야 함 |
| TEE | 16개 모델, 4개 공급자에서 하드웨어 격리 추론 제공 | OpenRouter에서 추론 공급자까지 보호하는 방식이며 사용자 단말부터의 종단간 암호화는 아님 |

Verified ZDR는 단순한 계약상의 약속을 넘어 추론 경로의 저장·로깅 정책이 실제로 지켜지는지 검토하는 등 추가적인 검증을 요구한다. 감사 대상 공급자는 3개월마다 재검증하며, 대형 클라우드·모델 공급자에게는 별도 보안 평가 경로가 존재한다. 따라서 모든 Verified 공급자가 동일한 코드 감사를 받았다고 해석하면 안 된다.

## TEE가 제공하는 보호 범위

OpenRouter의 설명에 따르면 TEE는 검증된 하드웨어 환경에 요청을 암호화하여 보내고, 적격 엔드포인트가 없는 경우 일반 추론으로 자동 전환하지 않는다. 다만 OpenRouter 자체가 암호화하기 전 요청을 평문으로 처리한다는 점도 발표에서 명시했다. 하드웨어 검증은 실행 환경에 대한 근거이지, 애플리케이션의 모든 동작에 오류가 없다는 보장은 아니다.

## 가격과 서비스 설계

Verified ZDR 기능 자체는 모든 플랜에 제공된다. TEE에 OpenRouter 추가 수수료가 없다는 것은 추론 토큰이 공짜라는 뜻이 아니다. 공급자별 모델 단가가 적용되며 일반 엔드포인트보다 첫 응답이 느릴 수 있다.

기업용 제품에서는 이용 정책과 계약, 데이터 최소화, 자체 애플리케이션 로그의 보존 여부를 함께 검토해야 한다. 특히 기밀 정보가 기기 밖으로 나가면 안 되는 요구사항은 TEE와 별개로 판단해야 한다. 공급자별 정책과 지역 제한, 현행 모델 목록도 실제 요청 전에 확인할 필요가 있다. 이번 글은 공개 발표의 범위를 정리한 것이며 기능을 직접 시험하거나 감사한 결과는 아니다.

## 출처

- [Introducing Verified ZDR, OpenRouter (12월 21일)](https://openrouter.ai/blog/announcements/verified-zdr/)
- [Encrypted inference, OpenRouter (12월 21일)](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)
