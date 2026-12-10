---
title: "DataGrip, VS Code·Grok Build용 베타: AI의 DB 읽기와 쓰기를 나눠 승인"
date: 2026-12-10T18:11:39+09:00
slug: "datagrip-vscode-grok-build-mcp-db-permissions"
tags: ["DataGrip", "MCP", "데이터베이스"]
summary: "JetBrains가 VS Code와 Grok Build용 DataGrip 확장을 베타로 공개했다. 스키마·데이터의 읽기와 쓰기 권한을 분리하지만 DB 계정 자체의 권한 제한은 여전히 필요하다."
draft: false
---

JetBrains가 12월 8일 **VS Code와 Grok Build용 DataGrip 확장**을 얼리 액세스로 공개했다. DataGrip에 이미 있던 AI 연동과는 별개로, 두 편집기에서 에이전트가 실제 DB 스키마를 확인해 SQL을 작성하고 실행 결과를 표로 볼 수 있게 한 배포다. 공식 발표에 따르면 PostgreSQL, MySQL, MongoDB, Redis 등을 포함해 40종 이상의 관계형·NoSQL 데이터베이스를 지원한다.

## 스키마를 보는 것과 데이터를 바꾸는 것은 다르다

확장은 MCP 도구를 통해 연결 이름으로 데이터 소스를 선택한다. JetBrains는 저장된 비밀번호가 프롬프트·채팅 기록·도구 응답에 들어가지 않는다고 설명했다. 이 설명이 쿼리 결과에 담긴 민감 데이터까지 자동으로 가려 준다는 뜻은 아니다.

권한은 **스키마 읽기, 데이터 읽기, 데이터 쓰기, 스키마 쓰기** 네 가지다. 각각 허용, 실행 전 승인 요청, 차단으로 설정할 수 있다. 구조만 알려 줘도 SQL 초안을 만들 수 있는 업무라면 실제 행을 읽을 권한까지 줄 필요가 없다.

## 운영 DB보다 개발 환경에서 먼저

JetBrains는 지금의 권한 검사가 복잡한 DB 작업까지 모두 다루지는 못한다고 명시했다. 그래서 확장의 승인 화면과 별개로, DB에서도 최소 권한의 전용 계정을 쓰는 편이 안전하다. 개발용 또는 익명화된 복제본에서 권한과 결과 노출 범위를 먼저 확인할 만하다. 전체 쿼리 이력과 더 세밀한 보안 설정은 발표 기준 향후 계획이다.

출처: [JetBrains 공식 발표](https://blog.jetbrains.com/datagrip/2026/12/08/datagrip-comes-to-vs-code-database-tools-for-you-and-your-ai-agents/)
