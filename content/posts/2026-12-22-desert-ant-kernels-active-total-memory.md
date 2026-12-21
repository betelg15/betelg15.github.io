---
title: "Desert Ant의 로컬 AI 런타임: 활성 메모리 26분의 1은 총메모리 비교가 아니다"
date: 2026-12-22 02:00:00 +0900
slug: "2026-12-22-desert-ant-kernels-active-total-memory"
tags: ["Desert Ant", "로컬 AI", "추론", "메모리"]
summary: "Ant Kernels는 지원 모델의 가중치를 파일에 매핑한다. 모델 가중치를 포함하면 MLX 대비 메모리 차이가 훨씬 작고, 일부는 더 쓴다."
---

Desert Ant Labs가 기기에서 AI를 실행하는 **Ant Kernels**와 SDK를 공개했다. 회사는 Qwen4와 Gemma 4 등 공개 가중치 LLM과 음성 인식·개인정보 가림 같은 목적별 모델을 지원한다고 밝혔다. 앱에서 지원 모델을 실행할 때 Apple 기기의 Metal·Neural Engine, 일반 PC의 CUDA·Vulkan 등 기기에 맞는 경로를 선택한다는 설명이다.

## 가중치 파일을 메모리에 매핑한다는 뜻

회사에 따르면 Apple 기기에서 모델 가중치 파일을 앱 버퍼로 통째로 복사하는 대신 운영체제가 회수할 수 있는 파일 캐시로 매핑한다. Mac mini M6 자체 비교에서 MLX보다 앱 활성 메모리가 가장 크게 줄어든 경우 약 26분의 1이었다. 하지만 **앱의 활성 메모리와 가중치까지 더한 총메모리는 다른 수치다.** 가중치도 빠짐없이 합산한 비교에서는 가장 큰 절감 폭이 33%였고, Gemma 4 계열은 오히려 5~9% 더 사용했다. 26분의 1이라는 숫자를 필요한 RAM이나 모델 다운로드 크기에 적용할 수 없다.

## 속도 비교의 조건

RTX 5090의 Qwen4-35B-A3B 생성 단계에서 회사는 초당 689 대 404토큰을 보고했다. 각각 Ant Kernels의 4비트 미만 Silver 파일과 llama.cpp의 4비트 파일을 썼고, 둘 다 초안을 만들고 검증하는 가속을 사용했다. 이는 특정 구성의 결과다. 동일 파일을 쓴 엔진 단독 비교나 RTX 4080 측정, 긴 입력을 처리하는 속도는 아니다. 앱에 적용하려면 실제 작업 데이터로 첫 출력 지연과 가중치 포함 메모리를 함께 재는 편이 낫다.

## 출처

- [Desert Ant Labs: Ant Kernels 발표와 실험 각주](https://desertant.com/blog/ant-kernels/)
- [Desert Ant Labs의 SDK 공개 안내](https://x.com/desertantlabs/status/2135047706972209526)
