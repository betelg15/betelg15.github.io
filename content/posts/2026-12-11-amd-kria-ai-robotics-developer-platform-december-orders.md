---
title: "AMD Kria AI 로봇 개발 키트 주문 개시: CPU·GPU·NPU와 센서 보드를 분리한 구성"
slug: "amd-kria-ai-robotics-developer-platform-december-orders"
date: 2026-12-11T06:00:00+09:00
draft: false
tags: ["AMD Kria","로보틱스","ROS 2","엣지 AI"]
summary: "12월 10일 주문 개시. Ryzen AI Embedded X100 모듈과 FPGA 캐리어 보드의 역할을 구분했다."
---

AMD는 12월 10일 Kria AI Robotics Developer Platform 주문을 시작했다고 발표했습니다. 새 소식은 개발 키트의 주문 개시이며, Ryzen AI Embedded X100이나 Kria AI의 최초 발표는 아닙니다.

## 한 개발 키트 안에서 역할을 나눈 방식

Kria AI SOM은 Ryzen AI Embedded X100 계열 칩을 쓰는 계산 모듈입니다. AMD는 CPU를 제어와 작업 조율, GPU를 인식·추론, NPU를 저전력 추론에 배치하는 구성을 설명합니다. 센서와 통신 장치를 받는 쪽은 FPGA가 달린 캐리어 보드입니다. 따라서 기존 로봇의 센서 입력을 같은 보드에 연결할 수 있는지와, 실제 모델이 원하는 가속기에서 실행되는지는 각각 검토해야 합니다.

## ROS 2 지원과 기존 모델 이식은 별개

AMD Robotics Software Suite는 ROS 2와 ROCm 기반이며 시뮬레이션 및 참조 애플리케이션을 제공합니다. 기존 프로젝트의 의존성, CUDA 전용 연산, 카메라 드라이버가 자동으로 이전되는 것은 아닙니다. 산업용 검사 카메라 같은 작은 실험을 정한 뒤 지원되는 장치인지, 모델 입력부터 ROS 2 출력까지 지연이 어느 정도인지 순서대로 보는 편이 현실적입니다. 주문 발표는 국내 재고나 배송일 확약과 다릅니다.

- [AMD 주문 개시 발표](https://www.amd.com/en/blogs/2026/order-the-amd-kria-ai-robotics-developer-platform-now.html)
- [AMD Kria AI 플랫폼과 소프트웨어](https://www.amd.com/en/products/system-on-modules/kria/ai.html)
- [AMD Embedded 공개 게시물](https://x.com/AMDembedded/status/2131072763716600245)
