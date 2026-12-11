---
title: "Inworld, Inkling 2 Mini를 100만 토큰 컨텍스트의 API로 제공"
date: 2026-12-12T04:20:00+09:00
tags: ["Inworld","Inkling","LLM API"]
summary: "Inworld의 모델 표는 입력 100만 토큰당 $0.075, 출력 $0.30으로 안내한다."
draft: false
---

Inworld가 Thinking Machines의 Inkling 2 Mini를 자사 추론 API에 추가했다. 이번에 새로 열린 것은 Inworld의 호스팅 경로다. 모델 자체의 발표와는 별개다. 모델 ID는 inworld/models/inkling-2-mini이며 공식 표의 컨텍스트 한도는 100만 토큰이다.

## 과금과 입력 범위

문서의 100만 토큰당 표기 가격은 입력 $0.075, 출력 $0.30, 캐시 입력 $0.015다. 캐시 입력 요금은 캐시가 적용된 토큰에만 해당하므로, 실제 호출의 비용은 요청 패턴과 출력 길이에 따라 달라진다. API 페이지는 텍스트·파일 입력과 텍스트 출력을 표시한다. 컨텍스트 한도와 출력 한도, 긴 문서의 정확도는 서로 다른 지표다.

기존 에이전트에서 모델을 바꾼다면 같은 태스크를 여러 번 실행해 도구 호출 성공률과 완료된 작업당 비용을 비교하는 편이 낫다. 긴 입력을 받아들인다고 해서 모든 정보를 같은 품질로 활용하거나 동일한 응답시간을 보장하는 것은 아니다.

- [Inworld 공식 모델 사양·요금](https://inworld.ai/models/inworld-models-inkling-2-mini)
- [Inworld 모델 카탈로그](https://inworld.ai/models)
