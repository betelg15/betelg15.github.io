---
title: "Gemini Helium 공개: 25개 에이전트의 게임 QA는 신제품이 아니라 시연이다"
date: 2026-12-21 12:50:00 +0900
slug: 2026-12-21-gemini-helium-parallel-game-qa
tags: ["AI", "Google", "Gemini", "게임 QA"]
summary: "Google은 고빈도 작업용 모델 Gemini Helium을 공개했다. WebGL2 게임 시연에서 Neon은 Helium 25개의 제보를 모아 버그 네 건을 수정했다."
---

Google이 **12월 18일** 공개한 신제품은 고빈도 요청과 반복 작업용 모델 **Gemini Helium**이다. 여러 에이전트가 게임을 테스트한 영상은 기존 개발 환경인 Antigravity에서 이 모델을 활용한 시연이다. 게임 QA 전용 제품을 따로 출시한 것은 아니다. [Google 공식 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

## 25개가 테스트하고, Neon이 결과를 정리했다

Google 공개 시연에서 Gemini Neon은 실행 중인 3D WebGL2 게임을 Helium 테스터 **25개**에 나눠 맡겼다. Neon이 각 보고서를 검토해 버그 **4건**을 고쳤고, 브라우저에서 수정 사항을 다시 확인했다고 Google은 설명한다. 25개는 병렬 테스터 수이지 발견한 버그 수가 아니다. 이 사례만으로 버그 탐지율, 사람 대비 비용, 다른 게임에서의 재현성을 알 수는 없다.

## 개발자가 보면 좋은 지표

게임 QA에 도입한다면 에이전트 수보다 **중복을 뺀 재현 가능한 결함 한 건당 비용**이 유용하다. 각 제보에 빌드 버전, 시작 상태, 입력 순서, 기대 결과와 관측 결과를 기록하고, 수정 전에는 같은 입력으로 실패하며 수정 뒤에는 통과하는지 확인한다. 여러 테스터가 같은 현상을 보고했다면 한 건으로 합산한다. 조작의 손맛이나 피로도는 이런 회귀 테스트와 별도로 실제 플레이어에게 확인해야 한다.

Google은 Helium을 Gemini API, AI Studio, Antigravity 등에 순차 제공한다고 밝혔다. 발표 시점 API 표준가는 입력 100만 토큰당 **1.50달러**, 출력 **7.50달러**였다. 이 단가에 25를 곱한 값이 시연 비용은 아니다. 호출별 토큰 사용량과 조정 모델 비용을 알아야 전체 비용을 산출할 수 있다.
