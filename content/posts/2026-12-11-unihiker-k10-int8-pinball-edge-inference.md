---
title: "ESP32-S3에서 74.8KB 신경망으로 핀볼 플리퍼 제어"
date: 2026-12-11T17:10:00+09:00
summary: "UNIHIKER K10 한 대에서 게임 물리와 INT8 추론이 어떻게 시간을 나누는지 살펴봅니다."
draft: false
tags:
  - "ESP32-S3"
  - "TinyML"
  - "Edge AI"
---

Jack Dunn이 12월 9일 [UNIHIKER K10 자동 핀볼 프로젝트](https://www.schematik.io/projects/self-playing-ai-pinball-on-unihiker-k10-ksq9)를 공개했다. ESP32-S3 보드 하나에서 핀볼 게임을 그리고, 자체 학습한 신경망이 플리퍼를 제어한다. 카메라로 실물 핀볼을 읽는 시스템이 아니라 같은 기기에서 실행되는 게임의 상태를 입력으로 쓴다.

## 추론과 게임의 시간 예산

제작자에 따르면 INT8 가중치는 74.8KB이며, SIMD를 쓴 추론은 회당 약 1.4ms로 초당 60회 실행된다. 물리 시뮬레이션은 초당 120회다. 1.4ms는 추론 자체이며 렌더링과 입력 지연을 합친 숫자가 아니다. 내장 화면과 스피커도 같은 보드에서 구동된다.

## 작은 모델을 평가하는 방법

이 사례의 강점은 상태 입력과 행동 범위를 좁혀 모델이 게임과 같은 하드웨어에서 돌도록 한 점이다. 다른 임베디드 프로젝트에 적용한다면 평균 추론 시간뿐 아니라 화면 갱신과 오디오가 겹칠 때의 지연과 메모리 여유를 함께 보자. 제작자는 C++ 펌웨어를 제공하지만, 이 수치가 다른 ESP32 보드나 센서 입력에서도 나온다는 검증은 아니다.

출처: [제작자 프로젝트](https://www.schematik.io/projects/self-playing-ai-pinball-on-unihiker-k10-ksq9) · [공개 X 게시물](https://x.com/embedsys/status/2131055415576125722)
