---
title: "CoreWeave Inference, NVIDIA Dynamo 기반 SGLang 프리뷰 추가"
date: 2026-12-12T01:00:00+09:00
tags: ["SGLang","Model Serving"]
summary: "CoreWeave 관리형 추론에서 SGLang 런타임을 시험할 수 있습니다. 기존 배포 단계는 같고 런타임 설정이 달라집니다."
draft: false
---

## 무엇이 바뀌었나

SGLang 기여사 RadixArk와 CoreWeave가 CoreWeave Inference의 SGLang 지원을 프리뷰로 알렸습니다. 공식 가이드에는 NVIDIA Dynamo 뒤에서 SGLang을 실행하는 dynamo-sglang 엔진이 추가됐습니다. 가이드는 기존 엔진 예제와 같은 게이트웨이, 모델 버킷, 인스턴스 유형, 배포 단계를 사용하되 런타임 설정을 바꾼다고 설명합니다.

이 발표는 SGLang 자체의 신규 릴리스가 아니라, 기존 공개 모델을 배포할 수 있는 관리형 환경이 하나 늘어난 것입니다. 모델과 양자화 형식, GPU 구성, 엔진 버전 조합이 전부 동일하게 지원된다고 볼 수는 없습니다.

## 평가할 때 볼 점

같은 모델을 옮겨 비교하려면 첫 토큰까지의 시간과 출력 처리량을 분리하고, 긴 공통 프롬프트를 재사용하는 경우와 매번 다른 입력을 받는 경우를 각각 재는 편이 좋습니다. 프리뷰에서의 가용 범위와 과금은 실제 사용할 계정과 배포 구성에서 확인해야 합니다.

- [CoreWeave 공식 SGLang 설정 안내](https://docs.coreweave.com/products/inference/getting-started#configure-sglang)
- [RadixArk 발표](https://x.com/radixark/status/2131163932513783934)
