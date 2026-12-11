---
title: "8GB VRAM에서 Qwen4-35B를 돌리는 Golden GGUF: 시스템 RAM과 SSD가 필요한 이유"
date: 2026-12-11T18:20:00+09:00
draft: false
tags:
  - AI
  - Local AI
summary: "RTX 4070 Laptop 8GB에서 제작자가 검증한 커뮤니티 배포판. 모델 파일은 20GiB가 넘고 시스템 RAM과 NVMe를 함께 사용한다."
---

Golden-Qwen4-35B-A3B-8GB-GGUF는 Qwen4의 커뮤니티 배포판이다. 제작자는 RTX 4070 Laptop 8GB, 시스템 RAM 32GB, NVMe SSD를 장착한 Linux 환경에서 검증 결과를 공개했다. **8GB는 그래픽 메모리 용량이지 모델 파일 크기가 아니다.**

주 모델은 20.28GiB, 별도로 필요한 Engram 파일은 10.73GiB다. 시각 입력은 약 861MiB의 선택형 프로젝터가 맡는다. 공식 모델 카드에 따르면 배포 설정은 GPU 외에 시스템 RAM과 NVMe를 사용하며, RAM 16GB는 지원하지 않는다. 주요 수치는 특정 SlenderEngine 버전으로 측정됐으므로 llama.cpp에서도 같은 수치가 나온다고 볼 수 없다.

제작자의 1시간 도구 호출·이미지 혼합 세션에서 생성 속도 중앙값은 초당 79.5토큰이었다. 약 25만 토큰 문맥의 별도 장기 생성 시험에서는 초당 60.8~62.3토큰을 기록했다. 이는 제작자 측 특정 장비와 입력에서의 결과이며, 한국어 품질이나 장시간 운영 안정성의 독립 검증은 아니다. 배포판 모델 카드에는 Apache 2.0이 표기돼 있으며 엔진과 별도 파일의 조건도 확인해야 한다.

- [Golden GGUF 모델 카드와 측정 조건](https://huggingface.co/Da7em/Golden-Qwen4-35B-A3B-8GB-GGUF)
