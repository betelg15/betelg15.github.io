---
title: "SplatGen 5.4 발표: Blender에서 편집 가능한 Gaussian Splat의 범위"
summary: "개발자가 5.4 공개와 Pro 전용 재질·조명 편집 기능을 소개했다. 기존 5.3 문서 및 Blender의 네이티브 지원과 구별하고, 창작한 3D 장면에 한정해 의미를 살펴본다."
date: "2027-01-02 08:30:00 +0900"
slug: "2027-01-02-splatgen-54-editable-blender-scenes"
tags: ["Blender", "3D", "Gaussian Splatting", "게임 제작"]
---

1월 2일 Shehab Mekky는 Blender에서 제작한 3D 장면을 Gaussian Splat으로 표현하는 애드온 SplatGen 5.4의 공개를 알렸다. 하루 앞서 개발자가 공개 포럼에 올린 설명은 어떤 편집 기능을 지원하는지와 무료·유료 버전의 차이를 추가로 밝힌다.

## 무엇을 발표했나

- 개발자는 Blender 5.3을 대상으로 Windows와 Linux 버전을 소개했다. SplatGen의 버전 5.4와 Blender의 버전 5.3은 서로 다른 번호다.
- 개발자 설명에 따르면 유료 Pro의 자체 처리 기능은 표면 색상과 재질 정보, 물체 구분 등을 보존하여 조명과 외관을 다시 편집하는 기능을 제공한다. 무료 버전에 같은 기능이 모두 포함된다는 뜻은 아니다.
- 공개 예시는 Blender Foundation의 CC BY Barbershop 장면이라고 개발자가 명시했다. 다른 장면을 사용한다면 원본 자산의 라이선스와 사용 범위는 개별적으로 확인해야 한다.

## Blender의 네이티브 기능과 차이

Blender 개발 공식 블로그는 2026년 10월 30일 Blender 5.3에서 Gaussian Splat의 초기 가져오기·편집·렌더링 기능을 소개했다. 기존 3D 메시와 달리 다수의 공간적 가우시안 분포로 시각 정보를 표현하는 방식이다. SplatGen은 Blender 본체의 기능이 아니라 별도의 애드온으로, 이미 직접 제작한 가상의 장면을 다른 시각 표현으로 다루는 작업에 초점을 맞춘다.

## 개발자 관점의 의미와 제한

게임이나 영상 제작에서 기존 메시·재질 원본을 유지한 채 추가 시각 표현을 검토할 수 있다는 점이 흥미롭다. 그러나 Gaussian Splat이 캐릭터의 스킨, 애니메이션, 충돌 판정이나 게임 엔진의 기존 메시를 자동으로 대체하는 것은 아니다.

조사 시점에 판매 페이지의 버전 기록과 기술 문서는 아직 5.3 계열을 표시하고 있었다. 따라서 5.4의 기능과 운영체제 범위는 개발자의 신규 공개 발표 기준이며, 설치 가능 여부, 최종 호환성, 실제 시각 품질이나 성능까지 독립적으로 확인한 것은 아니다. 이번 글은 제품 발표의 범위와 제한만 다루며 실제 장면 처리 또는 모델 학습을 수행하지 않았다.

## 원본 출처

- [개발자 X 공개 발표](https://x.com/JELLY_FISH_MKY/status/2139084289656397872)
- [개발자의 5.4 공개 설명](https://www.reddit.com/r/GaussianSplatting/comments/1yz3eh6/relightable_gaussian_splats_in_blender_with_aovs/)
- [SplatGen 기존 버전 공식 문서](https://superhivemarket.com/products/splatgen/docs)
- [Blender 개발 공식 블로그](https://code.blender.org/2026/10/splatting-the-gaussians-into-blender/)
