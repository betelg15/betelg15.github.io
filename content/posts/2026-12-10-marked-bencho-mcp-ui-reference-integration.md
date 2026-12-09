---
title: "Marked의 Bencho 연동: 코딩 에이전트가 UI 예시와 사운드를 찾는다"
date: 2026-12-10T04:20:22+09:00
slug: marked-bencho-mcp-ui-reference-integration
tags: [MCP, Marked, Bencho, React]
draft: false
---

[Marked 개발자 발표](https://x.com/noechague/status/2130739260156203473)에 따르면 디자인 참고 자료 서비스 Marked가 첫 통합으로 Bencho를 연결했다. 에이전트에서 Marked MCP에 디자인 예시를 요청하면, Bencho의 큐레이션 예시·컴포넌트·UI 사운드도 참고 대상으로 사용할 수 있다는 설명이다.

## 스크린샷만으로는 전달하기 어려운 동작을 참고

[Marked](https://marked.dev/)는 사용자가 보관한 예시를 hover·scroll·drag 등 동작으로 찾고, 에이전트에서 MCP로 읽는 흐름을 제공한다. [Bencho](https://bencho.dev/about)는 직접 조작해 볼 수 있는 React 컴포넌트, 원작자를 표시한 사례 모음, 인터페이스용 합성 사운드를 제공한다. 예를 들어 슬라이더를 요청할 때 색이나 배치뿐 아니라 드래그 동작과 피드백 음을 참고 자료로 지정할 수 있다.

검색 결과로 예시를 찾는 것과 프로젝트에 코드를 복사할 권한은 별개다. Bencho는 무료 블록에 MIT 라이선스를 명시하고 전체 소스와 자체 MCP 접근은 Pro 기능으로 안내한다. Marked 연동이 그 범위를 바꾼다는 설명은 확인되지 않아, 실제 적용 전에는 항목별 출처와 라이선스를 확인해야 한다.
