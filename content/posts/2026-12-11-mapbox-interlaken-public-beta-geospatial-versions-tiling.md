---
title: "Mapbox Interlaken 공개 베타: 위치 데이터 버전 관리와 지도 발행 비용의 차이"
slug: mapbox-interlaken-public-beta-geospatial-versions-tiling
date: 2026-12-11T09:40:00+09:00
draft: false
tags: ["Mapbox", "공간 데이터", "AI 에이전트", "지도"]
summary: "매장·배송 구역 데이터를 분기해 검증한 뒤 조회하거나 지도 타일로 발행할 수 있습니다. 베타 무료 범위에서 타일 발행은 제외됩니다."
---

[Mapbox Interlaken Database](https://docs.mapbox.com/interlaken-db/guides/)가 공개 베타로 제공된다. 매장, 배송 구역, 산책로 등 사용자가 가져온 공간 데이터를 저장하고 버전을 나눌 수 있는 관리형 서비스다. 지도에 데이터를 그리는 기능과, 서비스나 에이전트가 특정 조건에 맞는 위치 데이터를 조회하는 기능을 같은 데이터 원본에서 연결할 수 있다.

## 같은 원본에서 수정안을 검증하고 조회한다

[버전과 브랜치 안내](https://docs.mapbox.com/interlaken-db/guides/versions-and-branches/)에 따르면 데이터소스는 여러 버전과 브랜치를 가질 수 있다. 예를 들어 신규 배송 구역을 별도 브랜치에 올린 뒤 사용자 주소가 어떤 구역에 들어가는지 검증하고, 운영을 전환하기 전에는 기존 조회를 유지하는 식이다. [Interlaken API](https://docs.mapbox.com/api/maps/interlaken/)는 위치 또는 속성에 맞는 지형 객체를 찾는 조회를 제공한다. CSV나 GeoParquet 파일을 올리려면 공식 API 안내에 따라 먼저 GeoJSON으로 변환해야 한다.

에이전트에 연결할 때도 모델이 배송 범위를 추측하게 하는 것보다 사용할 버전과 좌표를 조회 도구에 넘기고, 결과가 없으면 사람에게 확인을 넘기는 편이 적절하다. 브랜치 기능이 고객별 접근 제어나 검토 승인까지 대신하는 것은 아니다. 공식 문서에서 버전 보존 기간은 정식 출시 전에 안내할 예정이라고 하므로, 장기 감사 기록이 필요하면 별도 보관도 검토할 만하다.

## 베타에서 무료인 것과 유료인 것

[공식 가격 안내](https://docs.mapbox.com/interlaken-db/guides/pricing/)상 공개 베타 중에는 데이터와 버전 이력 저장, 업로드·갱신, API 조회가 무료다. 반면 실제 지도 타일을 발행하면 Mapbox Tiling Service 요금이 별도로 적용된다. 변경된 타일만 다시 처리할 수 있지만 요금이 없어진다는 뜻은 아니다. PoC에서는 조회 성능과 지도 발행 비용을 각각 기록하는 편이 낫다. 베타 이후 가격이나 실제 지연시간은 이 글에서 확인하지 않았다.
