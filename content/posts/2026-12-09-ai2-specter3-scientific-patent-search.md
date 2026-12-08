---
title: "Ai2 SPECTER3 공개, 논문·특허 검색용 임베딩 모델 4종"
date: 2026-12-09T05:41:59+09:00
slug: ai2-specter3-scientific-patent-search
tags: ["Ai2","특허 검색","임베딩"]
draft: false
---

Ai2가 논문과 특허의 의미를 벡터로 표현해 검색할 수 있는 [SPECTER3](https://huggingface.co/collections/allenai/specter3)를 공개했다. 모델 네 종과 함께 [SPECTER-Bench](https://huggingface.co/datasets/allenai/specter-bench) 데이터와 평가 결과를 내놨다. 이전 SPECTER2의 후속이지만, 범용 임베딩 모델 대신 학술 검색과 인용·특허 관련 검색에 초점을 맞췄다.

### 논문마다 벡터 하나, 또는 토큰마다 하나

Small은 270M, Base는 0.6B, Large는 4B이며 문서당 벡터 한 개를 만든다. 세 모델 모두 차원을 줄여 저장할 수 있다. 0.6B Late는 토큰마다 벡터를 만들어 질의와 문서에서 맞는 부분을 더 세밀하게 비교하지만, 문서당 벡터 하나를 저장하는 방식과 인덱스 비용이 다르다. 질의로 논문을 찾는 작업에서는 질의에 검색 목적을 덧붙이고 문서 벡터는 재사용할 수 있다고 [모델 카드](https://huggingface.co/allenai/specter3-base)는 설명한다.

### 점수를 어떻게 읽어야 하나

Ai2의 SPECTER-Bench 전체 평균 nDCG@10은 SPECTER3 Base가 **0.828**, 기반 모델인 Harrier 0.6B가 **0.792**, SPECTER2 proximity가 **0.721**이었다. 학습에서 제외한 과제에서도 같은 순서로 **0.894**, **0.861**, **0.755**였다. nDCG@10은 관련 문서가 상위 열 개 안에서 얼마나 앞에 놓이는지 보는 지표다. 이 결과는 Ai2가 공개한 평가이며 모든 언어, 특허 분류, 실제 서비스 트래픽에서 그대로 재현된다는 뜻은 아니다.

특허 검색을 운영한다면 기존 키워드 검색과 Base를 동일한 특허 질의로 비교해 보되, 정확한 번호·출원인 검색과 개념 유사도 검색을 나눠 평가하는 편이 낫다.

출처: [Ai2 공식 X 발표](https://x.com/allen_ai/status/2130396866932003222) · [모델 카드](https://huggingface.co/allenai/specter3-base) · [공개 벤치마크](https://huggingface.co/datasets/allenai/specter-bench)
