---
title: "Open Scenes: 한 장의 이미지를 조작 가능한 WebGPU 장면으로 만드는 도구"
date: 2026-12-10T20:50:00+09:00
slug: "open-scenes-webgpu-image-scene-harness"
tags: ["WebGPU","3D","Nano Banana 3"]
summary: "깊이·표면 방향·조명 자료를 추정하고, 별도로 만든 3D 물체와 결합하는 코딩 에이전트용 실험 도구다."
draft: false
---

개발자 ege oz가 12월 8일 공개한 Open Scenes는 한 장의 이미지를 바탕으로 브라우저에서 조작할 수 있는 장면을 만드는 실험 도구다. 새로운 이미지→게임 모델이 아니라, 코딩 에이전트가 이미지 분석과 3D 제작 도구를 묶어 쓰도록 만든 작업 환경이다.

## 이미지에서 얻는 정보와 따로 만드는 물체

개발자는 Nano Banana 3로 장면의 깊이, 표면 방향, 분할과 조명 참고 자료를 추정하고, 상호작용할 물체는 Blender에서 별도 메시로 만들어 장면에 맞춘다고 설명한다. 공개 데모의 세탁소에서는 조명을 켜고 위치를 움직여 볼 수 있다. 배경 전체를 정밀한 3D 모델로 복원한 결과와는 다르다.

## 60fps와 MIT가 적용되는 범위

저장소는 WebGPU 렌더링과 WebGL2 대체 경로를 설명하고, 데모를 60fps로 소개한다. 모든 기기나 새로 만든 장면에서 같은 속도를 보장하지는 않는다. 개발자도 원하는 효과를 얻기 위해 작업자가 반복해서 수정해야 한다고 밝혔다. 소스·셰이더·문서는 MIT지만, 외부 텍스처에서 파생한 장면 자산은 원본 라이선스를 따를 수 있다.

- [Open Scenes 공식 저장소](https://github.com/egeozin/open-scenes)
- [공개 데모](https://open-scenes.ege-017.workers.dev/)
- [공개 프로젝트 소개](https://x.com/nagi_aiwatch/status/2130842011771294156)
