---
title: "OpenRouter, 미국 리전에서 Auto와 Auto Code 모델 자동 선택 지원"
date: "2026-12-22 04:53:00 +0900"
slug: "2026-12-22-openrouter-us-region-auto-model-routing"
tags: ["AI","OpenRouter","LLM","데이터 리전"]
summary: "미국 내 모델 자동 선택과 데이터 위치 보장의 경계를 구분했다."
---

OpenRouter가 [공식 발표](https://x.com/OpenRouter/status/2135095482070577561)를 통해 미국 리전용 API에서 범용 자동 선택기 openrouter/auto와 코딩용 openrouter/auto-code를 지원한다고 밝혔다. 두 자동 선택기가 처음 출시된 것이 아니라, 기존 기능에 **미국 리전 내 처리** 옵션이 더해진 것이다. 리전 라우팅은 Business·Enterprise 플랜에서 사용할 수 있다.

## 자동 선택과 지역 제한이 만나는 지점

요청을 미국 전용 주소로 보내면 라우터의 모델 선택 단계도 미국에서 실행되고, 공유 공급자 후보도 미국 리전으로 제한된다. 지정 조건을 만족하는 엔드포인트가 없으면 다른 리전으로 조용히 우회하지 않고 오류를 반환한다. 기존 글로벌 주소를 그대로 두고 모델 이름만 바꾸는 것은 미국 리전 라우팅을 사용한 것이 아니다.

## 어디까지 보장하나

미국 리전 안에서 모델을 자동 선택하는 것과 모든 운영 데이터가 미국에만 남는 것은 별개다. 공식 문서는 프롬프트·응답 처리와 계정·청구 같은 운영 기록을 구분한다. 자체 공급자 키나 연결한 관측 도구의 데이터 위치도 별도로 점검해야 한다. 도입할 때는 미국 리전에서 요청 조건에 맞는 모델이 없을 경우 애플리케이션이 오류를 어떻게 다룰지 먼저 확인하는 편이 좋다.

- [OpenRouter 리전 라우팅 문서](https://openrouter.ai/docs/guides/features/in-region-routing)
- [Auto와 Auto Code 출시 안내](https://openrouter.ai/blog/announcements/auto-and-auto-code-routers/)
