---
title: "ThinkingCap Qwen4-35B-A3B 공개: 출력 토큰 28.9% 감소, 정확도도 소폭 하락"
date: 2026-12-10T05:40:25+09:00
slug: thinkingcap-qwen4-35b-token-accuracy-tradeoff
tags: [Qwen4, ThinkingCap, 오픈웨이트, 추론효율]
draft: false
---

BottleCapAI가 [ThinkingCap Qwen4-35B-A3B](https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B)를 Apache 2.0으로 공개했다. [배포 모음](https://huggingface.co/collections/bottlecapai/thinkingcap-qwen-4-35b-a3b)에서 BF16·FP8·NVFP4와 llama.cpp용 GGUF를 구분해 제공한다.

공개 모델 카드의 7개 벤치마크 평균에서 출력 토큰은 49,547개에서 35,161개로 28.9% 줄었다. 정확도는 같은 표에서 77.9%에서 76.7%로 내려갔다. GPQA-Diamond에서는 토큰 절감 폭이 47.4%로 더 컸지만 정확도는 86.99%에서 84.22%로 낮았다. 토큰 감소가 모든 문제에서 성능을 유지했다는 의미는 아니다.

토큰 비용을 낮출 가능성은 있지만 모델 카드의 수치는 배포사가 측정한 것이고, 실제 응답 시간과 비용은 양자화·실행 환경·실패 후 재시도에 좌우된다. 비교할 때는 두 모델에 같은 추론 설정과 작업을 주고, 토큰뿐 아니라 작업 성공률을 같이 보는 편이 낫다.
