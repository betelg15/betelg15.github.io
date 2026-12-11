---
title: "Concordia Island, 가상 마을에서 생성 에이전트의 장기 행동 평가"
date: 2026-12-12T00:20:00+09:00
tags: ["Multi-Agent","Simulation"]
summary: "Google DeepMind 연구팀이 수백 에이전트가 사는 가상 마을과 시간에 따른 행동·반응·일관성을 살피는 평가 틀을 공개했습니다."
draft: false
---

## 무엇이 공개됐나

Google DeepMind 연구팀의 Concordia Island 프리프린트가 12월 11일 한국시간 공개됐습니다. 가상 마을에서 수백 명의 생성 에이전트가 일하고, 교류하고, 일자리 변화 같은 사건을 겪습니다. 연구팀은 평소 행동을 시간에 따라 기록하고 사건 전후 반응을 대조하며, 결과가 개별 에이전트에서 마을 단위로 어떻게 나타나는지도 살핍니다. 공식 Concordia 저장소에는 이 환경의 예제 코드와 실행 문서가 있습니다.

## 개발자 관점

한 번의 대답을 채점하는 대신 같은 에이전트의 평소 상태, 사건 직후 변화, 장기 변화를 구분한다는 점이 핵심입니다. 업무 에이전트 평가에도 응답 정답률뿐 아니라 시간이 지나며 정책을 다르게 해석하거나, 실행 기록과 다른 주장을 하는지 보는 방식으로 응용할 수 있습니다.

가상 주민의 설문 답변과 서술은 모델이 만든 관측값입니다. 실제 사람의 감정, 정신 상태 또는 노동시장 반응의 예측으로 해석해서는 안 됩니다. 결과는 모델과 시뮬레이션 규칙에 의존하는 프리프린트 실험입니다.

- [Concordia Island 논문](https://arxiv.org/abs/2612.16981)
- [Google DeepMind Concordia 예제](https://github.com/google-deepmind/concordia/blob/main/examples/concordia_island/README.md)
