---
title: "SQuadGen Mac 포트: Apple Silicon에서 쿼드 메시 재구성"
date: 2026-12-11T17:10:00+09:00
summary: "CUDA 없이 실행하는 커뮤니티 포트와 복잡한 생성 메시에서의 한계를 살펴봅니다."
draft: false
tags:
  - "Apple Silicon"
  - "3D"
  - "Open Source"
---

AssetFurnace가 12월 10일 [SQuadGen Mac 포트](https://github.com/AssetFurnace/squadgen-mac)를 소개했다. Microsoft의 기존 연구 모델을 Apple Silicon으로 옮긴 커뮤니티 작업으로, Microsoft가 새 모델이나 Mac 공식판을 낸 것은 아니다.

## 무엇이 달라졌나

이식판은 추론을 PyTorch MPS의 float32 경로에서 실행하고, 후처리용 C++ 도구는 macOS에서 빌드한다. 추론에 필요하지 않은 CUDA 의존성은 제거하거나 선택적으로 처리했다. 저장소는 가중치 추론에 32GB Mac에서 메시당 약 7.5분이 걸린 사례를 설명한다. CPU 후처리 약 2초는 별도 단계다. 프로젝트는 MIT 라이선스를 명시한다.

## 어디에 쓰기 좋은가

개발자가 이미지에서 생성한 소품 8개를 시험했을 때 단순하고 각진 물체에서 상대적으로 잘 작동했다. 둥근 물체나 세부가 많은 모델에서는 돌출, 디테일 손실, 실행 중단도 관찰했다. 짧은 검증이라면 중공 구조와 얇은 부분이 있는 모델을 넣고 구멍 보존 여부부터 확인하자. 캐릭터나 복잡한 메시까지 일괄 정리할 수 있다는 결과는 아니다.

출처: [이식판 저장소](https://github.com/AssetFurnace/squadgen-mac) · [Microsoft 연구 코드](https://github.com/microsoft/SQuadGen) · [개발자 X 테스트](https://x.com/Bingeljell/status/2131058824161509419)
