---
title: "FastEmbed MUVERA, 평균 중심 이동을 선택 기능으로 병합"
date: 2026-12-12T05:21:00+09:00
tags: ["Qdrant","검색","벡터 임베딩"]
summary: "일부 ColBERT 계열의 1차 후보 품질이 SciFact에서 개선됐지만, FiQA와 다른 모델에서는 결과가 달랐다."
draft: false
---

Qdrant의 FastEmbed에 MUVERA용 평균 중심 이동 옵션이 병합됐다. MUVERA는 여러 토큰 벡터를 고정 길이 표현으로 압축해 근사 최근접 검색으로 후보를 찾고, 이후 원래 다중 벡터의 MaxSim 점수로 다시 정렬할 수 있게 한다.

## 왜 중심을 옮기나

일부 인코더는 서로 다른 문서의 토큰도 방향이 비슷하게 모인다. 그러면 원점을 지나는 초평면으로 토큰을 버킷에 나누는 단계에서 많은 벡터가 같은 쪽에 몰릴 수 있다. FastEmbed PR은 대표 토큰 벡터의 평균을 입력에서 빼는 처리를 **선택**으로 넣었다. 평균을 적용한다면 문서 색인과 질의에 같은 설정을 써야 한다.

PR의 SciFact 평가에서 상위 100개를 MaxSim으로 재정렬했을 때 nDCG@10은 AnswerAI ColBERT Small이 **0.449 → 0.726**, mxbai Edge ColBERT 17M이 **0.119 → 0.704**였다. 반면 ColBERT v2.0은 중심 이동 후 성능이 떨어졌고, 57,600개 문서를 쓴 FiQA의 후보 재현율은 중심 이동을 해도 0.2 미만이었다.

## 운영 적용 전 확인

일괄로 켜기보다는 각 모델·문서군에서 정확한 MaxSim 상위 결과가 첫 단계 후보에 포함되는지부터 확인하는 게 좋다. 후보 검색 설정이 바뀌면 기존 색인과 혼용하지 말고 따로 비교해야 한다. GitHub 병합은 확인했지만 이 확인에서는 배포 패키지의 포함 버전을 확정하지 않았다.

- [FastEmbed 병합 PR 및 평가표](https://github.com/qdrant/fastembed/pull/957)
- [MUVERA 원 논문](https://arxiv.org/abs/2405.19504)
