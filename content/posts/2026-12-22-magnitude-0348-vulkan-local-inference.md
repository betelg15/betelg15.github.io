---
title: "Magnitude 0.3.48: Vulkan 호환성 개선과 로컬 추론 안정화"
summary: "GPU·RAM·SSD를 활용하는 추론 엔진의 최신 버전이 Adreno 및 Windows AMD Vulkan 컴파일 문제를 개선했다. SSD가 VRAM과 같아진다는 뜻은 아니다."
date: "2026-12-22 21:50:00 +0900"
slug: "2026-12-22-magnitude-0348-vulkan-local-inference"
tags: [LLM, 로컬 AI, Vulkan, GPU]
---

오픈소스 로컬 추론 엔진 Magnitude의 최신 릴리스가 공개됐다. [공식 GitHub 릴리스](https://github.com/magnitudedev/magnitude/releases)에서 CLI 0.3.48은 12월 21일 22:54 UTC(한국 시간 22일 오전)로 확인된다. 이전에 소개한 0.3.24 이후의 구체적인 변경점을 살펴봤다.

## 0.3.48에서 개선된 점

- Qualcomm Adreno X2-90 Vulkan 환경에서 발생하던 컴퓨트 셰이더 컴파일 실패와 수치 검증 오류를 수정했다.
- Windows AMD Vulkan 컴파일러 관련 문제를 여러 Qwen 모델의 연산 경로에서 줄이는 패치가 포함됐다.
- 필수 연산 검증에서 실패한 Vulkan 장치는 사용 불가 상태와 원인을 표시하고 정상 GPU나 CPU로 넘기는 동작을 도입했다.
- 동일한 파일을 동시에 저장할 때 변경 충돌이 조용히 덮어쓰이지 않도록 처리하고, Windows 설치 및 업데이트 과정의 오류를 개선했다.

이 내용은 릴리스 노트에 기재된 변경이며 특정 장치에서의 실제 처리량 증가나 모든 드라이버와의 호환성을 보장하지 않는다.

## SSD를 활용하면 GPU가 필요 없을까?

[공식 저장소](https://github.com/magnitudedev/magnitude)는 GPU·시스템 RAM·SSD에 모델 데이터를 분산하는 추론 엔진으로 소개한다. 일부 희소 MoE 모델은 필요한 전문가 가중치를 이동시키면서 추론할 수 있다. 이것은 제한된 메모리에서 실행 가능한 모델의 범위를 늘리는 접근이지만 SSD의 대역폭과 지연시간이 GPU 메모리와 같아지는 것은 아니다.

특히 모델 크기와 활성 파라미터 수, 컨텍스트 길이, GPU 종류와 메모리 용량, 저장장치와 인터페이스에 따라 속도가 달라진다. 0.3.48 릴리스는 호환성과 오류 처리 개선 위주로, 특정 RTX GPU 또는 Mac의 새 토큰 처리량을 확인할 수 있는 수치를 제공하지 않았다.

## 평가 관점

동일한 모델·양자화·프롬프트·컨텍스트 길이에서 첫 토큰 지연, 생성 속도, 메모리와 저장장치 읽기량을 함께 비교해야 한다. 모델이 적재되는 것과 대화형 서비스에서 만족스러운 응답성을 내는 것은 별개의 문제다.

## 출처

- [Magnitude 공식 릴리스 목록: 0.3.48](https://github.com/magnitudedev/magnitude/releases)
- [Magnitude 공식 저장소](https://github.com/magnitudedev/magnitude)
