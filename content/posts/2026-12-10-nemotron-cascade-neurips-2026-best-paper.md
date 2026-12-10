---
title: "NeurIPS 2026 최우수 논문 Nemotron-Cascade: 분야별로 순차 강화학습"
date: 2026-12-10T21:20:03+09:00
draft: false
slug: "nemotron-cascade-neurips-2026-best-paper"
tags: ["NeurIPS","강화학습","NVIDIA"]
summary: "14B 모델의 코딩 벤치마크 결과와 2026년 수상, 2025년 모델 공개를 구분했습니다."
---

NeurIPS 2026이 NVIDIA 연구진의 Nemotron-Cascade를 메인 트랙 최우수 논문 중 하나로 발표했다. 이번 소식은 수상이며, NVIDIA 연구 페이지의 연구 공개일은 2025년 12월 15일이다. 새 14B 모델의 출시로 해석할 필요는 없다.

## 여러 분야를 한꺼번에 섞지 않았다

Cascade RL은 서로 다른 분야의 문제를 한 강화학습 단계에 모으는 대신 분야별로 순서대로 학습시키는 방식이다. 문제 유형마다 답변 길이와 채점 속도가 달라 한 번에 섞어 돌리기 어렵다는 점에 착안했다. 논문은 일반 지시 모드와 긴 추론 모드를 하나의 모델에서 제공하는 방안도 다룬다.

## 14B가 671B를 앞선 범위

NVIDIA는 Nemotron-Cascade-14B-Thinking에 최대 64K 토큰의 추론 예산을 두고 평가했을 때 LiveCodeBench v5·v6에서 지도학습 교사인 DeepSeek-R1-0528을 앞섰다고 보고했다. 이 수치는 해당 코딩 문제, 모델과 추론 설정에 묶여 있다. 다른 종류의 코딩 업무, 일반 대화, 실제 응답 지연이나 운영 비용까지 14B가 앞섰다는 결과가 아니다.

업무 적용을 판단한다면 동일한 출력 예산과 제한 시간으로 모델을 비교하고, 다음 분야를 순차 학습시킨 뒤 앞선 분야 점수가 유지되는지도 따로 확인하는 편이 좋다. 가중치 이용 조건은 연구 페이지에 연결된 라이선스를 확인해야 한다.

- [NeurIPS 2026 최우수 논문 공식 발표](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/)
- [NVIDIA 연구 페이지: 논문·가중치·라이선스](https://research.nvidia.com/labs/nemotron/nemotron-cascade/)
