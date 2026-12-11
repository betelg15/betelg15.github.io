---
title: "RF-DETR Atto·Femto·Pico: Jetson에서 다중 영상 추론량을 높인 경량 모델"
date: 2026-12-11T16:20:00+09:00
draft: false
tags: ["엣지 AI", "객체 탐지", "Jetson"]
summary: "Atto는 Jetson Orin Nano Super의 12개 스트림 시험에서 총 357FPS를 냈다. 새 모델 가중치의 라이선스는 Nano와 다르다."
---

Roboflow가 12월 10일 RF-DETR 탐지용 Atto, Femto, Pico를 발표했다. 기존 Nano보다 모델이 가벼워 한 기기가 여러 카메라의 영상을 처리할 때 각 영상의 프레임을 더 많이 남길 수 있다. 대신 탐지 정확도와 연산량을 함께 비교해야 한다.

제조사 시험은 Jetson Orin Nano Super에 30FPS 입력 스트림 12개를 넣고 ByteTrack으로 차량을 추적했다. Atto는 총 357FPS, 스트림당 약 30FPS였고 Nano는 총 140FPS, 스트림당 11.7FPS였다. 같은 영상에서 추적 ID 전환은 Nano의 300회 이상에서 Atto의 7회로 줄었다. 높은 처리량이 그 클립에서 추적에 유리했다는 뜻이지, 모든 영상에서 작은 탐지 모델이 더 정확하다는 뜻은 아니다. Raspberry Pi 5 CPU에서는 Atto도 약 5.8FPS에 그쳤다.

상용 배포 전 라이선스를 구분해야 한다. 새 탐지 가중치 3종은 Roboflow Platform Model License 1.0으로, Roboflow에서의 상용 배포는 포함하지만 자체 호스팅 상용 사용은 Enterprise 추가 옵션이 필요하다고 문서에 표시된다. Apache-2.0인 Nano 등 기존 탐지 가중치와 같은 조건이 아니다.

- [Roboflow 공식 측정과 발표](https://roboflow.com/blog/rf-detr-atto-femto-pico-edge)
- [RF-DETR 공식 문서](https://rfdetr.roboflow.com/latest/)
