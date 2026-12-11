---
title: "OpenRouter, 조사·이미지·구현을 세 모델에 나눈 랜딩페이지 레시피 공개"
date: 2026-12-12T02:00:00+09:00
tags: ["OpenRouter","MCP","Frontend"]
summary: "어느 모델이 무슨 산출물을 만들었는지 명시한 개발 예제로, 단일 모델 대비 벤치마크는 아니다."
draft: false
---

OpenRouter가 MCP로 제품 랜딩페이지를 만드는 다중 모델 예제를 공개했다. Gemini 4 Neon이 조사와 문구를, Nano Banana 3가 투명 제품 이미지를, Claude Fable 5.2와 OpenDesign MCP가 화면 설계와 구현을 담당한다.

공개 샘플에서 조명·재질 상태를 바꿔도 카메라 각도가 유지되는 투명 WebP 다섯 장의 합계는 184KB다. 페이지는 이 이미지들을 써서 조명 온도 조절과 분해 보기를 표현한다. 이 숫자는 해당 결과물의 전송 파일 크기이지 모델 호출 비용이나 생성 시간이 아니다.

같은 레시피를 적용한다면 조사 근거, 이미지 구성, 구현 검수를 단계별로 남겨 문제가 생긴 부분만 다시 돌리는 데 의미가 있다. 예제는 단일 모델 대비 비용이나 품질의 우위를 실험으로 입증한 것은 아니다.

- [OpenRouter 공식 레시피](https://openrouter.ai/docs/cookbook/design-and-frontend/multi-model-landing-page)
