---
title: "NVIDIA Microduck 시연: Jetson은 실제 장비, 로봇 몸체는 시뮬레이션"
date: "2026-12-22 08:50:00 +0900"
slug: "2026-12-22-nvidia-microduck-isaac-jetson-hil"
tags: ["NVIDIA", "로보틱스", "시뮬레이션"]
summary: "Jetson에서 AI와 제어기를 실행하고 Isaac Sim에서 Microduck을 움직인 시연의 범위를 구분했다."
---

NVIDIA가 [Microduck의 시뮬레이션 연동 사례](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)를 공개했다. 공개 시연에서 실제 장비로 사용한 것은 Jetson이며, 움직인 오리 로봇은 시뮬레이션 안에 있었다. 따라서 파란 공에 다가가는 영상은 실물 로봇의 자율주행 검증 결과가 아니다.

## 어느 장비에서 무엇이 실행됐나

Jetson Orin Nano는 에이전트 앱과 Pollen의 로봇 제어기를 실행한다. 사용자 요청을 이해하고 도구를 고르는 Nemotron 3.5 Bolt E2B와 카메라 화면을 해석하는 Cosmos 3 Edge도 Jetson에서 실행한다. 별도 GPU 워크스테이션은 Isaac Sim과 Newton 물리 엔진으로 오리의 몸체와 관절, 카메라 등 센서 입력을 모사한다. NVIDIA는 이 구성에서 앉기, 일어서기, 주변 사물 설명, 공에 접근하기, 구르기를 시연했다.

## 같은 API가 어디까지 보장하나

앱이 사용하는 명령과 센서 인터페이스를 시뮬레이션과 실물에 공통으로 두면, 실제 로봇이 없어도 목표 보드에서 앱을 실행하며 같은 장면을 반복할 수 있다. 하지만 같은 API를 사용한다고 실제 카메라의 지연, 바닥 마찰, 시야 가림에서 결과까지 같아지는 것은 아니다. 이번 글은 실물 연동을 후속 글의 범위로 명시했다. 두 환경을 비교할 때는 같은 명령에서 완주율과 사람이 중단해야 했던 횟수를 따로 기록할 만하다.

* [NVIDIA 기술 글: Microduck과 Isaac Sim](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)
