---
title: "OpenMOSS VideoGym: 익숙한 문제 56.34%, 새 규칙 조합은 0.59%"
date: "2026-12-22 06:00:00 +0900"
slug: "2026-12-22-openmoss-videogym-video-reasoning-generalization"
tags: ["AI","OpenMOSS","영상 생성","벤치마크"]
summary: "실험에 사용한 영상 데이터와 체크포인트 공개, 일반화 수준별 수치의 범위를 구분했다."
---

OpenMOSS가 [VideoGym 데이터와 모델](https://huggingface.co/collections/OpenMOSS-Team/can-video-generation-models-really-learn-to-reason)을 공개했다. 평가기는 최종 화면이 정답처럼 보이는지만 보는 대신 영상의 각 프레임을 확인한다. 중간에 규칙을 어겼다가 우연히 올바른 마지막 화면을 만든 경우를 구분하기 위해서다. VideoGym 자체 시험은 6단계 3,220문항이고, 다른 벤치마크의 500문항을 더해 일곱 번째 일반화 수준을 따로 본다.

LTX-2.3을 절차적으로 만든 훈련 영상 245,884개로 후학습한 뒤, 외부 모델이 프롬프트를 다시 쓰지 않은 상태에서 첫 생성 결과를 평가했다. 학습 범위와 같은 유형은 56.34%였지만, 규칙을 조합한 문제는 0.59%, 다른 과제는 0.61%였다. 외부 VBVR-Pro 평가에서는 4.60%였다. 수치는 [공개 모델 카드](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3)에 제시된 이 체크포인트의 결과다.

학습한 유형에서 영상 규칙을 지키는 것과 처음 보는 규칙을 조합하는 것은 다른 능력이다. 이 실험만으로 모든 영상 모델의 추론 능력이 없다고 말할 수는 없다. 다만 게임 시뮬레이션이나 작업 안내 영상에 쓰려면 보기 좋은 샘플과 별도로, 학습 때 없던 동작 순서에서도 중간 상태가 규칙을 지키는지 검사해야 한다는 근거는 된다.

- [논문](https://arxiv.org/abs/2612.19990)
