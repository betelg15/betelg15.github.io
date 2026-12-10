---
title: "NeDO Web Sim 0.5.0: WebGPU에서 천·연체 시뮬레이션을 함께 처리"
date: 2026-12-10T10:10:03+09:00
slug: nedo-web-sim-050-webgpu-cloth-soft-body
tags: ["WebGPU","Three.js","물리 시뮬레이션"]
draft: false
---

[NeDO Web Sim](https://github.com/scottstts/NeDO-Web-Sim)의 0.5.0 변경이 공개됐다. [X 소개](https://x.com/s21walker/status/2130813843253448884)는 천과 여러 연체 오브젝트가 움직이는 장면을 보여준다. 기존 NeDO 연구와 별개로, 브라우저용 구현은 신경망 추론과 물리 계산을 WebGPU에서 처리하고 Three.js 장면에 연결할 수 있도록 만든 라이브러리다.

저장소는 Apple M5와 Chrome의 WebGPU를 이용한 자체 수치를 공개한다. 예를 들어 3겹 천 장면은 FP32에서 57.8FPS, f16에서 72.2FPS로 제시됐지만, 더 촘촘한 천 장면은 같은 표에서 21.1FPS와 27.5FPS로 내려간다. 다른 장면이나 정밀도 설정에서 같은 속도를 기대할 수 없다는 점이 핵심이다.

웹 게임에 적용할 때는 시뮬레이션만의 수치와 실제 화면 렌더링을 같이 돌렸을 때의 프레임을 따로 재는 편이 좋다. 모델·메시 규모, 충돌 물체 수와 브라우저의 WebGPU 지원에 따라 병목이 달라진다.
