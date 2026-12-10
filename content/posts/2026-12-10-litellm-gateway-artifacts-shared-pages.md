---
title: "LiteLLM 1.115.0, 에이전트가 만든 HTML을 게이트웨이에서 공유"
date: 2026-12-10T11:40:15+09:00
slug: litellm-gateway-artifacts-shared-pages
tags: ["LiteLLM","MCP","AI Gateway"]
draft: false
---

LiteLLM이 에이전트가 만든 HTML 보고서·대시보드·프로토타입을 게이트웨이에 저장하고 링크로 공유하는 Artifacts를 발표했다. [프로젝트 공식 문서](https://github.com/BerriAI/litellm-docs/blob/main/docs/mcp_artifacts.md)는 1.115.0부터 지원한다고 명시한다. 에이전트나 모델마다 별도 배포처를 붙이는 대신, 조직이 이미 운영 중인 게이트웨이에 결과물을 모으는 방식이다.

## 에이전트가 바뀌어도 링크는 같다

기능을 활성화한 게이트웨이에 MCP로 연결하면 Claude Code, Codex, Cursor 등에서도 페이지를 저장하고 같은 링크의 내용을 갱신할 수 있다. HTML은 기본적으로 게이트웨이의 PostgreSQL에 저장된다. 페이지는 처음에는 소유자만 볼 수 있으며, 공유가 필요하면 게이트웨이에서 열람 범위를 지정한다.

## 어떤 팀에 유용할까

모델 호출을 이미 LiteLLM으로 통합한 팀이라면 데이터 정리에서 보고서 공유까지 한 시스템에서 관리할 수 있다. 반면 게이트웨이에 데이터베이스와 대시보드를 운영해야 하고, 기능을 켜지 않으면 사용할 수 없다. 내부 지표를 다룬다면 먼저 비공개와 공유 상태를 실제 계정에서 각각 확인하는 게 좋다.
