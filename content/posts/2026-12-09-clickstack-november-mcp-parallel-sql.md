---
title: "ClickStack 11월 업데이트, MCP에서 SQL 조회를 최대 10개씩 실행"
date: 2026-12-09T07:12:22+09:00
slug: clickstack-november-mcp-parallel-sql
tags: ["ClickStack","MCP","Observability"]
draft: false
---

ClickHouse가 12월 7일 정리한 ClickStack 11월 변경에는 v2.43부터 v2.47까지 다섯 차례 릴리스가 포함됐습니다. AI 에이전트 연동에서 가장 눈에 띄는 변경은 SQL 호출을 여러 건 묶되 결과는 개별로 받는 기능입니다.

## MCP에서 달라진 점

- 한 번의 호출에 독립 SQL 쿼리를 최대 10개 전달할 수 있습니다. 결과에는 쿼리별 상태가 붙어 일부 실패를 다른 결과와 구분할 수 있습니다.
- 테이블 설명 도구를 추가해 ClickStack 소스로 등록되지 않은 테이블도 조회할 수 있습니다. PromQL의 메트릭·레이블 탐색과 대시보드 타일 조회도 추가됐지만, PromQL은 실험 기능을 켠 환경에서만 사용할 수 있습니다.
- 대시보드의 임시 필터는 정식 제공으로 전환됐습니다. 에이전트가 만든 대시보드에서도 조사 대상 서비스나 시간대에 맞춰 필터를 지정할 수 있습니다.

이 업데이트는 앞서 소개한 ClickHouse Security와 Perplexity의 연동과는 별개입니다. ClickStack 자체의 관측 데이터 조회 기능이며, 병렬 호출은 한 번의 응답으로 비교하기 쉬워진다는 뜻이지 개별 쿼리의 실행 시간이 짧아진다는 뜻은 아닙니다. 트레이스 화면에는 처리량·오류율·지연 시간 차트가 기본으로 표시되고, 대시보드 타일 알림의 최소 점검 간격은 5분에서 1분으로 줄었습니다.

[ClickStack 공식 릴리스 정리](https://clickhouse.com/blog/whats-new-in-clickstack-november-2026)
