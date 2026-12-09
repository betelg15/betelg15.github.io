---
title: "Prime Intellect, Model Factory에 검증한 학습 레시피 추가"
date: 2026-12-10T06:20:01+09:00
slug: prime-intellect-model-factory-training-recipes
tags: ["Prime Intellect","Training","RL"]
draft: false
---

Prime Intellect가 Model Factory 베타에 학습 레시피를 추가했다고 발표했습니다. 회사 설명으로는 실제 학습에 사용한 구성 20개 이상에서 하나를 골라 온디맨드 인프라나 전용 클러스터에 실행할 수 있습니다. 숫자는 제공되는 구성의 수를 가리키며, 한 번에 20개 작업이 병렬 실행된다는 보장은 아닙니다.

레시피에는 모델별 GPU 종류, 노드 수, 병렬화 방식, 컨텍스트 길이, 추론 배치 구성이 포함됩니다. 회사가 든 예는 H200 노드 12개를 쓰는 Inkling 2 Small 수학 강화학습과, H200에서 FP8을 쓰는 DeepSeek V4 Flash 터미널·소프트웨어 작업 강화학습입니다. 설정을 재사용할 수 있다는 발표이지 동일 점수나 학습 비용을 보장한다는 뜻은 아닙니다.

온디맨드 Hosted Training은 GPU 사용 시간 기준으로 과금되며, 전용 클러스터는 별도 이용 경로입니다. 실험을 시작하기 전에는 사용할 GPU 수와 예상 시간 외에도 체크포인트가 남는지, 평가와 추론 구성이 실제 실험 목적에 맞는지 확인하는 편이 좋습니다.

출처: [Prime Intellect 공식 발표](https://x.com/PrimeIntellect/status/2130772192581587265) · [Model Factory 문서](https://docs.primeintellect.ai/model-factory/overview) · [Hosted Training 시작 안내](https://docs.primeintellect.ai/hosted-training/getting-started)
