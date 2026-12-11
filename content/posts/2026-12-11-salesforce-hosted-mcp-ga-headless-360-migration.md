---
title: "Salesforce 호스티드 MCP 정식 제공, Headless 360 베타 전환 필요"
date: 2026-12-11T19:20:00+09:00
summary: "약 1,700개 스킬을 공통 도구로 탐색·실행합니다. 기존 외부 클라이언트 앱을 그대로 옮길 수는 없습니다."
draft: false
tags: ["MCP","Salesforce"]
---

Salesforce가 여러 제품 영역을 한 연결로 다루는 호스티드 MCP Server를 정식 제공한다고 문서에 명시했습니다. 레코드·사용자 권한·Apex·Data 360 등의 기능을 일일이 독립 도구로 노출하지 않고 약 1,700개의 Salesforce 작성 스킬을 공통 도구 뒤에 둡니다.

## 연동 구조와 권한

Discover로 쓸 수 있는 스킬을 찾고, Describe로 입력과 동작을 확인한 뒤 Dispatch로 요청합니다. 에이전트에 연결만 한다고 조직 권한이 넓어지지는 않습니다. 접근 범위를 작게 유지해야 하는 연동이라면 범위가 좁은 개별 호스티드 MCP 서버가 더 적합할 수 있습니다.

## 마이그레이션 때 확인할 것

기존 Headless 360 MCP 베타는 2027년 3월 8일 종료 예정입니다. 기존 External Client App을 그대로 재사용하는 방식이 아니라 Headless Toolkit에서 에이전트를 등록한 뒤 클라이언트의 서버 URL을 바꿔야 합니다. 프로덕션 조직에서 서버를 활성화하려면 사용량 기반 과금이 켜져 있어야 하며, 과금 없이 확인하려면 비프로덕션 조직을 사용해야 합니다.

[Salesforce MCP 정식 제공과 전환 안내](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/salesforce-mcp-server.html) · [서버 레퍼런스](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/salesforce-mcp.html)
