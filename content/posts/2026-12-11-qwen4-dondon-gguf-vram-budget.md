---
title: "Qwen4 dondon GGUF, 8·10·12GB급 양자화에서 실제 GPU 메모리 읽는 법"
date: 2026-12-11T13:50:00+09:00
draft: false
tags: ["LLM", "GGUF", "quantization"]
summary: "GGUF 파일 크기, GPU에 올라가는 가중치, 추론 전체에 필요한 VRAM은 서로 다른 숫자입니다."
---

The Kaitchup의 dondon GGUF는 Qwen4-35B-A3B를 llama.cpp와 kaiLLM에서 돌리기 위한 저비트 가중치입니다. 비교 대상으로 올라온 IQ2_XXS, IQ2_XS, Q2_K_S의 특징은 모델 카드가 파일 크기와 GPU 적재 크기를 따로 공개한다는 점입니다.

| 가중치 | 모델 카드상 GPU 크기 | GGUF 파일 크기 |
|---|---:|---:|
| IQ2_XXS | 7.99 GB | 9.00 GB |
| IQ2_XS | 9.99 GB | 11.01 GB |
| Q2_K_S | 11.98 GB | 13.00 GB |

GPU 수치에는 토큰 임베딩, Engram 테이블과 MTP 초안 모델이 포함되지 않습니다. 문맥에 필요한 KV 캐시와 런타임 메모리도 별도로 잡아야 합니다. 따라서 파일 이름에 붙은 용량을 그래픽카드 최소 요구사항으로 그대로 옮기면 안 됩니다.

RTX 3080 10GB를 쓴 공개 X 실험에서는 IQ2_XXS에서 51K 문맥으로 출력 약 98.7토큰/초를 보고했습니다. 단일 사용자의 런타임·설정 수치로, 다른 양자화가 같은 카드에 전부 올라간다거나 모델의 일반 정확도가 높아졌다는 근거는 아닙니다. 개발팀이라면 자주 쓰는 문맥 길이에서 GPU·시스템 RAM과 응답 품질을 함께 재는 편이 낫습니다. 배포 모델 카드는 Apache 2.0을 명시합니다.

- [The Kaitchup 모델 카드와 메모리 표](https://huggingface.co/kaitchup/Qwen4-35B-A3B-dondon-GGUF)
- [RTX 3080 비교 실험](https://x.com/PaulGug/status/2131237017099092095)
