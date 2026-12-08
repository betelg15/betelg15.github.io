---
title: "ClickHouse Security, Perplexity Teammates에 보안 경보 조사 연동"
date: 2026-12-09T06:51:43+09:00
slug: clickhouse-security-perplexity-teammates-mcp
tags: ["ClickHouse","Perplexity","보안 운영"]
draft: false
---

ClickHouse가 [Perplexity Teammates 연동](https://x.com/ClickHouseDB/status/2130363081872031944)을 발표했다. 이미 ClickHouse Security에서 하던 경보 조사를 Perplexity 작업 공간에서도 시작할 수 있게 한 것이다. 새 로그 저장소가 아니라, 기존 조사 기능에 접근하는 경로가 추가됐다.

Perplexity Teammates는 ClickHouse Security의 MCP 연결을 통해 권한이 있는 보안 로그를 조회하고, 다른 연결 도구에서 가져온 맥락을 합쳐 근거가 표시된 사건 타임라인을 만든다. 다음 조치를 제안할 수 있지만, 중요한 조치는 보안 담당자가 검토하고 승인하는 방식이라고 ClickHouse는 설명했다. 조사 결과가 곧 침해 확정 판정이거나 자동 대응이 완료됐다는 의미는 아니다.

ClickHouse는 연동을 이용할 수 있다고 발표했지만, [제품 페이지](https://clickhouse.com/security)에서 ClickHouse Security 본체는 여전히 비공개 미리보기로 안내한다. 따라서 연동을 쓸 수 있다는 말과 신규 고객 누구나 즉시 제품을 쓸 수 있다는 말은 구분해야 한다. 실제 도입 시에는 조회 권한을 최소화하고, 어떤 로그가 Perplexity에 전달되는지와 검토 단계가 어디인지 확인할 필요가 있다.

출처: [ClickHouse 공식 연동 발표](https://x.com/ClickHouseDB/status/2130363081872031944) · [ClickHouse Security 제품 페이지](https://clickhouse.com/security)
