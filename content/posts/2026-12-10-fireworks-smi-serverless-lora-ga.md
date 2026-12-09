---
title: "Fireworks SMI 정식 출시: LoRA 추론을 토큰 단위로 과금"
date: 2026-12-10T06:00:04+09:00
slug: fireworks-smi-serverless-lora-ga
tags: ["Fireworks","LoRA","Inference"]
draft: false
---

Fireworks가 12월 9일 Specialized Model Inference(SMI)를 정식 출시했습니다. 지원 모델용 LoRA 어댑터를 공유 서버리스 GPU에서 서비스하고, 고정 GPU를 예약하는 대신 호출에 사용한 토큰을 기본 모델 요율로 과금합니다. 요청이 없는 동안에는 별도의 추론 대기 비용을 청구하지 않습니다.

## 어떤 모델을 쓸 수 있나

현재 서버리스 SMI는 **GLM 5.3 Flash, Kimi K3, Muse Glimmer 30B** 기반 어댑터를 지원합니다. Fireworks에서 훈련했든 외부에서 가져왔든 호환 규격을 맞추면 됩니다. 공식 문서상 최대 LoRA 랭크는 64이고 계정당 기본 모델별로 최대 세 어댑터를 동시에 로드할 수 있습니다. 각 어댑터는 별도 모델 ID로 호출할 수 있어 기존 버전과 새 버전의 품질·지연을 같은 API에서 비교할 수 있습니다.

## 대기 비용 0원과 무료 추론은 다르다

여기서 무료인 것은 요청이 없을 때의 추론 대기입니다. 실제 호출은 과금되고, 지원하지 않는 베이스 모델은 이 공유 서버리스 경로에 올릴 수 없습니다. 첫 호출은 어댑터를 가져오느라 느릴 수 있습니다. 간헐적 호출이나 소규모 평가에는 유용할 수 있지만, 꾸준한 고처리량이나 용량 보장이 필요하면 전용 배포와 비용·지연을 따로 비교하는 편이 좋습니다.

출처: [Fireworks 출시 발표](https://fireworks.ai/blog/no-gpu-train-and-serve-your-own-models) · [SMI 공식 가이드](https://docs.fireworks.ai/serverless/specialized-model-inference/overview)
