---
title: "NeDO Houdini 포트 1.0.0, Windows·NVIDIA에서 천 물리 노드 공개"
date: 2026-12-10T10:40:01+09:00
slug: nedo-houdini-100-windows-nvidia-cloth
tags: ["Houdini", "NeDO", "물리 시뮬레이션"]
draft: false
---

[NeDO Houdini 포트 1.0.0](https://github.com/Nuuuuk/nedo-houdini/releases/tag/v1.0.0)이 공개됐다. 이전 브라우저용 NeDO Web Sim과는 별도 구현이다. [공개 코드](https://github.com/Nuuuuk/nedo-houdini)는 Houdini에서 천 메시와 충돌 물체를 받아 GPU로 계산하는 SOP 노드를 제공한다.

개발자 문서는 Windows와 NVIDIA GPU만 지원한다고 밝히며, Windows 11·Houdini 22.0.466·RTX 3090 Ti에서 시험한 환경을 명시한다. 배포판이 Houdini의 기존 Vellum 제약을 전부 대체하는 것은 아니다. 예를 들어 일부 봉합점은 입력으로 받을 수 있지만 다른 Vellum 제약은 건너뛴다고 문서에 적혀 있다.

[X의 사용자 시험](https://x.com/MysteryPancake1/status/2130810835048321305)에서는 강성 비율이 높은 장면에서 시뮬레이션이 불안정했다고 보고했다. 한 사람의 사례라 일반화할 수 없지만, 개발자 문서에도 초기 침투 등 실패 조건이 나와 있다. 제작에 넣기 전에는 익숙한 천 장면에서 기존 솔버와 결과를 비교할 만하다.
