---
title: "Meta Universal Brain Model 공개: 다섯 가지 뇌신호를 공통 모델로 분석"
date: 2026-12-09T19:10:00+09:00
slug: meta-universal-brain-model
tags: ["Meta", "AI 연구", "뇌신호"]
draft: false
---

Meta가 사람의 뇌 활동 기록을 연구하는 **Universal Brain Model**의 Base 가중치와 코드를 공개했습니다. 두피 뇌파(EEG), 뇌자도(MEG), 두개강 내 뇌파(iEEG), 기능적 자기공명영상(fMRI), 기능적 근적외선 분광법(fNIRS)을 하나의 모델에서 다룹니다.

## 다섯 방식의 기록을 함께 학습

Meta의 모델 카드에 따르면 사전학습에는 약 11만 3천 시간의 공개 뇌 활동 기록이 사용됐습니다. 기록을 작은 단위로 쪼갠 뒤 일부를 가리고, 남은 정보에서 가려진 부분을 예측하도록 학습했습니다. 이미지·영상 같은 자극 정보가 제공된 데이터에서는 그 특징도 함께 예측했습니다. 입력 장치가 달라도 공통 표현을 학습하고, 연구 과제별로 재사용할 수 있도록 설계한 것이 핵심입니다.

## 논문 수치와 공개 체크포인트는 구분

Meta 연구진이 NeuralBench의 다섯 장치별 평가에서 가장 높은 종합 점수를 얻었다고 보고한 것은 **Large** 버전입니다. 아래 링크는 **Base** 모델 카드이며, Large의 수치를 Base 성능으로 해석하면 안 됩니다. 가중치의 이용 조건은 CC BY-NC 4.0입니다. 실험용 데이터에서 특정 과제를 분석한 결과로, 녹음 장치 없이 생각을 읽거나 임상 진단에 쓸 수 있다는 의미는 아닙니다.

출처: [Meta Base 모델 카드](https://huggingface.co/facebook/universal-brain-base) · [Meta 연구 코드·논문](https://github.com/facebookresearch/universal-brain) · [NeuralBench](https://facebookresearch.github.io/neuroai/stable/neuralbench)
