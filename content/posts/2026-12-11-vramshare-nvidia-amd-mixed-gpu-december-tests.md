---
title: "VRAMShare, NVIDIA·AMD 혼합 GPU에서 학습과 추론을 시험했다"
date: 2026-12-11T14:40:00+09:00
draft: false
tags: ["GPU", "PyTorch", "vLLM"]
summary: "Linux에서 제조사가 다른 GPU를 연결한 실험이다. VRAM이 모든 앱에서 하나의 메모리로 합쳐지지는 않는다."
---

VRAMShare 개발자는 12월 10일 변경 기록에서 CUDA P2P로 직접 연결되지 않는 GPU를 Linux의 dma-buf를 통해 연결한 실험을 정리했다. Vulkan에서 상대 카드의 메모리를 가져오는 경로와 CUDA·ROCm을 함께 쓰는 작업의 실험적 통신 계층을 구분한다. vLLM은 서로 다른 카드에 모델 단계를 배치하는 파이프라인 병렬 실험이다. 임의의 GPU를 꽂으면 운영체제나 기존 앱에서 VRAM이 자동으로 합쳐지는 기술은 아니다.

개발자는 RTX 3080과 Radeon RX 6800 XT의 한 PyTorch 학습 비교에서 시스템 RAM을 경유할 때보다 약 20% 빨랐다고 보고했다. 이어 RX 6800 XT, RX 470과 여러 NVIDIA GPU를 한 장비에서 바꿔 끼운 52개 조합의 통신·PyTorch·vLLM 검사 결과를 공개했다. 단일 장비의 프로젝트 자체 테스트로 모든 조합·모델 또는 토큰 처리량에 일반화할 수 없다. 특히 vLLM 혼합 제조사 텐서 병렬과 파이프라인 병렬을 혼동하면 안 된다.

프로젝트는 NVIDIA 드라이버 580·595·615 계열을 명시하며, AMD 카드 모델과 PCIe 슬롯 위치에 따라 지원이 달라진다. 예를 들어 구형 Radeon RX 400/500의 일부 슬롯은 ROCm에 필요한 PCIe 원자 연산을 제공하지 않았다. 저장소는 12월 11일 MIT를 명시했으며 AMD 커널 모듈 등 예외와 외부 프로젝트의 라이선스는 따로 확인해야 한다. RTX 4080 조합의 결과는 이 자료에서 확인하지 않았다.

출처: [프로젝트](https://github.com/Cinderella-Man/vramshare) · [변경 기록](https://github.com/Cinderella-Man/vramshare/blob/main/CHANGELOG.md) · [AMD 조합별 테스트](https://github.com/Cinderella-Man/vramshare/blob/main/docs/results/amd.md)
