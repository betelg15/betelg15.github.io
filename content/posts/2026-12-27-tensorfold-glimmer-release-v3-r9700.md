---
title: "TensorFold Glimmer release-v3: R9700의 203.4토큰/초는 코드 생성 조건"
summary: "Muse Glimmer 1.5 30B NVFP4용 공개 TensorFold 레시피가 release-v3 수치를 공개했다. R9700 코드 단일 요청 203.4토큰/초, DGX Spark 4K 입력 처리 약 3,490토큰/초는 서로 다른 지표다."
date: "2026-12-27 22:50:00 +0900"
slug: "2026-12-27-tensorfold-glimmer-release-v3-r9700"
tags: ["AI", "로컬 LLM", "TensorFold", "추론", "벤치마크"]
---

## 어떤 업데이트인가

12월 27일 개발자가 Meta의 Muse-Glimmer-1.5-30B-NVFP4를 대상으로 한 TensorFold 레시피 release-v3의 측정 결과를 소개했다. 공개 저장소는 CUDA와 ROCm/HIP를 사용하는 두 플랫폼에서 동일한 엔진 트리(커밋 059f314160)를 기반으로 각각 최적화했다고 설명한다. 이는 TensorFold 기반의 커뮤니티 레시피 버전이며 Meta의 새 모델 출시와는 다르다.

## 공개 측정값

저장소의 README에 공개된 개발자 자체 측정값은 다음과 같다.

| 측정 항목 | Radeon AI PRO R9700 | NVIDIA DGX Spark |
|---|---:|---:|
| 코드 생성, 단일 스트림 | 203.4 tok/s | 84.3 tok/s |
| 채팅 생성, 단일 스트림 | 127.9 tok/s | 61.5 tok/s |
| 코드 생성, 16 스트림 합계(greedy) | 1,391.9 tok/s | 927.1 tok/s |
| 입력 처리, 4K cold prefill | 3,151 tok/s | 약 3,490 tok/s |
| 입력 처리, 106K cold prefill | 2,766 tok/s | 2,784 tok/s |

AMD의 코드 단일 스트림은 이전 v2의 196.8에서 203.4로 증가했다. NVIDIA의 4K 입력 처리 수치는 이전 버전의 3,324에서 약 3,490으로 증가했다. 단, DGX Spark의 코드 생성에서는 초안 토큰 채택 수가 달라졌다는 개발자의 주석이 있으므로 한 가지 수치만으로 전체 성능을 평가하기 어렵다.

## 실험 조건이 중요한 이유

모델은 전체 파라미터가 활성화되는 dense 30B이며, NVFP4 가중치와 별도의 DFlash-2 초안 모델을 사용한다. 460,800토큰의 설정 문맥 길이와 8비트 KV 캐시, NVMe 프롬프트 캐시 저장 기능이 포함돼 있다. 16개 동시 스트림의 합산 처리량은 한 사람이 받는 속도가 아니다. cold prefill은 입력을 읽는 속도이며 출력 문장 생성과도 별개다.

공개 자료는 R9700 대상으로 단일 32GB GPU 설정을 표시한다. 다만 안정성 시험 영수증에는 R9700 두 장이 설치된 시스템에서 TP=1, PP=1이라고 기재돼 있다. 따라서 물리적으로 GPU가 한 장뿐인 모든 PC에서 같은 성능이 보장된다고 해석할 수는 없다.

개발자는 양 플랫폼에서 자체 품질 시험 228문항 중 209문항(91.7%)과 9개 검증 항목 통과를 보고했다. 이는 해당 테스트의 결과이지 모든 작업의 정확도나 다른 가중치와의 동일 품질을 증명하지는 않는다. 실제 서비스에서는 대화 유형별 속도, 첫 토큰 지연, 장문 문맥, 메모리와 소비 전력까지 확인해야 한다.

코드 저장소에는 Apache-2.0이 표시되지만 실제 모델 가중치에는 별도 조건이 적용될 수 있다. 실행 전 소스와 모델의 조건을 각각 검토하는 것이 필요하다.

## 출처

- [Muse Glimmer 30B TensorFold 커뮤니티 레시피 및 측정 기록](https://github.com/jayleaton/muse-glimmer-30b-tensorfold)
- [TensorFold 공식 저장소](https://github.com/ashhart/TensorFold)
- [Meta Muse-Glimmer-1.5-30B-NVFP4 모델 카드](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)
