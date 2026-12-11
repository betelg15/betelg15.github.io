---
title: "Searchable, 업무 앱을 자체 Postgres에 색인해 에이전트에 검색 제공"
date: 2026-12-11T14:00:00+09:00
draft: false
tags: ["search", "Postgres", "MCP"]
summary: "자체 DB에 인덱스를 둬도 연결 서비스와 임베딩 제공자에게 전달되는 데이터는 따로 확인해야 합니다."
---

Forkable이 Gmail·Slack·Drive·Notion 등 업무 앱의 자료를 한 번 수집해 검색하는 Searchable을 공개했습니다. 에이전트가 질문마다 모든 원본 앱을 순회하는 대신, 만들어 둔 색인을 웹 화면·CLI·MCP에서 검색하는 방식입니다. 코드는 MIT입니다.

기본 실행은 내장 Postgres를 쓰고, 자체 Postgres나 PGlite를 선택할 수도 있습니다. 벡터 검색은 pgvector와 임베딩 모델을 사용하며, 임베딩을 연결하지 않으면 키워드 검색으로 동작합니다. 공식 문서에 따르면 기본 임베딩 제공자는 OpenAI이며, 연결한 제공자에는 새로 추가되거나 바뀐 본문과 검색어가 전달될 수 있습니다. 색인이 자체 DB에 있다는 사실과 데이터가 전혀 외부로 나가지 않는다는 주장은 구분해야 합니다.

도입을 검토한다면 원본에서 권한을 바꾸거나 자료를 삭제했을 때 색인에 언제 반영되는지부터 확인할 만합니다. 공개 데모가 조직별 접근 정책을 대신 검증하지 않으며, 연결 가능한 서비스와 운영 비용은 실제 구성에 따라 달라집니다.

- [Searchable 공식 페이지](https://searchable.forkable.dev/)
- [저장소와 데이터 흐름 설명](https://github.com/withoneai/forkable-searchable)
