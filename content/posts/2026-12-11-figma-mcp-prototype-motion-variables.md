---
title: "Figma MCP가 프로토타입 연결을 편집한다: 모션 변수까지 이어지는 설계 인계"
slug: "figma-mcp-prototype-motion-variables"
date: 2026-12-11T03:50:00+09:00
draft: false
tags: ["Figma","MCP","프로토타입"]
summary: "Figma Design 안팎의 에이전트가 프레임 연결을 다룬다. 모션 변수와 실제 앱 코드의 검증은 별개다."
---

Figma가 12월 10일 프로토타입 업데이트를 공개했다. Figma Design의 에이전트는 프레임을 연결하거나 기존 연결을 고치고 인터랙티브 컴포넌트 세트를 만들 수 있다. Codex나 Cursor처럼 외부 에이전트에서도 Figma MCP를 통해 이런 연결을 만들고 읽고 수정할 수 있다. 일반적인 디자인 읽기보다 한 단계 더 나아가, 화면 사이에서 어떤 일이 일어나는지도 에이전트에 전달한다.

## 화면 이동과 애니메이션을 따로 검증하기

전환의 지속 시간, 가속 곡선(easing), 지연을 모션 변수로 관리할 수 있다. 같은 전환을 여러 곳에서 쓰더라도 화면마다 값을 다시 정할 필요가 줄어든다. 모션 인스턴스를 프로토타입에 넣으면 수동 트리거 없이 자동으로 재생하거나 반복할 수 있다. 예컨대 결제 완료 화면으로 이어지는 버튼은 프레임 연결로, 그 화면의 완료 표시 애니메이션은 모션으로 분리할 수 있다.

MCP로 프로토타입을 옮겼다고 해서 제품 코드가 완성되는 건 아니다. 구현 후에는 실패나 중복 클릭 같은 상태도 검증하고, 반복 모션이 화면을 벗어날 때 멈추는지와 사용자 동작 줄이기 설정을 존중하는지 확인하는 편이 좋다. Figma의 모션 개발 인계 도움말은 해당 기능에 Full 또는 Dev 좌석이 필요하다고 안내한다. 이 조건을 모든 프로토타입 기능의 조건으로 확대 해석하면 안 된다.

출처: [Figma 12월 10일 릴리스 노트](https://www.figma.com/release-notes/), [Figma 에이전트 프로토타입 도움말](https://help.figma.com/hc/en-us/articles/24004778051479-Prototype-with-the-Figma-agent), [모션 개발 인계](https://help.figma.com/hc/en-us/articles/41296356954263-Hand-off-animations-to-development).
