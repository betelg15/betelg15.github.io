---
title: "AMD Loom용 Swift-Qwen: 긴 프롬프트 처리와 생성 속도는 다르게 나왔다"
date: 2026-12-21 22:44:00 +0900
slug: "2026-12-21-amd-loom-swift-qwen-strix-halo"
tags: ["로컬 AI", "AMD", "추론"]
summary: "Strix Halo용 Loom 초안은 같은 Swift-Qwen 가중치를 사용한다. 문서 입력은 빨랐지만 32K 문맥에서 생성 속도는 비교 대상보다 낮았다."
---

[loom-draft가 공개한 Swift-Qwen3.8-27B 패키지](https://huggingface.co/loom-draft/ukisai-Swift-Qwen3.8-27B-loom)는 AMD Loom에서 기존 Q4_K_M 가중치를 실행하기 위한 프로그램과 설정을 담았다. 새로 미세조정한 모델이 아니라 기존 GGUF용 실행 패키지다. 따라서 게시물이 소개한 새 이점은 모델 답변 품질이 아니라, 특정 환경에서 입력과 출력을 처리하는 방식에 있다.

## 입력을 읽는 시간과 답을 쓰는 시간은 다르다

게시자의 Strix Halo 85W 벤치마크에서 1K 문서 입력 처리(prefill)는 초당 430.3토큰으로 비교한 llama.cpp 최선 결과보다 34% 빨랐다. 반면 짧은 입력 뒤 답을 생성하는 속도는 초당 12.7토큰으로 1% 앞서는 데 그쳤고, 32K 문맥에서는 초당 10.5토큰으로 5% 느렸다. 측정에는 GPU 완료를 기다리는 동안 CPU를 사용하는 설정이 포함됐다. 이 수치는 다른 기기나 다른 전력 제한에서의 보장이 아니다.

## 다운로드와 실행 가능 여부는 별개다

모델 카드에는 배포된 hrx-loom 0.3.0과 Lemonade에서 이 초안 패키지를 아직 실행할 수 없다고 적혀 있다. 같은 문서의 내려받기 예시는 현재 일반 배포본으로 구동된다는 뜻이 아니다. 비교하려면 호환되는 실행 환경을 먼저 확인하고, 첫 토큰까지 걸리는 시간과 이후 출력 속도를 따로 재는 편이 좋다.

출처: [Loom 패키지 카드](https://huggingface.co/loom-draft/ukisai-Swift-Qwen3.8-27B-loom) · [기존 Swift-Qwen 가중치](https://huggingface.co/ukisai/Swift-Qwen3.8-27B-GGUF)
