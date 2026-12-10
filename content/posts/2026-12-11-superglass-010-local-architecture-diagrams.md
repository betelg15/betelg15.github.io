---
title: "Superglass 0.1: 사람과 에이전트가 함께 그리는 로컬 아키텍처 다이어그램"
slug: "superglass-010-local-architecture-diagrams"
date: 2026-12-11T01:50:00+09:00
draft: false
tags: ["아키텍처","MCP","다이어그램"]
summary: "같은 로컬 다이어그램을 브라우저·CLI·MCP·HTTP에서 편집하는 초기 공개 버전입니다."
---

Superglass는 12월 10일 **0.1.0**을 공개했습니다. 로컬에서 실행되는 소프트웨어 아키텍처 다이어그램 편집기로, 브라우저에서 서비스를 그리는 사람과 CLI·MCP·HTTP로 편집하는 에이전트가 같은 다이어그램을 다룰 수 있습니다. 여러 계층을 평면으로 따로 그린 뒤 3D로 쌓아 보고, 상위 구성도에서 하위 다이어그램으로 내려갈 수 있습니다.

서버, 큐, 모델 게이트웨이, 데이터베이스를 순서대로 나열하는 것보다 운영·데이터·서비스 층을 따로 그리는 팀에 적합합니다. 도구에 부하 모의 기능이 있지만 입력한 모델을 시각적으로 점검하는 데 가깝습니다. 실제 운영 병목이나 수용량을 검증했다는 뜻은 아닙니다.

프로젝트는 소스에 MIT 라이선스를 적용하지만 포함된 AWS 아이콘은 별도 조건이라고 안내합니다. 또한 PNG·PDF·영상·3D 내보내기에는 저장소가 안내하는 별도 브라우저 구성 요소가 필요하고, SVG·PowerPoint·JSON은 그 없이 사용할 수 있다고 설명합니다.

- [공식 0.1.0 릴리스](https://github.com/royosherove/superglass/releases/tag/v0.1.0) · [프로젝트 문서](https://github.com/royosherove/superglass)
