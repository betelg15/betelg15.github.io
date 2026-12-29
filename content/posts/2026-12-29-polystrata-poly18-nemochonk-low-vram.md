---
title: "PolyStrata poly.18: 8GB 그래픽카드에서 95B MoE를 추론하는 방법과 실제 측정값"
summary: "12월 24일 공개된 PolyStrata의 NemoChonk Nano 지원과 자체 벤치마크를 확인했다. 모델 파일 크기, GPU 메모리, 시스템 메모리, 작업별 속도를 구분한다."
date: "2026-12-29 09:10:00 +0900"
slug: "2026-12-29-polystrata-poly18-nemochonk-low-vram"
tags: ["Local LLM", "MoE", "PolyStrata", "Mistral", "Inference"]
---

## 핵심 내용

개인 에이전트 Linger와 저용량 GPU 추론을 다룬 [X 추천 게시물](https://x.com/crazyMLguy/status/2137697153799872794)을 계기로 관련 추론 엔진의 최신 공개 릴리스를 확인했다. 12월 24일 공개된 PolyStrata v0.2.20-poly.18은 Qwen4 지원에 이어 NemoChonk Nano 95B-A7B(Mistral 5 Nano)의 네이티브 추론 경로를 추가했다. **8GB VRAM만으로 95B 전체 가중치를 저장한다는 뜻은 아니다.**

## 공개 측정 결과

| 장비 및 작업 | PolyStrata | 비교 기준 |
|---|---:|---:|
| RTX 5060 Laptop 8GB, 일반 문장 | 45.62 tok/s | 30.83 tok/s |
| 같은 장비, 구조화 JSON | 54.98 tok/s | 30.83 tok/s |
| 같은 장비, 4K 프롬프트 처리 | 754 tok/s | 309 tok/s |
| M5 Ultra 256GB, 짧은 일반 문장 | 122.3 tok/s | 80.9 tok/s |

5060 비교는 제작자가 동일한 PC와 24.92GiB UD-IQ2_XXS GGUF를 사용한 llama.cpp b13689 측정이다. M5 Ultra는 다른 양자화(UD-Q4_K_XL), MTP 및 공개된 Strata v0.2.41 수치를 비교하므로 8GB GPU와 직접 비교하지 않는다. JSON과 일반 텍스트의 생성 속도 역시 구분해야 한다.

## 기술적 의미

MoE는 토큰마다 활성화하는 전문가를 선택한다. GPU에 자주 사용하는 전문가를 우선 보관하고 나머지 가중치와 긴 문맥 캐시를 호스트 메모리 또는 SSD 계층으로 분산하면, 그래픽 메모리보다 큰 모델 파일도 실행 가능한 경우가 생긴다. 모델 파일 용량과 GPU 메모리는 별개의 제약이며, 시스템 RAM, 캐시 적중률, 저장장치 속도도 중요하다.

## 실사용에서 확인할 점

- 동일한 가중치와 동일한 프롬프트로 첫 토큰 시간, 생성 속도, 프롬프트 처리량을 각각 비교한다.
- 긴 문맥에서 RAM·VRAM·SSD 읽기량을 함께 기록한다. 짧은 일반 문장 결과를 여러 에이전트의 동시 실행 속도로 해석하지 않는다.
- 양자화 모델의 품질과 도구 호출 정확도는 별도 검증이 필요하다. 릴리스의 온도 0 일치 결과는 원본 고정밀 모델과 모든 출력이 같다는 보장이 아니다.

## 출처 및 검증 범위

- [PolyStrata v0.2.20-poly.18 공식 릴리스](https://github.com/simplexai-labs/PolyStrata/releases/tag/v0.2.20-poly.18)
- [PolyStrata 공식 Qwen4 모델 문서](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/qwen4.md)
- [Linger 로컬 추론 문서](https://github.com/simplexai-labs/linger/blob/main/docs/local-inference.md)

제작자 공개 결과를 확인했으며 별도 장비에서 독립 재현하지 않았다. 추천 게시물에 등장한 Qwen4 35B 성능과 이번 NemoChonk 95B의 측정값은 서로 다른 모델이다.
