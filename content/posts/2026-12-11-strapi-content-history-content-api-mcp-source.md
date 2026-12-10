---
title: "Strapi에서 에이전트가 바꾼 콘텐츠를 추적하고 되돌리는 법"
slug: "strapi-content-history-content-api-mcp-source"
date: 2026-12-11T04:50:00+09:00
draft: false
tags: ["Strapi","MCP","CMS"]
summary: "Content History의 변경 버전·쓰기 출처와 Enterprise Audit Logs의 역할을 구분합니다."
---

[Strapi가 발표한 변경](https://x.com/strapijs/status/2131056402596602095)은 Content API와 MCP가 바꾼 콘텐츠를 버전으로 남기고, 어디에서 쓰기가 일어났는지 확인하는 기능입니다. 예를 들어 에이전트가 제품 소개 초안을 바꿨다면 편집자는 이전 내용을 비교하고 되돌릴 수 있습니다.

## 버전 복구와 감사 기록은 다릅니다

[Content History 문서](https://docs.strapi.io/cms/features/content-history)에서 버전마다 관리 화면, Admin API, Content API, MCP 등 쓰기 출처를 구분합니다. REST·GraphQL을 통한 Content API 기록은 기본으로 켜져 있으며, 서버 설정의 `history.contentApi.enabled`로 그 경로만 끌 수 있습니다. [MCP 문서](https://docs.strapi.io/cms/features/strapi-mcp-server)는 MCP를 통한 문서 쓰기가 Content History에, 항목 관련 동작이 Enterprise Audit Logs에 남는다고 설명합니다.

## 이력을 모든 쓰기의 백업으로 보면 안 됩니다

기본 보존은 Growth 14일, Enterprise 30일입니다. Enterprise에서 라이선스에 따라 최대 90일까지 연장할 수 있지만, 이미 보존 기간이 지나 삭제된 버전은 화면에서 복구할 수 없습니다. 마이그레이션 스크립트, 라이프사이클 훅, 가져오기·전송처럼 요청 밖의 쓰기도 같은 방식으로 기록되지 않습니다.

도입 시에는 테스트 초안을 사람이 편집하는 경우와 API·MCP로 편집하는 경우를 나눠, 변경 전후 내용과 출처가 올바르게 남는지 확인하는 것이 좋습니다. 공개 권한이 없는 편집 토큰으로도 운영 흐름이 충분한지 먼저 확인하세요.
