---
title: "LiteRT의 Gemma 4 가속: RTX 5080에서 첫 토큰 9초가 나온 조건"
date: 2026-12-21 16:10:00 +0900
slug: 2026-12-21-google-litert-gemma4-5080-warm-cache
tags: [AI, 로컬 추론, Gemma, LiteRT]
summary: "Google이 LiteRT 데스크톱 가속 경로를 공개했다. RTX 5080의 64K 비교는 예열 후 측정이며 RTX 4080 성능으로 옮겨 읽을 수 없다."
---

Google이 데스크톱에서 Gemma 4를 실행하는 **LiteRT의 새 가속 경로**를 공개했다. NVIDIA GPU에는 Windows·Linux용 TensorRT RTX, Intel과 Apple에는 해당 장치용 가속 경로를 안내한다. 새 모델 공개가 아니라 기존 모델을 다른 실행 환경에서 처리하는 방법의 변경이다.

## RTX 5080에서 64K 입력을 비교한 결과

Google 자체 시험에서 Gemma 4 26B-A4B는 첫 토큰까지 llama.cpp에서 15.1초, LiteRT의 TensorRT RTX 경로에서 9.0초 걸렸다. 답변 생성 속도는 각각 108.2와 159.8토큰/초였다. 첫 토큰까지의 시간과 이후 답변 속도는 다른 지표다.

이 수치는 Windows 11에서 **예열 후 측정**했고, 두 경로에 공통으로 FP16 KV 캐시를 사용했으며 MTP 초안 모델은 끈 상태였다. 엔진별 양자화 형식은 달랐다. TensorRT RTX가 첫 실행에서 GPU에 맞춰 엔진을 컴파일하므로, 처음 설치해 한 번만 돌리는 대기 시간이 9초라는 뜻은 아니다.

Google은 16GB RTX 5080에서 256K 문맥도 실행할 수 있다고 설명하지만, 64K와 같은 속도를 보장하지 않는다. 일부 가중치를 시스템 메모리에서 가져올 수 있어 VRAM만으로 필요한 자원을 판단하기 어렵다. RTX 4080에서도 같은 개선폭이 나오는지는 공개 수치로 확인되지 않았다. 로컬 비교라면 동일한 실제 입력으로 **첫 실행, 두 번째 실행, 생성 속도**를 따로 기록하는 편이 좋다.

출처: [Google Developers Blog: Gemma 4와 LiteRT 데스크톱 가속](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)
