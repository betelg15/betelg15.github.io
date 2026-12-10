---
title: "Project Maya 1.2.10: FITQ 단일 파일과 VRAM에 남기는 전문가 가중치"
date: 2026-12-10T23:53:00+09:00
slug: "project-maya-1210-fitq-hot-experts"
description: "새 4비트 패키지의 파일 크기, GPU 배치, 벤치마크 조건을 나눠 봅니다."
tags: ["로컬 LLM","양자화","Qwen"]
---

Project Maya 1.2.10은 Qwen4-35B-A3B용 **FITQ 4.0 bpw**를 추가했습니다. 30.2GB 파일에는 모델 가중치와 다음 토큰 후보를 미리 내는 MTP 레이어, RAM에 두는 10.6GB n-gram 테이블이 들어 있습니다. 단일 파일이라는 말은 30.2GB 전부를 GPU에 올린다는 뜻이 아닙니다.

## 작은 VRAM에서 어떻게 나눠 쓰나

GPU에 모든 전문가 가중치가 맞지 않으면 자주 호출되는 전문가를 VRAM에 우선 두고, 나머지는 시스템 RAM에 놓습니다. 요청의 특성이 바뀌어 자주 쓰는 전문가가 달라지면 배치를 조정합니다. 이 배치 기능은 FITQ뿐 아니라 지원 GGUF에도 적용됩니다. 릴리스는 NVIDIA·AMD·Intel Arc·CPU 경로를 안내하지만 운영체제와 백엔드별로 최적화 범위가 다릅니다.

RTX 3090 24GB의 커뮤니티 측정은 내장 MTP와 n-gram 조회를 켰을 때 디코딩 195.6토큰/초를 보고했습니다. 8K 프롬프트 처리량은 별도 수치이고, 이 실험을 16GB 카드나 모든 프롬프트로 일반화할 수 없습니다. 비교할 때는 GPU뿐 아니라 RAM, 실제 입력 길이와 캐시 설정, 후보 토큰 기능 켜짐 여부를 같이 기록해야 합니다. 모델은 기존 Qwen 계열을 이 실행기용으로 포장한 것이며 새로운 Qwen 기반 모델 출시가 아닙니다.

출처: [Project Maya 1.2.10 릴리스와 측정표](https://github.com/mw00/project-maya/releases/tag/v1.2.10) · [FITQ 파일](https://huggingface.co/peasantsmith/Qwen4-35B-A3B-FITQ) · [개발자 X 발표](https://x.com/PeasantSmith/status/2131020266528497918)
