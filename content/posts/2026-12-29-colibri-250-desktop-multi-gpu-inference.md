---
title: "colibri 2.5.0: 로컬 MoE 추론의 데스크톱 앱과 GPU 지원 확대"
summary: "colibri 2.5.0은 사전 빌드 엔진과 데스크톱 앱, Intel·Apple·AMD·NVIDIA 지원을 확대했다. 모델별 실행 경로와 소형 GPU의 한계를 공식 릴리스에서 확인했다."
date: "2026-12-29 01:40:00 +0900"
slug: 2026-12-29-colibri-250-desktop-multi-gpu-inference
tags: [AI, LLM, LocalInference, GPU]
---

로컬 추론 엔진 colibri가 12월 28일 2.5.0을 출시했다. 기존의 계층형 추론 방식은 GPU 메모리와 RAM에 자주 사용하는 가중치를 두고, 나머지는 SSD에서 읽어 대형 MoE 모델을 실행하는 것이다. 이번 버전은 설치와 실행 환경의 선택 폭을 넓혔다.

## 설치와 하드웨어

Windows, Apple Silicon macOS, Linux용 데스크톱 앱 및 사전 빌드 엔진을 배포한다. 공식 릴리스는 CUDA 13, ROCm, Metal, Vulkan, CPU 환경을 구분해서 안내한다. 앱은 아직 서명되지 않았으므로 운영체제의 승인 및 보안 절차를 무시해서 실행해서는 안 된다.

Intel의 SYCL 지원은 특정 Arc·Data Center GPU에서 선택적으로 활성화하는 Qwen3.6 경로다. Apple Metal의 Qwen3.8 및 Qwen4 GPU 경로는 Mac에서 소스 빌드한 경우이며, 사전 빌드 macOS 패키지는 현재 해당 모델을 CPU에서 실행한다고 명시한다. AMD Windows 패키지와 NVIDIA V100 지원도 포함한다. Qwen3.8과 Qwen4의 4GB·8GB 카드 또는 긴 프롬프트에서 CUDA 경로를 유지하도록 개선했다.

## 추가 모델

- NemoChonk-Nano(Mistral 5 Nano 95B-A7B): CPU, CUDA, HIP와 Mac 빌드의 Metal.
- Amazon Ergo(1.1T 전체, 55B 활성): CPU, CUDA, Vulkan.
- Tencent Hy4-Flash(220B 전체, 12B 활성): CPU, CUDA 및 Vulkan 계층형 경로.
- Qwen3-ASR 1.7B·0.6B: 음성 인식 API.

## 실제 사용에서 확인할 점

여러 GPU에서 지원된다는 표현이 모든 모델과 모든 백엔드가 동일한 속도와 기능을 갖는다는 의미는 아니다. 디스크 용량과 순차·랜덤 읽기, RAM 사용량, 입력 길이에 따라 처리 시간이 달라진다. 배포된 모델별 라이선스도 별개다. 이번 버전의 API 호환성과 새 엔진은 개발자가 공개한 지원 범위이며 특정 PC의 토큰 속도 또는 최대 문맥 길이, 안정성을 직접 측정하지 않았다.

## 출처

- [colibri v2.5.0 공식 릴리스](https://github.com/JustVugg/colibri/releases/tag/v2.5.0)
- [v2.5.0 변경 이력](https://github.com/JustVugg/colibri/blob/v2.5.0/CHANGELOG.md)
- [개발자의 공개 발표](https://x.com/justvugg/status/2137574755297362317)
