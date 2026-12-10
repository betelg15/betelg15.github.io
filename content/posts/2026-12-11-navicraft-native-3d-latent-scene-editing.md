---
title: "NaviCraft: 여러 시점의 이미지를 따로 바꾸지 않고 3D 장면을 편집한다"
slug: "navicraft-native-3d-latent-scene-editing"
date: 2026-12-11T05:00:00+09:00
draft: false
tags: ["3D 생성","Gaussian Splatting","AI 연구"]
summary: "3D 잠재 표현으로 편집하는 NaviCraft의 방식과 아직 공개되지 않은 재현 자료를 살펴봅니다."
---

[NaviCraft 연구 페이지](https://yecongwan.github.io/NaviCraft/)는 장면 속 물체를 추가하거나 지울 때 각 카메라 이미지를 따로 수정하는 대신, 장면 전체를 나타내는 3D 잠재 표현에서 편집하는 방법을 소개합니다. 결과는 3D Gaussian 프리미티브로 복원됩니다.

## 서로 다른 각도에서 같은 변경을 유지하는 문제

NaviVAE는 여러 이미지의 특징을 모아 장면 표현을 만들고, NaviCraft는 텍스트 지시로 그 표현을 바꿉니다. 연구진은 편집 짝을 만드는 NaviEdit-1M에서 멀티뷰 샘플 100만 건과 별도의 단일 시점 샘플 20만 건을 소개합니다. 다각도에서 수정한 물체가 유지되는지뿐 아니라, 지시하지 않은 장면이 남아 있는지도 평가 대상입니다.

[공식 저장소](https://github.com/yecongwan/NaviCraft)는 소스 코드가 내부 검토 중이라고 표시합니다. 논문과 예제를 볼 수 있지만 동일한 결과를 바로 재현할 수 있다는 뜻은 아닙니다. 코드·가중치·데이터의 공개 범위와 라이선스가 확인되면, 지시 반영률과 편집하지 않은 영역의 보존을 독립적으로 검증하는 게 좋겠습니다.
