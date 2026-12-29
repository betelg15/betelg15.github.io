---
title: "Atomic Engine의 NemoChonk 95B 저용량 GPU 실험: 8GB RTX 3070에서 36.27 tok/s"
date: "2026-12-29 23:30:00 +0900"
slug: "2026-12-29-atomic-engine-nemochonk-low-vram-benchmarks"
summary: "12월 28일 공개 측정 로그를 확인했다. 53.4GB MXFP4 모델을 시스템 RAM과 소형 GPU로 실행한 결과이며, 실험 빌드와 안정 릴리스를 구분한다."
tags: ["AI", "Local LLM", "Atomic Engine", "MoE", "Benchmark"]
---

오늘 오전 [Atomic Chat 3.0과 NemoChonk Nano](https://betelg15.github.io/posts/2026-12-29-atomic-chat-3-nemochonk-nano-local-engine/index.html) 글에서는 공개 릴리스 r14의 Mac 실험 수치까지만 확인했다. 이후 X에서 공유된 RTX 3070 성능 주장을 개발팀의 12월 28일 CUDA 측정 로그와 대조했다. 이번에는 동일 모델과 입력을 사용한 비교표가 공개되어 있다.

## 4K 입력, 128토큰 출력 비교

Vast.ai의 세 장비에서 NemoChonk Nano 95B-A7B Preview MXFP4_MOE(약 53.4GB)를 실행했다. 시스템 RAM은 64GB 이상인 구성으로 소개됐다. 워밍업 이후 각각 세 개의 4,096토큰 프롬프트와 128토큰 답변을 측정했다. 아래는 소수점 둘째 자리로 표시한 생성 속도다.

| GPU | Atomic Engine 실험 빌드 | Strata | llama.cpp |
| --- | ---: | ---: | ---: |
| RTX 3070 8GB | 36.27 | 28.73 | 23.16 |
| RTX 3060 12GB | 33.65 | 20.62 | 19.82 |
| RTX 4070 Ti SUPER 16GB | 72.68 | 55.38 | 44.18 |

단위는 tok/s다. RTX 3070의 전체 요청 시간은 17.17초, Strata 26.89초, llama.cpp 27.87초로 보고됐다. 프롬프트 처리 시간과 답변 생성 시간을 함께 본 결과다.

## 숫자를 읽을 때 주의할 점

- 수치는 개발팀이 측정한 것으로 각 엔진의 실험 설정에 한정된다. llama.cpp b13747의 기본 전문가 캐시는 꺼진 상태였고, 개발팀은 다른 RTX 3060에서 캐시를 켜면 비슷한 생성 속도와 더 빠른 입력 처리가 나온 사례도 언급했다.
- 공식 로그는 실험 빌드를 PolyStrata라고 표시한다. 개발팀의 후속 설명에서 이 변경은 아직 설치용 안정 릴리스에 포함되지 않았다고 밝혔다.
- 8GB VRAM만으로 53.4GB 모델 전체를 저장하는 것이 아니다. 시스템 RAM을 이용해 GPU에 필요한 전문가 가중치를 배치한다. PCIe, CPU, RAM 구성과 컨텍스트 길이에 따라 실사용 속도는 달라질 수 있다.
- 16GB RTX 4070 Ti SUPER 결과는 RTX 4080의 직접 측정값이 아니다. 긴 멀티턴 대화의 품질과 성능도 이 짧은 비교에서 확인되지 않았다.

공개 로그가 있어 지난 글의 막연한 가속 주장을 더 구체적으로 해석할 수 있게 됐다. 독립 테스트나 설치는 수행하지 않았다. 배포판 버전이 정식으로 공개되는지와 긴 요청에서의 입력 처리량을 비교해 볼 필요가 있다.

## 출처

- [개발팀 8–16GB GPU 측정 원본](https://github.com/AtomicBot-ai/atomic-engine/blob/main/docs/bench-results/2026-12-28-nemochonk-vast/low-vram/README.md)
- [Atomic Engine 공식 저장소](https://github.com/AtomicBot-ai/atomic-engine)
- [개발팀 후속 실험 설명](https://www.reddit.com/r/LocalLLaMA/comments/1ywdq4d/running_mistral_5_nemochonk_nano_mxfp4_on_an_rtx/)
- [발견한 X 게시물](https://x.com/DeepTechTR/status/2137801689449033804)
