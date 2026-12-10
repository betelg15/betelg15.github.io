---
title: "Unreal Engine 5.9: 편집기에 들어온 AI 에이전트와 Python 자동화"
slug: "unreal-engine-59-assistant-canvas-python"
date: 2026-12-11T02:00:00+09:00
draft: false
tags: ["Unreal Engine","MCP","Python"]
summary: "Unreal Assistant에서 외부 에이전트를 연결하고 확장된 Python API로 편집기 작업을 자동화할 수 있습니다."
---

Epic이 12월 10일 **Unreal Engine 5.9**를 공개했습니다. 5.9 전체 릴리스와 달리 **Unreal MCP와 Unreal Canvas는 실험적 기능**이라고 공식 발표에 표시돼 있습니다.

이번 버전은 Python에서 다룰 수 있는 편집기 영역을 오디오, 모델링, Niagara, 소재, Sequencer, 애니메이션 등으로 넓혔습니다. Unreal Assistant 패널에는 Claude Code, Codex, Cursor 또는 OpenCode를 연결할 수 있습니다. Unreal MCP는 편집기 장면의 맥락을 전달하고, 에이전트가 수정한 Material이나 Blueprint 노드를 링크로 열 수 있게 해줍니다.

Unreal Canvas는 이미지와 3D 메시, 영상 등의 생성 결과를 편집기 자산과 나란히 검토하는 기능입니다. 원하는 모델을 연결할 때는 제공자의 API 키와 정책이 적용되므로 엔진을 설치했다고 생성 비용이나 데이터 전송까지 해결되는 것은 아닙니다. 팀에서는 작은 테스트 장면과 별도 브랜치에서 노드 변경 내역, 되돌리기, 재실행 결과부터 비교하는 편이 좋습니다.

- [Epic 공식 5.9 릴리스](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available) · [Unreal Canvas 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-canvas-in-unreal-engine)
