---
title: "Edinburgh Through the Lens: 지도·LiDAR로 도시를 만들고 AI 코딩으로 Blender 장면을 구성한 사례"
summary: "최근 X에서 다시 소개된 12월 공개 프로젝트다. 실제 지리 데이터와 절차적 모델링, 렌더링 후처리를 구분하고 코드와 에셋의 라이선스 범위를 확인했다."
date: "2026-12-28 21:10:00 +0900"
slug: "2026-12-28-edinburgh-procedural-blender-geodata-reconstruction"
tags: ["AI 코딩", "Blender", "GIS", "3D"]
---

최근 X에서 다시 소개된 Edinburgh Through the Lens는 제작자 w1379가 Codex와 GPT-6.3 Astra를 활용해 에든버러 구시가지 일부를 Blender의 편집 가능한 장면으로 만든 공개 프로젝트다. 12월 초중순부터 공개된 사례이며 오늘 새로운 모델이 출시된 것은 아니다. 공식 저장소는 지도와 고도 데이터, Python 스크립트를 기반으로 하는 제작 과정을 공개한다.

## 단일 사진 생성과 다른 작업 흐름

OpenStreetMap의 거리 정보와 Scottish Public Sector LiDAR 고도 자료를 활용해 Waverley Bridge부터 Royal Mile까지 지형·거리의 기본 구조를 구성했다. 이후 건물의 외관, 창, 계단, 지붕 등은 절차적 장면 요소로 구축한다. 실제 거리 사진은 구도와 색조를 참고하는 데 사용됐다고 제작자는 설명한다. 도시 전체를 정밀 복원하거나 실제 내부 공간을 모두 구현한 것은 아니다.

같은 기본 장면으로 정지 화면용 프로젝트와 카메라 이동용 프로젝트를 별도로 생성한다. 공개 설명에는 정지 화면 14개, 카메라 이동 14개, 1,000프레임의 릴 프로젝트와 44초 영상, 360도 파노라마 두 곳이 명시되어 있다. 렌더는 Blender Cycles를 기반으로 하고 공개된 결과물에는 NVIDIA DLSS 5 후처리가 적용됐다. 기본 Cycles 빌드는 DLSS 추가 기능 없이도 실행할 수 있다는 설명이다.

## 게임용 도시 에셋으로 검토한다면

이 사례의 강점은 프롬프트로 생성한 화면이 아니라, 데이터로 설명되고 다시 편집할 수 있는 장면 구조다. 실제 게임에서는 배경 모델의 완성도 외에도 프레임 시간, 메시 크기, 충돌 형상, 이동 가능한 영역, LOD 품질을 검증해야 한다. 제작자 역시 먼 배경은 실루엣과 차폐 위주이고 일부 상점은 창 안쪽 깊이만 구현했다고 밝힌다. 게임에서 자유롭게 탐색 가능한 도시라는 보장은 없다.

현재 저장소 안내는 자체 코드와 문서에 MIT, 자체 3D 모델·장면·렌더에는 CC BY 4.0을 적용한다. 지도·고도·폰트·재질 등 외부 소스는 별개 라이선스이므로 재사용 전 해당 목록을 확인해야 한다. 이 글은 저장소 문서 확인에 한정했으며 실행, 렌더, 재현 시간 측정은 하지 않았다.

## 출처

- [X 소개](https://x.com/LiuGuang710820/status/2137508663103545471)
- [제작자 공식 저장소](https://github.com/w1379/Edinburgh-Through-the-Lens)
- [영문 README](https://github.com/w1379/Edinburgh-Through-the-Lens/blob/main/README.en.md)
- [제3자 소재와 라이선스 목록](https://github.com/w1379/Edinburgh-Through-the-Lens/blob/main/THIRD_PARTY.md)
