---
title: "NVIDIA NeMo RL, Amazon Ergo 전체 가중치 후학습 예제 공개"
date: 2026-12-10T17:03:32+09:00
slug: "nemo-rl-amazon-ergo-grpo-router-replay"
tags: ["NVIDIA","NeMo RL","Amazon Ergo","GRPO"]
draft: false
---

NVIDIA가 Amazon Ergo의 전체 가중치를 대상으로 한 GRPO 강화학습 예제를 공개했다. 모델을 서빙하는 설정이 아니라 **후학습** 예제다. NeMo AutoModel이 가중치를 학습하고, SGLang 또는 vLLM이 학습에 쓸 응답을 생성한다. 두 예제는 각각 GB200 GPU 256개에서 실행됐다.

NVIDIA의 공개 실험에서 AIME 2024 정확도는 시작 시 28.12%였고, SGLang은 80스텝, vLLM은 90스텝에서 각각 60.16%에 도달했다. 실행은 설정별 시드 한 개였고 평가 지점마다 256개 응답을 사용했다. 이 결과로 일반 코딩 능력이 두 배가 됐다거나 두 엔진의 우열이 정해졌다고 볼 수는 없다.

vLLM 예제에는 응답 생성 때 각 토큰이 거친 전문가 경로를 학습 쪽에 재사용하는 Router Replay가 들어 있다. MoE 모델에서는 런타임의 작은 수치 차이로 호출되는 전문가가 달라질 수 있기 때문이다. 공개 SGLang 예제는 같은 기능을 쓰지 않으므로, 두 점수 차이를 Router Replay 한 요소의 효과로 해석해서는 안 된다.

- [NVIDIA NeMo RL 공식 Ergo 학습 예제](https://github.com/NVIDIA-NeMo/RL/blob/ergo/docs/guides/models/ergo/ergo.md)
- [NVIDIA 공식 지원 발표](https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/)
