---
title: "Datadog Dogbase 비공개 프리뷰: 에이전트 트레이스와 업무 데이터를 SQL로 조인"
slug: "datadog-dogbase-streaming-sql-private-preview"
date: 2026-12-11T04:20:00+09:00
draft: false
tags: ["Datadog","SQL","관측성"]
summary: "실시간 수집과 분석을 위한 관리형 SQL 데이터베이스다. ClickHouse 연결 호환과 운영 성능은 따로 검증해야 한다."
---

Datadog이 Dogbase를 공개했다. 에이전트 트레이스, 클릭스트림, 운영 이벤트, 업무 데이터를 사용자 정의 테이블에 넣고 SQL로 조인할 수 있는 관리형 분석 데이터베이스다. 지속 수집과 동시 분석 질의를 지원하며, Datadog은 저장·컴팩션·분산 쿼리 처리를 관리한다고 설명한다. 현재는 비공개 프리뷰다.

예를 들어 결제 장애에서는 지연이 늘었는지뿐 아니라 같은 시간대 어느 지점에서 주문 완료율이 떨어졌는지도 보고 싶다. 서로 다른 데이터가 한 분석 흐름에서 연결되면 수작업이 줄지만, 이벤트 시간과 수집 시간을 혼용하거나 재시도 이벤트를 중복 집계하면 답이 틀릴 수 있다. 조인 키, 늦게 도착하는 이벤트, 개인정보 보관 범위부터 정할 필요가 있다.

공식 발표는 SQL과 OpenTelemetry, ClickHouse 연결 프로토콜 호환을 명시한다. 기존 연결 도구를 활용할 수 있다는 것과 운영 쿼리·함수·비용이 그대로 유지된다는 것은 별개다. 유입량이 치솟을 때의 데이터 최신성, 조인 지연, 보관 비용을 기존 시스템과 같은 조건으로 비교하는 편이 좋다.

출처: [Datadog 공식 기술 글](https://www.datadoghq.com/blog/introducing-dogbase/), [Dogbase 프리뷰 안내](https://dogbase.datadoghq.com/).
