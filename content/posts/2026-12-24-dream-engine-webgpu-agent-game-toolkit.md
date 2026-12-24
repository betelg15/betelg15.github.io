---
title: "Dream Engine: AI 코딩 에이전트를 위한 WebGPU 게임 개발 도구"
summary: "TypeScript 기반 MIT 공개 도구의 코드 중심 장면 구성과 시각 검증, 성능 측정 방식 및 WebGPU 제약을 살펴봅니다."
date: "2026-12-24 16:20:00 +0900"
slug: "2026-12-24-dream-engine-webgpu-agent-game-toolkit"
tags: [Game Dev, WebGPU, AI Agent]
---

LSP Game Studio가 공개한 Dream Engine은 시각 편집기보다 코드를 중심으로 제작하는 TypeScript 기반 3D 웹 게임 개발 도구다. 최근 개발자가 공개한 예제 소개와 저장소 README에서 프로젝트의 현재 구조를 확인했다. MIT 라이선스이며 WebGPU를 지원하는 브라우저를 대상으로 한다.

## AI 에이전트에 맞춘 구조

- 별도 장면 편집기 대신 TypeScript와 데이터로 화면을 구성한다.
- 렌더링과 게임 규칙을 분리하며, GPU UI의 위치와 텍스트를 검사할 수 있다.
- 헤드리스 브라우저에서 동일한 시점의 화면을 캡처하고 구조화된 실행 결과와 오류를 확인할 수 있다.
- 프레임 시간과 렌더러 통계를 관찰할 수 있으며, 번역되지 않은 화면 텍스트의 검사 기능도 제공한다.

에이전트가 코드를 작성하더라도 시각 결과가 의도대로 나오는지는 별개다. 반복 가능한 스크린샷과 테스트 결과를 작업 과정의 증거로 삼는 접근이 특히 눈에 띈다.

## 확인해야 할 부분

개발팀의 소규모 실제 프로젝트를 위한 도구로, README는 정식 패키지형 소비자 제품이 아니며 API가 변할 수 있다고 밝힌다. 일반적인 강체 물리 엔진, 네트워킹 및 WebGL 대체 렌더러는 포함되지 않는다. 게임 규칙과 콘텐츠의 재미는 별도로 설계하고 사람의 플레이테스트도 거쳐야 한다. 공개 예제는 개발팀의 결과이며 다른 프로젝트에서도 같은 품질이나 성능이 보장되는 것은 아니다.

## 원문

- [Dream Engine 공식 저장소](https://github.com/LSP-Game-Studio/dream-engine) (2026-12-24 확인)
- [개발자의 공개 WebGPU 테스트 장면 소개](https://www.reddit.com/r/aigamedev/comments/1yqrj71/i_made_an_opensource_webgpu_game_toolkit_for/)
