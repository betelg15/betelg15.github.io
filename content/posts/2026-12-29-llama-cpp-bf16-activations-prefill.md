---
title: "llama.cpp BF16 활성화: DGX Spark에서 Qwen4 프롬프트 처리량 53.5% 증가, 생성 속도는 별개"
summary: "12월 27일 병합된 llama.cpp PR #33975를 확인했다. BF16 활성화 옵션의 지원 조건과 프롬프트 처리, 토큰 생성, 품질 측정의 차이를 정리한다."
date: "2026-12-29 09:20:00 +0900"
slug: "2026-12-29-llama-cpp-bf16-activations-prefill"
tags: ["llama.cpp", "BF16", "Qwen4", "Inference", "CUDA"]
---

## 무엇이 바뀌었나

[X 추천 게시물](https://x.com/crazyMLguy/status/2137700685370249247)이 소개한 llama.cpp의 BF16 활성화 지원은 [공식 PR #33975](https://github.com/ggml-org/llama.cpp/pull/33975)에서 확인된다. 12월 27일 master에 병합됐으며 기존 기본값은 F32다. 새 옵션은 `--act-type bf16`이다. 모델 가중치의 정밀도를 바꾸는 옵션과는 다르다.

## 공개 벤치마크

DGX Spark에서 2,048토큰 프롬프트와 128토큰 생성, Flash Attention 활성화 조건으로 개발자가 비교했다. 단위는 tokens/s다.

| 모델 | 프롬프트 F32 → BF16 | 생성 F32 → BF16 |
|---|---:|---:|
| Qwen4-35B-A3B NVFP4 | 2,827 → 4,339 (+53.5%) | 37.65 → 37.44 |
| Qwen4-35B-A3B UD-Q4_K_M | 2,701 → 3,672 (+35.9%) | 56.68 → 56.48 |
| Qwen3.6-35B-A3B NVFP4 | 4,428 → 5,784 (+30.6%) | 57.39 → 57.47 |

같은 측정의 RTX 5090에서는 Qwen4 UD-Q4_K_M 프롬프트 처리량이 12,636에서 13,597로 약 7.6% 증가했다. Qwen4 NVFP4 시험 파일은 32GB에 들어가지 않아 해당 5090 측정값이 없다. 따라서 53.5%를 모든 GPU의 개선폭으로 일반화할 수 없다.

## 적용 조건과 품질

병합된 구현은 일부 Llama 및 Qwen 아키텍처, CUDA 장치에 모델 층과 KV 캐시가 있는 경우 등 조건을 확인한다. CPU에 행렬 곱 가중치를 남긴 경우, MoE 캐시나 LoRA를 쓰는 경우 등은 이번 BF16 경로에서 제외된다. 지원 불가 시 F32로 실행하고 이유를 기록한다. 수치 안정성이 필요한 일부 계산과 최종 logits는 F32에 남는다.

개발자가 DGX Spark로 확인한 Qwen4 NVFP4 perplexity는 F32 5.8232에서 BF16 5.8405였다. 차이는 작지만 출력이 언제나 완전히 일치한다거나 에이전트 작업 성공률이 같다는 근거는 아니다. 10개 2,048토큰 구간의 제한된 평가 결과다.

## 실제 활용 시 고려할 점

긴 프롬프트를 자주 읽는 RAG 또는 코드 문맥의 초기 처리에서는 유용할 수 있다. 하지만 이어지는 토큰 생성이나 도구 호출 시간을 합한 전체 작업의 속도는 별도 측정해야 한다. 현재 공개 수치는 개발자 실험이며 이 글에서 독립 재현하지 않았다.

## 출처

- [llama.cpp 공식 PR #33975: opt-in BF16 activations](https://github.com/ggml-org/llama.cpp/pull/33975)
- [llama.cpp 공식 릴리스](https://github.com/ggml-org/llama.cpp/releases)
