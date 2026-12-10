---
title: "PlanetScale Postgres 메이저 업그레이드, 원본 대신 전용 읽기 복제본에서 시작"
slug: "planetscale-postgres-major-upgrade-dedicated-replica"
date: 2026-12-11T06:10:00+09:00
draft: false
tags: ["PlanetScale","PostgreSQL","데이터베이스","운영"]
summary: "전용 읽기 복제본을 분리하고 새 버전으로 올린 뒤 논리 복제로 변경분을 따라잡는 방식이다."
---

PlanetScale은 12월 10일 전용 읽기 복제본을 새 PostgreSQL 메이저 버전으로 올릴 수 있게 했습니다. 운영 중인 AI 제품에서도 DB에 저장한 사용량·권한·작업 상태가 함께 옮겨져야 하므로, 모델 교체와는 다른 종류의 배포 위험을 줄이는 기능입니다.

## 기존 기본 서버를 먼저 올리지 않는다

권장 흐름은 전용 읽기 복제본을 기존 기본 서버에서 분리하고 그 복제본만 새 메이저 버전으로 올리는 것입니다. 이어서 기존 서버에서 새 서버로 PostgreSQL 논리 복제를 구성해 변경분을 따라잡게 합니다. 팀은 새 쪽에 백업과 복제본이 준비됐는지 확인한 뒤 애플리케이션 연결을 전환할 수 있습니다. 기존 기본 서버를 제자리에서 올리는 것과 달리, 준비 중 기존 서버의 고가용성 구성을 유지할 수 있다는 점이 핵심입니다.

전환 자체가 무중단이라는 보장은 아닙니다. 쓰기 중단 범위와 동기화 지연, 확장 호환성, 전환 후 쓰기가 생겼을 때의 복귀 절차를 별도로 정해야 합니다. 또한 발표일 기준 PostgreSQL 19로의 메이저 업그레이드는 19.1이 정식 지원될 때 열린다고 명시돼 있습니다. 새 UI가 보인다는 것과 원하는 대상 버전이 지금 지원된다는 것은 다릅니다.

- [PlanetScale의 12월 10일 발표](https://planetscale.com/blog/introducing-postgres-major-version-upgrades)
- [PostgreSQL 19 준비 상태 설명](https://planetscale.com/blog/whats-the-rush-postgres-19-0-at-planetscale)
- [추천 피드에서 확인한 공유 게시물](https://x.com/simeonGriggs/status/2131105025455800357)
