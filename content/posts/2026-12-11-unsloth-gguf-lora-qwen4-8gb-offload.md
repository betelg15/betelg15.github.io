---
title: "Unsloth, GGUF에서 LoRA 학습: Qwen4 35B를 VRAM 8GB로 돌리는 조건"
date: 2026-12-11T23:30:00+09:00
tags: ["Unsloth","GGUF","LoRA"]
summary: "UD-Q4_K_XL과 RAM 32GB 이상·SSD 오프로딩을 쓴 구성이다. 기반 가중치 전체를 업데이트하는 학습과 다르다."
draft: false
---

Unsloth의 [12월 11일 공식 공지](https://x.com/UnslothAI/status/2131392441144205573)는 로컬 GGUF를 기반으로 LoRA를 학습하는 기능을 공개했다. [가이드](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)의 8GB 사례는 Qwen4-35B-A3B의 UD-Q4_K_XL, 시스템 RAM 32GB 이상, RAM·SSD 오프로딩을 함께 쓰는 조건이다. 35B 모델 전체가 GPU 8GB 안에 올라가는 것은 아니다.

기반 가중치는 양자화된 상태로 고정하고 LoRA 어댑터만 학습한다. GPU는 필요한 때에 블록을 읽고, 나머지 층과 Qwen4의 Engram 테이블은 RAM이나 디스크로 분산한다. 가이드는 훈련한 어댑터를 GGUF로 내보내 llama.cpp에서 쓰는 경로도 설명한다.

로컬 검증에서는 먼저 짧은 입력으로 메모리·저장장치 사용량과 학습 시간을 함께 보는 편이 낫다. 공식 문서의 수치 정확도 대조는 96GB RTX PRO 6000으로 진행한 별도 실험이다. 8GB 조건에서 긴 문맥이나 생산 규모의 속도, 다른 양자화 포맷의 결과까지 그대로 보장하지 않는다.
