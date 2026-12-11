---
title: "DPulse: 작은 초안 어댑터로 LLM 토큰 생성 가속"
date: 2026-12-11T17:30:00+09:00
summary: "Qwen 27B 실험에서 110.5MB 초안 어댑터를 붙여 생성 속도를 1.74배로 높였습니다."
draft: false
tags:
  - "LLM Inference"
  - "llama.cpp"
  - "GPU"
---

Kinoyu가 [DPulse](https://github.com/kinoyu-ai/DPulse) 코드와 [학습된 어댑터](https://huggingface.co/Kinoyu-ai/DPulse)를 공개했다. 별도 대형 초안 모델 대신, 대상 모델의 중간 표현을 활용하는 작은 어댑터가 후보 토큰을 제안하고 대상 모델이 확인한다.

## 1.74배를 읽는 법

개발자 벤치마크에서 Qwen3.8-27B Q4_K_M을 RTX PRO 6000 96GB로 실행했을 때, 홀드아웃 12개·문맥 2,048 조건에서 기본 76.78 tok/s, DPulse 133.65 tok/s, 모델 내장 MTP 147.87 tok/s였다. 표에 제시된 추가 용량은 DPulse 110.5MB, 내장 MTP 1,300MB다. DPulse가 내장 MTP보다 빨랐던 조건은 아니다. 별도 Qwen3.5-9B 어댑터는 약 73.2MB였다.

## 적용 전 확인할 것

추가 용량은 기본 모델과 전체 KV 캐시를 포함한 총 VRAM이 아니다. 무손실 주장은 모델 카드의 탐욕적 생성 검증 조건을 기준으로 읽어야 하며, 임의 샘플링 설정이나 다른 프롬프트 길이까지 같은 결과가 보장되지 않는다. 코드는 PyTorch 참조 구현과 llama.cpp 연동을 제공하지만, 프로젝트와 배포 어댑터의 CC BY-NC 4.0은 상업적 이용을 허용하지 않는다.

출처: [프로젝트와 성능표](https://github.com/kinoyu-ai/DPulse) · [모델 카드](https://huggingface.co/Kinoyu-ai/DPulse) · [개발자 X 발표](https://x.com/k1_n0_yu/status/2131290825141498194)
