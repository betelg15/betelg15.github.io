---
title: "Konyok 0.1.0: M5 Ultra에서 llama.cpp 대비 2.1배, 정확도·메모리 조건은?"
summary: "12월 31일 주목받은 Rust 기반 Apple Silicon 추론 엔진의 12월 27일 측정표를 분석했다. 64개 요청 합산 처리량과 단일 요청 속도, 고동시성 정밀도 차이를 구분한다."
date: "2026-12-31 11:30:00 +0900"
slug: "2026-12-31-konyok-010-m5-ultra-inference-benchmark"
tags: ["AI", "LLM", "Apple Silicon", "Inference", "Benchmark"]
---

Konyok은 Rust로 작성된 로컬 언어모델 엔진이다. 12월 31일 X에서 Mac Studio 한 대로 llama.cpp보다 두 배 이상 빠르다는 글이 공유됐다. 공개 저장소의 자체 벤치마크에는 속도뿐 아니라 정확도와 메모리의 한계도 명시되어 있다.

## 측정 조건과 결과

12월 27일 시험에 사용된 장비는 M5 Ultra, 통합 메모리 512GB의 Mac Studio다. Qwen4-35B-A3B의 UD-Q4_K_XL 모델, 약 70개 토큰의 입력, 요청당 256개 출력 토큰, 슬롯당 문맥 4,096개 조건이었다.

| 동시 요청 | Konyok | llama.cpp 1.2.0 |
|---|---:|---:|
| 1 | 172 tok/s | 118 tok/s |
| 8 | 422 tok/s | 369 tok/s |
| 16 | 583 tok/s | 482 tok/s |
| 32 | 840 tok/s | 386 tok/s |
| 64 | 1,036 tok/s | 492 tok/s |

이는 입력 처리 시간을 포함한 전체 응답 토큰의 합산 처리량이다. 64개 요청에서 약 2.1배이며, 생성 구간만 보면 1,535 대 624 tok/s다. 단일 요청의 속도와 혼동하면 안 된다. 개발진은 Konyok의 워밍업 이후 결과와 llama.cpp의 더 빠른 실행 결과를 채택했다.

## 중요한 한계

- 64개 동시 요청은 기본 제공 슬롯 수를 초과하는 실험이다. 문서의 별도 정확도 평가에서는 MTP 적용 20개 요청 이상에서 자체 기준 네 가지 중 한 가지를 충족하지 못했다. 정확도 비교 대상도 속도 평가와 다른 llama.cpp 0.9.0이다.
- 8개 슬롯의 별도 메모리 실측은 33.0GB 대 27.4GB, 32개 슬롯에서는 40.9GB 대 35.3GB였다. 대용량 메모리가 없는 Mac에 동일한 결과를 보장하지 않는다.
- 현재 공식 지원은 Apple Silicon macOS이며 Windows, CUDA, Vulkan은 실험 단계다. 작은 밀집 모델의 속도나 긴 문맥 처리에서 항상 유리하지 않다.

개발자 문서는 외부 재현이 아직 없다고 명시한다. 실제 제품 적용 여부는 같은 모델과 정밀도 조건에서 응답 품질, 첫 토큰 지연, 메모리, 부하별 처리량을 함께 비교해야 결정할 수 있다. 저장소의 엔진 라이선스는 Apache 2.0이며 모델 라이선스는 별도다.

## 출처

- [12월 31일 X 공유 글](https://x.com/fngly343149/status/2138442332378996737)
- [Konyok 공개 저장소](https://github.com/oy-ai/konyok)
- [개발진 벤치마크 원문](https://github.com/oy-ai/konyok/blob/main/docs/benchmarks.md)
