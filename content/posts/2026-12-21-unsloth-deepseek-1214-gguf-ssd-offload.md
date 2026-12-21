---
title: "DeepSeek V4.1 Flash 1214를 메모리 64GB에서? Unsloth가 요구하는 SSD는 233GB"
date: 2026-12-21 12:51:00 +0900
slug: 2026-12-21-unsloth-deepseek-1214-gguf-ssd-offload
tags: ["AI", "DeepSeek", "Unsloth", "로컬 LLM", "GGUF"]
summary: "64GB는 모델 파일 크기가 아니라 Unsloth가 제시한 RAM과 VRAM의 합산 기준이다. 가장 작은 GGUF도 233GB를 저장해야 한다."
---

Unsloth가 **DeepSeek V4.1 Flash 1214**의 로컬 추론용 GGUF를 배포했다. 모델 자체와 API 변경은 [12월 14일 기사](/posts/2026-12-14-deepseek-v41-flash-1214-api-parallel-tools/index.html)에서 다뤘다. 이번에 확인할 것은 “64GB에서 실행”이라는 말의 조건이다.

## 메모리와 다운로드 용량은 별개다

[Unsloth 실행 가이드](https://unsloth.ai/docs/models/deepseek-v4.1-flash)에 따르면 가장 작은 **UD-IQ1_S**는 SSD **233GB**와 RAM·VRAM 합계 **64GB**(또는 통합 메모리)를 기준으로 한다. [GGUF 모델 카드](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF)에서 UD-IQ1_M은 **250GB**, Q8_0은 **515GB**다. 64GB는 다운로드 용량도, 모델 전체를 메모리에 올리는 기준도 아니다. 가이드는 2비트 UD-IQ2_XXS에는 합계 80GB, UD-Q2_K_XL에는 86GB를 권장한다.

## 233GB 모델이 왜 64GB에서 가능한가

Unsloth는 가장 작은 파일 기준으로 **약 110GB의 Engram 테이블을 SSD에서 읽고**, MoE 전문가 가중치는 자주 쓰는 부분 위주로 캐시에 남긴다고 설명한다. 필요한 부분을 그때그때 가져오기 때문에 메모리 요구량은 줄지만 저장장치 읽기와 캐시 적중이 실제 응답 속도에 영향을 준다. Unsloth는 Desktop과 llama.cpp 경로를 문서화했다.

모델의 최대 컨텍스트가 100만 토큰이라고 해서 최소 메모리 구성에서도 그 길이로 쾌적하게 쓸 수 있는 것은 아니다. 도입 전에는 실제 프롬프트로 **첫 토큰까지 시간, 이후 초당 토큰 수, 최대 메모리, SSD 읽기량**을 함께 기록하는 편이 낫다. 양자화 버전의 답변 품질과 속도는 원본 모델 점수나 파일 크기만으로 판단할 수 없다. 이 글의 수치는 제공사 문서 기준이며 별도 하드웨어 실측은 아니다.
