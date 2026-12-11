---
title: "Anemll, A20 아이폰용 Qwen4-35B 오프라인 추론 알파 공개"
date: 2026-12-11T13:30:00+09:00
draft: false
tags: ["LLM", "iOS", "Apple Silicon"]
summary: "GPU와 Neural Engine에 연산을 나누고 SSD에서 필요한 가중치를 불러오는 실험입니다."
---

Anemll이 Qwen4-35B-A3B를 A20 계열 아이폰에서 오프라인으로 실행하는 연구용 알파의 소스와 변환 가중치를 공개했습니다. Qwen 모델 자체의 새 버전이나 Apple의 공식 모델 지원 발표는 아닙니다.

## RAM에 모든 가중치를 올리지 않는 구조

GPU와 Apple Neural Engine에 연산을 나누고, 모든 전문가 가중치를 RAM에 상주시킬 대신 필요한 부분을 SSD에서 읽습니다. 프리필은 입력 토큰을 처리하는 단계, 디코드는 응답 토큰을 생성하는 단계입니다. 프로젝트가 보고한 4K 입력 프리필은 575~753토큰/초이며, 같은 수치를 답변 생성 속도로 읽으면 안 됩니다. 디코드는 작업 조건에 따라 달라지고, 수치는 개발팀 측정으로 독립 검증이나 장시간 발열·배터리 테스트를 대신하지 않습니다.

## 설치와 재배포 조건

공식 브랜치는 iPhone Duo와 iPhone 18 Pro 계열의 A20/A20 Pro를 대상으로 삼습니다. 직접 빌드는 Xcode 및 개발자 프로그램 계정과 약 32GB 여유 공간이 필요하다고 안내합니다. 공식 README는 TestFlight의 Apple 심사가 진행 중이라고 안내합니다. Anemll 자체 소스와 문서는 MIT, Qwen에서 파생된 모델 가중치는 Apache 2.0이며, 원래 저작권 고지와 재배포 조건이 유지됩니다.

- [Anemll 공식 iOS 브랜치](https://github.com/Anemll/anemll-forge/tree/qwen4-35B)
- [배포 가중치 및 모델 카드](https://huggingface.co/anemll/Qwen4-35B-A3B-CoreAI-ANE)
