---
title: "Raspberry Pi 5의 Java 추론: jinfer가 빨라진 구간은 프리필이었다"
date: 2026-12-11T18:20:00+09:00
draft: false
tags:
  - AI
  - Java
summary: "jinfer 0.4.1의 1.2B CPU 비교에서 프롬프트 처리는 2.86배였지만 생성 속도는 llama.cpp와 비슷했다."
---

Quixotic AI가 Raspberry Pi 5에서 Java 기반 추론기 jinfer와 llama.cpp를 비교한 측정치를 공개했다. 최대 약 2.9배는 **새 토큰을 생성하는 속도가 아니라 512토큰 프롬프트를 처리하는 속도**의 차이다.

제작자가 공개한 비교는 Cortex-A76 4코어의 Pi 5, CPU 전용 4스레드, 동일한 LFM 2.5 1.2B Q8_0 GGUF를 사용했다. jinfer 0.4.1과 llama.cpp 리비전 9ec9e1a60의 프롬프트 처리량은 각각 초당 155와 54.2토큰이다. 이어서 128토큰을 생성하는 구간은 각각 9.3과 9.5토큰/초였다. 같은 표에서 230M·350M 모델의 프롬프트 차이는 각각 1.22배와 1.27배다.

입력이 긴 요청에서는 프롬프트 처리 차이가 의미가 있을 수 있지만, 실제 챗봇에서 첫 토큰까지 걸린 전체 시간이나 처리량을 측정한 것은 아니다. 짧은 입력에 응답을 길게 생성하는 서비스라면 생성 구간을 따로 비교해야 한다. Quixotic 0.4.1 소스는 Apache 2.0이다.

- [Quixotic 공식 벤치마크](https://qxotic.ai/#benchmarks)
- [Quixotic 0.4.1 릴리스](https://github.com/qxoticai/qxotic/releases/tag/v0.4.1)
