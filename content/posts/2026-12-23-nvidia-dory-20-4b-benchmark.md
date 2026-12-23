---
title: "NVIDIA Dory 2.0 4B 공개: 작은 모델의 벤치마크와 비교 조건"
summary: "12월 22일 공개된 4B 모델의 수학·코딩·장문 평가를 비교하고, 35B 모델을 모든 영역에서 앞섰다는 해석의 한계를 짚는다."
date: "2026-12-23 16:00:00 +0900"
slug: "2026-12-23-nvidia-dory-20-4b-benchmark"
tags: [NVIDIA, LLM, Benchmark]
---

## 무엇이 공개됐나

NVIDIA는 2026년 12월 22일 Nemotron Labs Dory 2.0 4B 모델을 공개했다. 공식 모델 카드에는 40억 파라미터, 최대 256K 토큰 문맥, 영어 지원, OpenMDW 1.1 라이선스가 명시돼 있다. BF16, NVFP4, GGUF 형식이 각각 공개됐다. 이름의 4B는 모델 가중치 규모를 나타낸다. 입력 길이나 추론 지연, 실제 메모리 요구량까지 4B라는 숫자만으로 판단할 수는 없다.

## 35B보다 뛰어나다는 주장은 어디까지 맞나

NVIDIA가 동일한 평가 환경에서 보고한 결과 중 Dory의 4회 반복 설정과 Qwen3.6 35B-A3B를 비교하면 다음과 같다.

| 평가 | Dory 2.0 4B | Qwen3.6 35B-A3B |
| --- | ---: | ---: |
| AIME25 | 94.6 | 92.0 |
| AA-LCR | 73.0 | 68.5 |
| SWE-bench Verified | 65.5 | 69.9 |
| LiveCodeBench v6 | 77.4 | 79.3 |

수학과 일부 장문 문맥 평가에서는 앞섰지만 코딩 평가에서는 뒤졌다. 따라서 전 분야에서 35B 모델을 이겼다는 표현은 부정확하다. Qwen 모델은 총 파라미터 수와 활성 파라미터 수가 다른 MoE 모델이라는 점도 고려해야 한다. 수치는 NVIDIA의 단일 실행 결과이며 독립적인 반복 검증은 아니다.

## 실제 제품 관점

이 발표는 모델 크기와 응답 품질 사이의 관계를 재검토할 계기다. 특히 모델 용량이 작다고 해서 모든 요청이 반드시 더 빠르거나 저렴해지는 것은 아니다. 모델 카드의 256K는 지원 상한이며 모든 GPU에서 같은 문맥 길이가 가능한 보장은 아니다. 영어 이외 언어, 실제 업무 데이터, 요청량별 지연, 메모리 사용량은 공개 수치만으로 판단하기 어렵다. 도입 여부는 애플리케이션의 요구사항과 안전성 평가를 별도로 검토해야 한다.

## 공식 자료

- [NVIDIA Dory 2.0 BF16 모델 카드 및 평가표](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)
- [NVIDIA NVFP4 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4)
- [NVIDIA GGUF 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF)
