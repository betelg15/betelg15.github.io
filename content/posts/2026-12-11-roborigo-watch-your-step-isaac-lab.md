---
title: "Roborigo에 발 디딜 곳을 예측하는 보행 정책을 옮겼다: Isaac Lab 재현 결과"
date: 2026-12-11T17:50:00+09:00
draft: false
tags:
  - Robotics
  - Isaac Lab
  - Reinforcement Learning
summary: "ZerothRobot이 21자유도 Roborigo에 Watch Your Step을 포팅했다. 공개 보고서의 장애물 실험은 고정 시드의 시뮬레이션이며 실기 결과는 아니다."
---

ZerothRobot이 21자유도 휴머노이드 Roborigo에서 **Watch Your Step** 보행 정책을 재현한 코드와 평가 보고서를 공개했다. 앞서 공개한 브라우저 시뮬레이터가 기체와 제어 정책을 살펴보는 데 초점을 맞췄다면, 이번 작업은 Unitree G1을 대상으로 한 연구의 발 디딤 위치 예측 방식을 다른 기체로 옮긴 사례다.

## 지형 전체 대신 다음 발 주변만 본다

원 연구의 예측기는 로봇 자체의 상태와 속도 명령으로 다음 두 발의 위치를 먼저 추정한다. 제어 정책에는 넓은 높이 지도 전체가 아니라 예측한 위치마다 7×7 크기로 샘플링한 지형 정보가 들어간다. 지형을 보는 범위를 줄이면서도 발판이나 틈처럼 다음에 디딜 곳의 높이가 중요한 장애물은 구분하는 방식이다.

## 결과를 읽는 법

공개 보고서는 Roborigo의 URDF v2.2, Isaac Sim 5.1, Isaac Lab 2.3.0을 사용했다. 팀이 기록한 재현 환경은 24GB RTX 4090 두 장과 RAM 64GB다. 이는 보고된 실험 구성이지 실행 최소 사양이 아니다.

평가에서는 고정 지형 시드로 10초 동안 초속 0.5m 전진을 명령했다. 외란을 넣지 않은 설정에서 난이도 5의 목표 거리 달성률은 81.1%, 난이도 10은 65.0%였다. 이 수치는 **목표 거리 5m 중 실제 이동한 비율**이며 장애물을 통과한 에피소드의 비율이 아니다. 같은 두 난이도에서 시간 제한 전에 종료된 에피소드는 각각 1.2%와 7.2%였다. 지형 종류별 결과는 별도로 공개되지 않았다.

**실기 검증은 별개다.** 원 논문은 Unitree G1 실기 전이를 보고했지만, 이번 Roborigo 포팅의 수치는 시뮬레이션에서만 얻었다. 포팅 저장소는 MIT이며, 로봇 모델과 시뮬레이터 등 별도 구성 요소의 조건은 각각 확인해야 한다.

- [ZerothRobot 포팅 코드와 재현 보고서](https://github.com/ZerothRobot/roborigo-WYS)
- [원 논문: Watch Your Step](https://arxiv.org/abs/2610.29612)
- [기존 Roborigo 브라우저 시뮬레이터 소개](https://betelg15.github.io/posts/roborigo-open-humanoid-21dof-browser-simulator/index.html)
