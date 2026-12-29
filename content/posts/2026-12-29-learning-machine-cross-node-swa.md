---
title: "Learning Machine: 128개 H100에서 슬라이딩 윈도우 어텐션 통신 비용 줄이기"
summary: "12월 22일 공개된 분산 학습 기술 글을 확인했다. 1M 토큰 실험은 전체 모델 학습이 아니라 어텐션 연산 자체의 측정이며 적용 범위를 구분한다."
date: "2026-12-29 09:50:00 +0900"
slug: "2026-12-29-learning-machine-cross-node-swa"
tags: ["Distributed Training", "Attention", "H100", "Context Parallelism", "PyTorch"]
---

## 어떤 문제를 해결하나

[X 추천 게시물](https://x.com/lminc_official/status/2137698013510610948)이 소개한 Learning Machine의 12월 22일 [기술 발표](https://learningmachine.ai/blog/cross-node-context-parallelism/)는 긴 문맥을 여러 GPU에 분산하는 학습 최적화다. 슬라이딩 윈도우 어텐션(SWA)은 전체 문맥 대신 인접 토큰만 참조하므로, 일반적인 전체 어텐션용 통신 패턴을 그대로 사용하면 불필요한 데이터 이동이 발생할 수 있다.

## 제안하는 접근

문맥을 GPU마다 연속된 구간으로 나눈 뒤 각 GPU의 윈도우에 필요한 KV 데이터만 교환한다. 짧은 윈도우는 필요한 경계 구간을 노드의 여러 네트워크 카드로 분산 전송한다. 여러 GPU에 걸치는 윈도우는 같은 위치의 GPU 사이로 자료를 보낸 후 노드 내부에서 필요한 부분을 전달한다. 역전파에서도 해당 연산량을 줄이는 구조를 사용한다. 표준 PyTorch 통신 기능과 FlashAttention 3를 활용했다.

## 실험 조건과 결과

- H100 32·64·128장, 노드당 8장, GPU당 8k 토큰을 분담해 총 256k~1M 토큰을 시험했다.
- 창 길이는 8k~32k, 16·32·64개의 쿼리 헤드를 비교했다.
- 동일한 노드에서 워밍업 후 연속 128회 호출 시간을 측정하고 3회 평균으로 비교했다.

저자들은 이 범위에서 LM-engine, TorchTitan, Transformer Engine, DeepSpeed보다 높은 어텐션 처리량을 보고했으며 MagiAttention과도 경쟁력 있다고 설명했다. 구체적인 모든 수치는 공식 그래프를 참조한다. 전체 학습 시간이나 분산 추론 속도에 대한 동일한 개선폭을 입증하지는 않았다.

## 한계와 적용 판단

MagiAttention의 GPU 직접 통신 모드는 해당 클러스터에서 활성화되지 않아 NCCL 기반 비교였다. 창이 전체 문맥에 가까워지면 Ulysses 방식이 더 빠른 경우도 있었다. 또 4개 층을 쌓아 비교할 때 단순 전송 방식이 짧은 창에서 혼합 방식보다 유리한 사례도 관측됐다. 튜닝된 NCCL 버퍼도 기본값보다 GPU당 최대 약 5GiB를 더 사용할 수 있었다. 즉 네트워크 구조와 실제 메모리 비용을 함께 검증해야 한다.

## 출처

- [Learning Machine 공식 기술 글, 2026-12-22](https://learningmachine.ai/blog/cross-node-context-parallelism/)

제작자 공개 실험을 검토한 글이며 전체 모델 학습에 대한 독립 재현 결과는 아니다.
