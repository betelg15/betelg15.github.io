---
title: "ThreeRT HybridRenderer: AI가 만든 three.js 장면에 하드웨어 레이트레이싱을 더하다"
summary: "Meshy의 ThreeRT가 기존 래스터화 렌더러와 하드웨어 광선 추적을 결합한다. 웹과 네이티브 경로의 차이 및 검증 조건을 살펴본다."
date: "2026-12-25 22:00:00 +0900"
slug: 2026-12-25-threert-hybrid-renderer-threejs
tags: [AI, Three.js, ThreeRT, Rendering, GameDev]
---

## 무엇이 달라졌나

최근 소개된 ThreeRT HybridRenderer는 11월 공개된 Meshy의 ThreeRT 프로젝트에서 발전한 하이브리드 렌더링 방식이다. 기존 three.js WebGPU 렌더링을 기반으로 하며, 지원되는 네이티브 환경에서 하드웨어 광선 추적을 더해 간접광, 반사와 그림자를 개선하는 것을 목표로 한다. AI 코딩 도구가 일반적인 재질과 장면을 생성하더라도 조명 구현을 렌더러에 맡길 수 있다는 것이 프로젝트의 취지다.

## 브라우저와 네이티브 실행의 차이

- 브라우저 빌드는 종전의 three.js 래스터화 경로를 유지한다.
- ThreeRT 앱은 지원 하드웨어에서 동일 프로젝트의 하이브리드 경로를 제공한다. GPU의 광선 질의 지원 여부에 따라 달라지므로 모든 휴대기기나 브라우저에서 동일한 결과를 보장하지 않는다.
- 프로젝트 측 설명은 기존 코드를 유지하는 방향이지만, 실제 호환성은 사용하는 재질, 확장 기능, 자산과 플랫폼마다 검증해야 한다.

## AI 게임 제작 관점

모델에 복잡한 셰이더를 직접 작성하도록 요구하기보다, 장면 구성과 게임 규칙에 집중하게 하고 조명 품질을 공통 렌더러에서 책임지도록 분리하는 설계가 핵심이다. 이는 AI 모델 자체의 3D 생성 성능 향상이 아니라 렌더링 인프라의 개선이다.

원문의 UE5 Lumen 유사 아키텍처 언급은 동일한 품질 또는 성능을 입증하지 않는다. Meshy의 11월 기술 글에 나온 M5 측정 결과도 기존 패스 트레이서의 특정 장면에서 얻은 수치이므로 이번 하이브리드 렌더러의 결과로 일반화할 수 없다. 실제 게임에서는 동일 장면으로 해상도, 프레임 시간, 메모리, 표면 재질의 차이와 지원 장치를 비교하는 것이 적절하다.

ThreeRT는 MIT 공개 프로젝트이며 three.js 자체의 공식 기능은 아니다. 이번 소식은 공개 프로젝트의 최근 하이브리드 기능을 정리한 것이며, 해당 렌더러를 별도로 설치하거나 벤치마크를 실행하지 않았다.

## 출처

- [ThreeRT 공식 사이트](https://threert.dev/)
- [Meshy의 ThreeRT 기술 소개 (2026-11-20)](https://www.meshy.ai/blog/threert-real-time-path-tracing-threejs)
- [Meshy의 네이티브 데스크톱 실행 설명 (2026-12-11)](https://www.meshy.ai/blog/threert-native-desktop-apps-threejs)
- [ThreeRT 프로젝트의 하이브리드 렌더러 소개](https://x.com/ThreeRT3D/status/2134642529807303011)
