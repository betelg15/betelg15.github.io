---
title: "FastPAN2: PAN 2의 영상 생성을 8회 모델 실행으로 줄인 증류판"
date: 2026-12-10T02:20:01+09:00
slug: fastpan2-distilled-world-model
tags: ["AI", "기술"]
draft: false
---

Institute of Foundation Models가 PAN 2를 바탕으로 만든 FastPAN2의 모델과 평가 결과를 공개했다. 기존 290억 매개변수 모델의 구조를 유지하되, 영상 생성에 필요한 트랜스포머 실행을 줄이는 데 초점을 맞췄다. 모델 카드의 비교 설정에서 원본 PAN 2는 가이던스 때문에 50단계에서 100회 모델을 실행하고, FastPAN2는 8회 실행한다. 블록 단위 희소 어텐션도 적용됐다.

## 빠르지만 모든 지표가 같지는 않다

공개 모델 카드에서 물리 일관성 평가인 Physics-IQ Verified는 50.41에서 48.24로 떨어졌고, RBench는 54.71에서 56.97로 올랐다. 속도 개선을 모든 평가에서 원본 품질을 유지했다는 뜻으로 읽으면 안 된다. 개발사는 GPU 8장 구성에서 영상 20초를 9초에 생성했다고 발표했다. 일반 PC에서 같은 속도가 난다는 뜻은 아니다.

공개 서빙 문서는 텍스트 또는 첫 프레임 이미지로 5~20초 영상을 생성하는 예를 제공한다. 모델 카드에는 Apache 2.0 라이선스가 표시돼 있다.

- [FastPAN2 공식 모델 카드](https://huggingface.co/IFM/FastPAN2)
- [vLLM-Omni 서빙 문서](https://recipes.vllm.ai/IFM/FastPAN2)
- [IFM 발표](https://x.com/IFM_AI/status/2130709067437846845)
