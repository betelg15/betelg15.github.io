---
title: "Vercel AI Gateway에서 Claude Opus 5.6 배치 추론: 절반의 토큰 단가와 24시간 처리 창"
summary: "12월 22일 공개 가이드는 Opus 5.6의 비동기 배치 요금을 입력 2달러·출력 10달러(백만 토큰)로 안내한다. 즉시 응답, 데이터 무보존과는 양립하지 않을 수 있다."
date: "2026-12-23 09:04:00 +0900"
slug: "2026-12-23-vercel-ai-gateway-opus56-batch-pricing"
tags: [LLM, API, Vercel, Claude, Backend]
---

Vercel의 AI Gateway를 통해 Claude Opus 5.6을 호출할 때 대량의 비실시간 작업을 배치로 보내면 토큰 단가를 낮출 수 있다. 12월 22일 공개된 [Opus 5.6 활용 가이드](https://vercel.com/i/build-with-claude-opus-5-6)는 배치 처리 지원을 모델 출시 시점부터 제공한다고 설명한다. 배치 기능 자체는 12월 8일 이전에도 문서화된 베타로, 이번에 처음 등장한 기능은 아니다.

## 확인된 비용과 처리 방식

공식 가이드의 배치 단가는 백만 입력 토큰당 2달러, 백만 출력 토큰당 10달러다. 일반 단가(각각 4달러, 20달러)의 절반이다. 예를 들어 입력 100만·출력 20만 토큰을 모두 처리한다면 일반 단가 기준 8달러, 배치 기준 4달러다. 캐시·지역별 요율·재시도 등 실제 과금 변수를 제외한 단순 비교다.

[배치 처리 문서](https://changelog.vercel.com/docs/ai-gateway/models-and-providers/batch-processing)에 따르면 한 배치에는 동일 모델의 요청을 최대 1,000개까지 넣을 수 있다. 제공자 고유의 배치 API로 전달하며 완료 상태는 최대 24시간 이내에 도달한다. 모든 요청이 성공하거나 반드시 24시간을 기다려야 한다는 의미는 아니다. AI SDK는 상태 조회 또는 완료 웹훅을 사용할 수 있고, Anthropic Messages 방식은 상태를 조회하고 결과를 읽는다. 결과 순서가 요청 순서와 다를 수 있어 요청별 ID로 연결해야 한다.

## 개발자 관점

일괄 문서 요약, 분류, 번역처럼 사용자에게 즉시 답할 필요가 없는 작업에 적합하다. 배치 식별자, 원본 작업 ID, 개별 처리 결과를 내부 저장소에 분리하면 재시도와 중복 처리 관리를 하기 쉽다. 대화형 고객 서비스와 배치 파이프라인을 동일한 지연시간 목표로 운영할 필요는 없다.

단, 모든 모델이 배치를 지원하는 것은 아니며 AI SDK의 관련 함수는 아직 실험적이다. 또한 [Zero Data Retention 문서](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)는 제공자가 배치 처리 동안 입력과 결과를 보관하므로 무보존 정책이 적용된 배치 요청을 거절한다고 명시한다. 개인·기밀 데이터가 포함된 업무는 가격보다 먼저 데이터 처리 조건을 검토해야 한다.

이번 글은 공식 문서의 기능과 요금을 확인한 것이며, 직접 부하 시험을 수행하거나 실제 업무 비용이 절반으로 줄었다고 확인한 것은 아니다.

## 출처

- [Vercel: What you can build with Claude Opus 5.6](https://vercel.com/i/build-with-claude-opus-5-6)
- [Vercel AI Gateway: Batch Processing](https://changelog.vercel.com/docs/ai-gateway/models-and-providers/batch-processing)
- [Vercel AI Gateway: Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr)
