---
title: "텐센트 Hy3D PolyGen 3.0, 이미지와 고해상도 메시에서 저폴리곤 모델 생성"
date: 2026-12-10T11:10:15+09:00
slug: tencent-hy3d-polygen-30-low-poly
tags: ["Tencent","3D","게임 에셋"]
draft: false
---

텐센트가 3D 최적화 모델 Hy3D PolyGen 3.0을 Pro와 Flash로 공개했다. [텐센트의 제품 안내](https://cloud.tencent.com/act/pro/hy3d#polygen)와 [Flash 이미지 입력 API](https://cloud.tencent.com/document/product/1823/141651), [Flash 메시 입력 API](https://cloud.tencent.com/document/product/1823/141808)를 보면, 한 장의 이미지에서 저폴리곤 모델을 생성하거나 기존 고해상도 메시를 저폴리곤 메시로 바꾸는 두 경로가 있다.

## 4K는 텍스처 해상도가 아니다

텐센트가 내세운 4K는 정점을 놓을 수 있는 공간의 정밀도를 가리킨다. 4K 텍스처를 생성한다는 말이 아니다. 발표는 최대 6만 면까지 조절하는 기능, 사각형 면 생성, 자동 부품 분할을 안내한다. Flash에서 최단 15초라는 수치는 회사가 제시한 최선 사례이며 입력마다 같은 시간이 걸리지는 않는다.

## 실제 게임 에셋에서는 무엇을 확인할까

이미 원본 메시가 있는 팀이라면 이미지를 다시 해석하게 하는 것보다 메시 입력 경로가 기존 실루엣과 부품 구성을 얼마나 보존하는지 비교해볼 만하다. 면 수가 줄어도 관절 주변의 엣지 흐름, UV, 엔진에서 삼각형으로 변환한 뒤의 실제 면 수는 별도로 확인해야 한다. [Hy 3D Studio](https://3d.hunyuan.tencent.com/studio/creation/model/low)와 API가 제공되지만, 지역별 접근 조건이나 실제 처리 시간은 독립적으로 확인하지 않았다.
