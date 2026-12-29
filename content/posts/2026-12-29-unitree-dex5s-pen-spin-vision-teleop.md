---
title: "Unitree Dex5-S: 펜 돌리기 강화학습과 단일 카메라 원격조작 공개"
description: "Unitree가 공개한 두 로봇 손 프로젝트의 범위와 시뮬레이션 성능을 공식 저장소에서 확인했다."
date: "2026-12-29 13:10:00 +0900"
slug: "2026-12-29-unitree-dex5s-pen-spin-vision-teleop"
tags: ["Robotics", "Reinforcement Learning", "Unitree", "Simulation"]
---

Unitree Robotics는 12월 28일 Dex5-S 로봇 손의 펜 돌리기와 영상 기반 원격조작 프로젝트 공개를 발표했다. 두 프로젝트는 로봇 손의 정교한 물체 조작을 연구하는 사례다.

## 펜 돌리기: 발표 수치의 조건

공식 Pen Spin 저장소는 사람의 펜 돌리기 동작을 참고한 SuperMimic 기반 강화학습과 시뮬레이션 평가 자료를 공개한다. 함께 제공되는 학습된 모델을 평가한 결과는 다음과 같다.

| 시뮬레이션 조건 | 성공 횟수 | 성공률 |
| --- | ---: | ---: |
| 추가 교란 없음 | 1,195 / 1,280 | 93.4% |
| 추가 교란 포함 | 1,105 / 1,280 | 86.3% |

10개 학습용 동작에 각각 128회 시험한 결과로, 처음 보는 모든 물체나 실제 로봇 손의 성공률을 뜻하지 않는다. 추가 교란 조건에서는 7.1%p 낮아졌다. 실제 로봇 영상과 시뮬레이션 통계는 별개다.

## 단일 카메라를 활용한 원격조작

Vision Teleop 프로젝트는 일반 USB 카메라 영상에서 사람의 손 동작을 추정하고 로봇 손 시뮬레이션으로 표현한다. CPU에서도 실행되는 MediaPipe 경로와 NVIDIA GPU가 권장되는 HaMeR 경로를 문서에서 구분한다. 실제 하드웨어 연결에는 공개 저장소에 포함되지 않은 전용 브리지 및 기기별 보정 자료가 필요하다고 명시한다.

## 의미와 한계

펜 돌리기 시연과 사람 손동작의 시각적 추정이라는 두 접근을 구분해서 봐야 한다. 전자는 학습된 동작을 평가하는 사례이고 후자는 카메라 입력으로 조작을 표현하는 사례다. 공개 자료가 연구 재현과 비교의 출발점이 될 수 있지만, 실제 장비에서의 전체 배포 가능성이나 장시간 신뢰성까지 검증한 것은 아니다. Pen Spin의 라이선스는 BSD-3-Clause이며 외부 구성요소의 라이선스는 별도다.

## 출처

- [Unitree 공식 발표 영상 (2026-12-28)](https://www.youtube.com/watch?v=JhUED_pOjqc)
- [Unitree Pen Spin 공식 저장소](https://github.com/unitreerobotics/unitree_dex5s_pen_spin)
- [Unitree Vision Teleoperation 공식 저장소](https://github.com/unitreerobotics/unitree_dex5s_vision_teleop)
- [X에서 확인한 소식](https://x.com/yicaichina/status/2137739582448021581)

공식 자료를 바탕으로 정리했으며 본 블로그에서 모델 또는 실제 장비를 직접 실행한 결과는 아니다.
