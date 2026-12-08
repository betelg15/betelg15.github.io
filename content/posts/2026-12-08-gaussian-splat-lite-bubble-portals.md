---
title: "Gaussian Splat Lite, 브라우저에서 3D 장면을 잇는 Bubble Portals 시연"
date: 2026-12-08T17:40:00+09:00
slug: "gaussian-splat-lite-bubble-portals"
tags: ["3DGS", "Three.js", "WebGPU", "3D 렌더링"]
summary: "개발 중인 Gaussian Splat Lite 2.0의 데모가 Gaussian Splatting 장면 사이를 실시간으로 이동하는 방법을 보여줍니다."
---

Three.js용 오픈소스 3D Gaussian Splatting 렌더러 **Gaussian Splat Lite(GSL)**의 개발자가 12월 7일 **Bubble Portals** 데모를 공개했다. 브라우저에서 비눗방울 같은 입구 너머로 다른 3D 장면을 보고, 그 입구를 통과하면 해당 장면으로 이동한다. **GSL 2.0의 정식 출시나 새 3D 생성 모델 발표가 아니라**, 개발 중인 셰이더 기능의 시연이다.

## 입구 너머 움직임이 이어지는 이유

3D Gaussian Splatting(3DGS)은 장면을 반투명하고 퍼진 작은 입자들로 표현하는 방식이다. 이 데모에서는 스캔된 장면과 별도로 입구 테두리, 빛, 불꽃도 스플랫으로 만들고, 셰이더로 위치·크기·투명도 등을 프레임마다 갱신한다. 개발자가 소개한 입자 물리는 이 불꽃이 움직임을 따라가다가 분리되고 떨어지는 효과를 가리킨다. **스캔한 장면의 모든 스플랫에 충돌 판정을 적용했다는 뜻은 아니다.**

입구 너머는 두 번째 카메라로 그린다. 입구를 보기만 할 때와 직접 지나갈 때 같은 시점 변환을 쓰므로, 옆으로 비켜 움직여도 장면의 원근감이 이어진다. 개발자 설명에 따르면 두 장면을 따로 정렬하고, 목적지 장면의 미리보기는 입구가 차지하는 화면 영역으로 제한했다. 전체 화면을 한 번 더 그리는 대신 실제로 보이는 부분만 그려 부담을 줄인 것이다.

제품에 적용한다면 3D 스캔을 한 장면씩 따로 보여주는 전시나 공간 투어에 먼저 써볼 만하다. 다만 이 데모만으로 모바일 성능이나 일반 충돌 엔진의 정확도를 판단할 수는 없다. 이 글은 공개 자료를 검토했으며 별도 성능 측정은 하지 않았다.

**출처:** [개발자의 데모 설명](https://www.reddit.com/r/threejs/comments/1yeq74u/bubble_portals_procedural_splats_persplat_physics/) · [Gaussian Splat Lite 공식 저장소](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite)
