---
title: "NVIDIA Dynamo 1.8: 추론 엔진을 별도 컨테이너에서 운영하는 Sidecar 정식 지원"
date: 2026-12-22 03:44:00 +0900
slug: "2026-12-22-nvidia-dynamo-180-sidecar-stable"
tags: ["NVIDIA Dynamo", "LLM 서빙", "Kubernetes"]
summary: "vLLM·SGLang·TensorRT-LLM의 Sidecar 정식 지원과 엔진·서빙 계층을 분리할 때의 운영 조건을 짚었다."
---

컨테이너를 분리해도 모든 조합이 호환되는 것은 아니다.

NVIDIA가 [12월 17일 Dynamo 1.8.0 릴리스](https://docs.nvidia.com/dynamo/latest/reference/releases/v1-8-0)에서 vLLM, SGLang, TensorRT-LLM용 Sidecar의 실험 상태를 해제했다. [이번 공식 소개](https://x.com/NVIDIAAI/status/2135076458129436690)가 강조한 것은 Dynamo와 추론 엔진을 꼭 한 이미지에 묶어 배포할 필요가 없다는 점이다. 별도로 발표된 동명의 DRAM 가속기 연구나 관리형 SGLang 서비스 소식과는 다른 릴리스다.

## 무엇을 나누는가

[엔진 구성 문서](https://docs.nvidia.com/dynamo/latest/knowledge-base/modular-components/backends/sidecar-engines)에 따르면 GPU 추론 엔진은 자체 이미지와 실행 명령을 유지한다. 옆 컨테이너의 Dynamo Sidecar가 엔진의 기본 인터페이스와 연결해 Dynamo의 요청 분배, 그리고 지원 구성에서 프롬프트 처리와 이어지는 토큰 생성의 분리 운영을 제공한다. Sidecar 이미지에 CUDA나 엔진별 Python 의존성이 들어 있지 않다. Triton Inference Server를 HTTP·gRPC로 연결하는 지원도 릴리스에 추가됐다.

## 따로 올릴 수 있다는 말의 한계

이 구조는 검증해 둔 엔진 이미지를 유지한 채 서빙 계층의 버전을 바꾸거나, 엔진 업데이트 일정을 분리할 여지를 준다. 그렇다고 임의의 엔진 태그나 기능 조합을 지원한다는 뜻은 아니다. 예를 들어 문서가 검증한 TensorRT-LLM 예제 이미지에는 구체적인 버전이 명시돼 있다. 적용 전에는 엔진과 Sidecar 조합을 고정하고, 요청을 처리 중인 워커를 교체할 때 스트리밍 중단·첫 토큰 지연·GPU 여유분을 각각 확인할 만하다. 공개 문서는 구성 근거이며, 특정 워크로드의 무중단 업그레이드나 속도 향상은 직접 검증하지 않았다.
