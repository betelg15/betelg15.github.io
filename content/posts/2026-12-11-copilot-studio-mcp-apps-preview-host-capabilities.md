---
title: "Copilot Studio의 MCP 앱 미리보기: 연결한 도구를 대화 속 화면으로 보여준다"
slug: copilot-studio-mcp-apps-preview-host-capabilities
date: 2026-12-11T07:20:00+09:00
draft: false
tags: ["Copilot Studio","MCP","UI"]
summary: "MCP 서버가 제공하는 UI를 Microsoft Copilot과 제작용 미리보기에서 띄운다. Teams와 웹 채팅은 지원하지 않는다."
---

Microsoft는 12월 9일 Copilot Studio 업데이트 안내에서 MCP 앱을 미리보기 기능으로 소개했습니다. 이전처럼 도구가 반환한 데이터를 말이나 표로만 보여 주는 대신, 서버가 제공한 화면을 대화 안에 띄워 사용자가 필터를 조작하거나 상태를 탐색할 수 있게 하는 기능입니다. 지원 대상은 Microsoft Copilot과 Copilot Studio 제작용 미리보기 채팅이며, Teams와 웹 채팅에서는 지원하지 않습니다.

## 서버를 연결해도 화면은 저절로 생기지 않는다

MCP 도구 정의가 `_meta.ui.resourceUri`로 화면 리소스를 가리켜야 합니다. 호스트는 도구 결과를 받은 뒤 별도로 리소스를 읽고, MCP 앱용 MIME 유형의 HTML이 유효하면 화면을 격리된 iframe에서 표시합니다. 화면에서 추가 호출을 하면 호스트가 연결된 MCP 서버로 전달합니다. 화면이 나타나지 않는데 도구 응답 자체는 성공했다면, 두 단계를 분리해 앱 리소스의 URI와 콘텐츠 유형부터 확인할 수 있습니다.

## 미리보기에서 확인할 한계

현재 앱이 시작한 작업은 화면을 닫아도 서버에서 계속 진행할 수 있고, 파일 내려받기 요청도 지원하지 않습니다. 가벼운 현황 조회 화면부터 적용하되, 변경 작업까지 연결한다면 서버에서 명시적인 실행 확인과 상태 조회를 제공하는 편이 좋습니다. 표준에 있는 기능이라고 해서 모든 호스트에서 같게 동작하는 것은 아닙니다.

[Microsoft 12월 업데이트](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/new-and-improved-mcp-apps-msagent-cli-and-other-powerful-agent-capabilities-in-microsoft-copilot-studio/) · [호스트별 지원 기능 문서](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/mcp-apps)
