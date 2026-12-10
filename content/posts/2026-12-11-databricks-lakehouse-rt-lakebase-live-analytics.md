---
title: "Databricks Lakehouse//RT가 Lakebase Postgres 데이터를 복사 없이 읽는 방식"
slug: "databricks-lakehouse-rt-lakebase-live-analytics"
date: 2026-12-11T04:50:00+09:00
draft: false
tags: ["Databricks","PostgreSQL","데이터 플랫폼"]
summary: "운영 DB와 분석 엔진이 저장소를 공유하는 LTAP 경로의 성능 조건과 권한 제약을 정리합니다."
---

[Databricks가 공개한 Lakebase 연동](https://www.databricks.com/blog/ltap-action-lakebase-postgres-now-supports-real-time-analytics-live-operational-data)은 Postgres로 주문·결제를 처리하면서, 분석 엔진은 같은 저장소의 데이터를 직접 읽는 구조입니다. 분석용 복제 파이프라인을 두지 않아도 운영 데이터의 일관된 스냅샷으로 집계를 할 수 있다는 설명입니다.

## 같은 저장소, 다른 연산 엔진

Postgres는 트랜잭션을 처리하고 Lakehouse//RT는 별도 컴퓨팅 자원에서 읽기 전용 분석을 합니다. [엔지니어링 글](https://www.databricks.com/blog/running-real-time-analytics-directly-postgres-storage)의 TPC-H 파생 22개 질의는 5.2초 대 96.4초였습니다. 분석 클러스터가 비교 대상 Postgres 인스턴스보다 크기 때문에 같은 비용에서 18.5배 빨라진다는 뜻은 아닙니다. 인덱스를 타는 단건 조회는 기존 Postgres 경로가 맞습니다.

## 에이전트 연결 전에 권한과 컬럼 타입부터

[AWS 사용 문서](https://docs.databricks.com/aws/en/oltp/projects/query-lakehouse-rt)는 이 경로에 Unity Catalog 권한이 적용되며 Postgres의 `GRANT`가 승계되지 않는다고 명시합니다. Postgres 행 수준 보안을 켠 테이블은 조회에 실패합니다. `jsonb`나 `vector`처럼 미지원 타입이 테이블에 있으면, 그 컬럼을 선택하지 않아도 실패할 수 있습니다. Genie와 Jobs 역시 현재 이 경로를 지원하지 않습니다. 베타 등록 여부를 확인한 뒤, 테넌트별 데이터 접근 정책과 실제 결제 집계의 응답 시간·비용을 함께 검증하는 게 좋습니다.
