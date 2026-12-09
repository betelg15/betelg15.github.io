---
title: "Tinker Serving 공개 베타: 학습한 LoRA 체크포인트를 운영 API로 제공"
date: 2026-12-10T05:10:25+09:00
slug: tinker-serving-public-beta-hosted-checkpoints
tags: [Tinker, ThinkingMachinesLab, LoRA, 추론]
draft: false
---

Thinking Machines Lab이 [Tinker Serving 공개 베타](https://thinkingmachines.ai/news/tinker-serving/)를 시작했다. Tinker로 학습한 체크포인트를 외부로 내보내거나, 가중치를 합치고 별도 추론 서버를 운영하지 않아도 운영 트래픽에 쓸 수 있다. 회사는 대기자 명단 없이 기존 Tinker API 키를 사용할 수 있다고 밝혔다.

## 학습과 같은 베이스 모델에서 LoRA를 실행

[공식 문서](https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/)에 따르면 체크포인트는 학습 때와 같은 베이스 모델의 LoRA로 실행된다. OpenAI 호환 API와 Anthropic 호환 Messages API를 제공하며, 전용 SDK는 토큰 단위 스트리밍과 로그확률을 제공한다. 베타 지원 모델에는 Inkling 2 Small·Mini, GLM-5.3 계열, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, Qwen4-35B-A3B가 포함된다.

별도 추론 엔드포인트와 미리 확보한 용량을 써서 학습 트래픽 급증의 영향을 줄이는 설계다. 다만 발표에 나온 99.9%는 베타 기간 가동률 목표이지 달성 실적이나 보장치가 아니다. 기본 동시 요청 제한이 있고 문서상 운영 지역은 미국이다. 토큰 단위 과금, 모델별 지원 기능, 안전 검토로 표시된 요청의 보관 예외를 운영 전 확인해야 한다.
