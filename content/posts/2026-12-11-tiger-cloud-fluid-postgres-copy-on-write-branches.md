---
title: "Tiger Cloud Fluid 공개 프리뷰: Postgres 실험용 DB를 복제 없이 분기"
slug: "tiger-cloud-fluid-postgres-copy-on-write-branches"
date: 2026-12-11T05:10:00+09:00
draft: false
tags: ["PostgreSQL","Tiger Data","AI 인프라"]
summary: "쓰기 시 복사 방식의 분기와 리전·SLA·비용 조건을 정리합니다."
---

[Tiger Data의 문서](https://www.tigerdata.com/docs/learn/storage/fluid-storage)에 공개된 Fluid는 Tiger Cloud의 Postgres 저장소를 여러 인스턴스가 쓰기 전까지 공유하게 합니다. 전체 디스크를 복사하는 대신, 분기에서 새로 쓰거나 원본과 달라지는 블록만 따로 저장합니다.

## 운영 데이터와 비슷한 환경에서 실험할 때

[분기 문서](https://www.tigerdata.com/docs/deploy/tiger-cloud/tiger-cloud-aws/service-management/branch-services)에 따르면 분기는 원본과 독립된 데이터베이스 환경을 만들고, 컴퓨팅과 고유 저장분을 분 단위로 과금합니다. 원본에서 행을 바꾸거나 삭제해도 분기가 이전 버전을 필요로 하면 오래된 블록이 남을 수 있습니다. 에이전트가 만든 SQL이나 스키마 변경을 검증할 때 쓸 수 있지만, 분기했다고 민감한 데이터가 마스킹되지는 않습니다.

## 미국 동부 프리뷰이며 운영 SLA는 없습니다

[Standard와 Fluid 비교](https://www.tigerdata.com/docs/learn/tiger-cloud/standard-vs-fluid)에 따르면 Fluid는 현재 AWS `us-east-1`의 공개 프리뷰이고 가동률 SLA가 없습니다. 기존 서울 리전 운영 DB를 옮기기보다는 비식별 시험 데이터로 분기 생성 시간, 유지 비용, 원본과 병행 실행 시 지연을 확인하는 게 먼저입니다.
