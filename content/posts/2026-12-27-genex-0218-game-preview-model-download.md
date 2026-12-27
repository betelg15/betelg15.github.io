---
title: "Genex 0.2.18: AI 게임 미리보기와 로컬 모델 다운로드 복구"
summary: "12월 24일 공개된 Genex 0.2.18은 새 게임의 Live 화면 로딩 오류와 Windows·Linux의 Inkling 2 Mini 다운로드 실패를 수정했다. 신형 모델 발표는 아니다."
date: "2026-12-27 11:10:00 +0900"
slug: "2026-12-27-genex-0218-game-preview-model-download"
tags: ["AI", "게임 개발", "Genex", "로컬 모델"]
---

X에서 여러 게임 엔진을 AI 에이전트로 다룰 수 있는 오픈소스 데스크톱 앱 Genex가 다시 소개됐다. 기존 0.2.17의 로컬 Muse Glimmer 지원과 달리, 이번에 확인한 최신 버전 0.2.18은 12월 24일 23:34(UTC)에 공개된 유지보수 업데이트다.

## 실제 변경점

- 새 게임에서 에이전트가 게임 페이지보다 다른 파일을 먼저 작성하면 Live 미리보기가 비어 있던 문제가 수정됐다. 이제 페이지가 만들어지기를 기다린 후 로딩한다.
- 12월 8일 이후 Windows·Linux PC에서 실패하던 Inkling 2 Mini 다운로드를 복구했다. 새 모델 출시나 성능 향상이 아니라 기존 모델의 배포 경로 수정이다.
- Godot 도구 오류 및 관리형 모델 다운로드 실패 원인 표시가 개선됐다.
- Unreal 플러그인의 배포 테스트가 작업 완료를 기다리는 방식도 조정됐으며, 연말 테마가 추가됐다.

## 팩트 체크

Genex는 Unreal Engine, Unity, Godot, Roblox 및 Three.js를 지원한다고 설명하고, 다양한 AI 도구와 로컬 모델을 연결하는 구조를 제공한다. 그러나 모든 엔진에서 완성된 게임을 동일한 품질로 자동 제작한다는 독립 검증은 확인되지 않았다. 이번 변경은 특히 에이전트가 파일을 생성한 순서 때문에 결과를 확인하지 못하는 문제를 줄이는 데 의미가 있다. 모델 메모리 요구 사항이나 실제 게임의 완성도는 별도 검증이 필요하다. 직접 설치하거나 실행하지 않았다.

## 출처

- [Genex 0.2.18 공식 릴리스](https://github.com/genex-games/genex-desktop/releases/tag/v0.2.18)
- [Genex 공개 프로젝트](https://github.com/genex-games/genex-desktop)
- [발견 출처 X](https://x.com/unjeon_auto/status/2136999075941892434)
