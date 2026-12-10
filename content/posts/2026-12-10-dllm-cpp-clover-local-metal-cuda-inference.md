---
title: "dllm.cpp 공개: Clover 확산 언어 모델을 Metal·CUDA로 로컬 실행"
date: 2026-12-10T17:22:08+09:00
slug: "dllm-cpp-clover-local-metal-cuda-inference"
tags: ["DiffuSpace", "로컬 AI", "GGUF", "Metal", "CUDA"]
draft: false
---

DiffuSpace가 확산 언어 모델용 로컬 추론 엔진 **dllm.cpp**를 공개했다. 10월에 발표한 Clover-35B-A3B-Preview 가중치를 새로 학습한 것이 아니라, 해당 모델의 생성 방식을 Apple Metal과 NVIDIA CUDA에서 실행하는 공개 코드와 GGUF 양자화 파일을 제공한 것이다. 엔진 저장소는 MIT 라이선스다.

Clover는 다음 토큰을 하나씩 확정하는 방식만 쓰는 대신, 여러 토큰을 한 블록으로 먼저 제안하고 같은 모델로 검증한다. 확인된 앞부분을 결과에 붙인 뒤 다음 블록으로 넘어가므로 별도 초안 모델이 필요 없다. 얼마나 많은 토큰이 한 번에 채택되는지는 요청과 설정에 따라 달라진다.

## Mac mini 수치를 다른 장비에 적용할 수는 없다

개발팀은 공식 발표에서 Mac mini 약 194토큰/초, Clover 자체 순차 생성 모드 대비 디코딩 2.57배를 보고했다. 다른 모델과의 비교나 첫 응답 지연을 뜻하지 않는다. 저장소는 별도로 Apple M5 Pro 16코어 GPU·통합 메모리 48GiB·Q4_0의 테스트 구성을 안내한다. 같은 메모리가 없는 Mac이나 16GB GPU의 처리 속도, 또는 답변 품질을 보장하지 않는다. 실제 배치 전에는 같은 모델·양자화·출력 길이로 두 모드를 비교하고, 응답 속도와 최대 메모리를 함께 재는 편이 좋다.

- [dllm.cpp 공식 저장소](https://github.com/DiffuSpace/dllm.cpp)
- [Clover 공식 GGUF 가중치](https://huggingface.co/Diffuspace/Clover-35B-A3B-Preview-GGUF)
- [DiffuSpace 공개 발표](https://x.com/DiffuSpace_Labs/status/2130916216357470471)
