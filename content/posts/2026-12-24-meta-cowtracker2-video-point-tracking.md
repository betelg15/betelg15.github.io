---
title: "Meta CoWTracker2 공개: 영상의 점 이동과 실제 움직임을 구분"
summary: "12월 22일 공개된 논문과 모델 카드에서 CoWTracker2의 위치·가시성·움직임 추정, 평균 AJ 73.3 및 비상업 연구 라이선스를 확인했다."
date: "2026-12-24 16:10:00 +0900"
slug: "2026-12-24-meta-cowtracker2-video-point-tracking"
tags: [AI, Computer Vision, Meta, Video]
---

Meta 연구진의 CoWTracker2 논문이 2026년 12월 22일 arXiv에 제출됐다. 공식 모델 카드에는 학습 가중치와 코드 저장소가 공개되어 있다. 이 모델은 영상에서 선택한 점을 여러 프레임에 걸쳐 추적하는 컴퓨터 비전 연구다.

## 어떤 정보를 추정하는가

기존 영상 추적은 화면 위치가 변했는지 확인하는 데 초점이 있다. CoWTracker2는 점의 화면상 위치와 가시성, 추정 신뢰도뿐 아니라 해당 점이 실제 3차원 장면에서 움직였는지에 대한 상태도 예측한다. 화면에서 움직이는 것과 실제 물체의 움직임은 다를 수 있기 때문에 영상 분석 연구에서 의미가 있다.

## 논문 수치 팩트체크

TAP-Vid와 RoboTAP의 네 가지 평가 데이터 평균 AJ(Average Jaccard)는 저자 보고 기준 CoTracker3 64.5, CoWTracker 71.3, CoWTracker2 73.3이다. 즉 직접적인 전작과 비교하면 2.0점 상승했다. 이 결과는 해당 평가 조건에서의 수치로, 모든 영상에서의 성공률을 의미하지 않는다.

## 공개 가중치와 제약

공식 Hugging Face 모델 카드는 3.9GB 가중치와 CUDA GPU 요구사항을 명시한다. 100프레임 처리에 약 20GB의 GPU 메모리가 필요하다는 설명도 있다. 가중치 파일 크기와 실제 실행 메모리는 다르다. 라이선스는 FAIR Noncommercial Research License이므로 상업 제품에 자유롭게 적용할 수 있다고 해석하면 안 된다.

영상 후반 제작 연구에서는 추적 대상의 위치가 안정적으로 유지되는지, 가려지는 순간에 얼마나 견고한지 등을 평가하는 것이 중요하다. 공개 가중치가 있다는 사실만으로 편집 서비스에서의 품질이나 실시간 속도가 확보되지는 않는다.

## 출처

- [CoWTracker2 논문 (2026-12-22)](https://arxiv.org/abs/2612.37752)
- [Meta 공식 모델 카드](https://huggingface.co/facebook/cowtracker2)
- [공식 연구 저장소](https://github.com/facebookresearch/cowtracker2)
