---
title: "Seeed reComputer J6015: Jetson Thor 성능표와 다중 카메라 연결 조건"
date: 2026-12-21 15:20:00 +0900
slug: 2026-12-21-seeed-j6015-thor-sensor-io
tags: [AI, 엣지 컴퓨팅, 로봇, Jetson]
summary: "J6015는 Jetson AGX Thor T5000과 10GbE 4포트를 갖춘 장치다. 희소 FP4 최대 성능과 실제 영상 처리 성능은 다르다."
---

Seeed Studio가 Jetson AGX Thor T5000을 탑재한 엣지 AI 컴퓨터 **reComputer J6015**를 소개했다. 카메라 여러 대를 붙여 제조 검사나 로봇의 주변 인식 결과를 현장에서 처리하려는 개발자를 위한 장치다.

## 본체와 확장 구성

Seeed 문서에 따르면 J6015의 T5000 구성에는 10GbE 포트가 4개 있다. 같은 J601 계열의 T4000 구성은 3개다. 최대 8채널 GMSL2 카메라 연결은 **두 장의 GMSL 확장 보드**를 쓰는 구성으로 설명된다. 센서 구매 전에 필요한 확장 보드와 카메라 호환성을 따로 확인해야 한다는 뜻이다.

## 2,070 TFLOPS는 어떤 수치인가

공급자가 제시한 최대 2,070 TFLOPS는 T5000의 **희소 FP4** 연산 조건이다. 다중 카메라를 연결해 얻은 실제 영상 처리 속도도, 일반 정밀도에서 모든 모델에 적용되는 수치도 아니다.

여러 카메라를 쓰는 검사 장비라면 카메라 입력에서 결과 전달까지 걸리는 지연, 채널을 늘렸을 때 누락되는 프레임, 장시간 부하에서의 성능을 함께 보는 게 좋다. 해당 장치를 직접 시험하거나 실사용 처리량을 확인한 것은 아니다.

출처: [Seeed Studio J601 공식 문서](https://wiki.seeedstudio.com/jetson/recomputer_j601/getting_started/) · [Seeed Studio 공개 소개](https://x.com/seeedstudio/status/2134891629701959773)
