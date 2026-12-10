---
title: "DBeaver PRO 26.3: AI 도구에 넘길 DB 연결을 하나씩 정한다"
slug: "dbeaver-pro-263-local-mcp-datasource"
date: 2026-12-11T00:50:00+09:00
draft: false
tags: ["DBeaver","MCP","Database"]
---

DBeaver PRO 26.3은 데스크톱 앱을 로컬 MCP 서버로 사용하는 기능을 추가했다. Community 26.3에서 확인되는 Ollama 연동은 앱의 AI 기능에 로컬 모델을 쓰는 별도 기능이다. 모델 실행 위치와 DB 도구를 외부 클라이언트에 노출하는 위치를 혼동하면 안 된다.

## 서버 활성화와 DB 연결 허용이 별개다

공식 문서에 따르면 서버는 로컬 연결만 받으며, MCP에 노출할 데이터소스를 연결별로 켠다. 주소는 선택한 프로젝트와 데이터소스에 묶인다. 다른 연결, 또는 MCP 접근을 켜지 않은 연결을 해당 주소로 요청하면 거부된다. 어떤 SQL을 실행할 수 있는가는 사용 도구와 실제 DB 계정 권한에 달려 있다.

처음이라면 운영 DB 대신 샘플 데이터와 읽기 전용 계정으로 시작하는 게 좋다. MCP 서버가 로컬에서 돈다고 클라이언트가 쓰는 외부 모델에도 조회 결과가 전달되지 않는다는 뜻은 아니다. 팀 도입 전에는 데이터 흐름과 민감한 테이블 범위를 클라이언트까지 확인해야 한다.

[PRO 26.3 릴리스](https://dbeaver.com/dbeaver-enterprise-26-3/) · [로컬 MCP 공식 문서](https://dbeaver.com/docs/dbeaver/Model-Context-Protocol-Server/) · [Community 26.3 릴리스](https://dbeaver.io/2026/11/30/dbeaver-26-3/)
