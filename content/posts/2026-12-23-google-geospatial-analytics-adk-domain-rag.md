---
title: "Google 공간 분석 Playground: 도메인별 RAG와 지도 시각화를 분리한다"
date: "2026-12-23 04:20:00 +0900"
slug: "2026-12-23-google-geospatial-analytics-adk-domain-rag"
summary: "12월 15일 공개된 ADK 기술 사례는 자연어 질문에 SQL만 생성하지 않고 데이터셋별 지식 검색, 지표 선택, 지도 표현을 분리한다."
tags: [Google Cloud, ADK, BigQuery, RAG, Data Analytics]
---

Google Maps Platform이 X에서 공유한 Geospatial Analytics Playground 기술 글은 12월 15일 공개된 것이다. Google Cloud의 BigQuery 데이터를 자연어로 탐색하는 평가용 사례이며, 12월 17일 Google Data Cloud 업데이트에서도 소개됐다. 핵심은 SQL을 한 번 생성하는 것만으로는 분석 경험을 완성하기 어렵다는 점이다.

## 데이터별로 필요한 지식이 다르다

공식 글에 따르면 Playground는 Places Insights, Roads Management Insights, Street View Insights의 세 데이터셋을 구분한다. 같은 자연어 분석 요청이라도 지표의 의미나 스키마, 지도 표시 방식이 달라질 수 있기 때문이다.

각 전문 ADK 에이전트는 절차와 계산 규칙을 담은 스킬 및 해당 분야의 문서만 검색하는 RAG 도구를 갖는다. 공식 자료와 예제 쿼리를 데이터 영역별로 분류해서, 장소 통계 질문에 다른 분야의 스키마가 불필요하게 들어가지 않도록 설계했다.

## 쿼리 결과와 화면 표현을 분리

예를 들어 공개 사례에서는 런던 식당의 분포를 H3 육각형 격자별로 집계한 뒤 지도에 밀도로 표시한다. 사용자는 단순히 표에 나열된 격자 ID를 해석하는 대신 지역별 차이를 화면으로 비교할 수 있다. 여기서 H3는 공간 색인 체계다. 영상 생성 모델 MiniMax H3와 무관하다.

데이터 조회와 지도 렌더링을 분리하면 모델 응답에 모든 지리 좌표를 길게 담을 필요가 없다. 개발자는 시각화에 필요한 결과만 선택해 전달할 수 있다. 이 구성은 사용자별 추적이 아니라 공개 및 집계 데이터 분석에 국한해 적용하는 것이 적절하다.

## 실제 제품에서 주의할 점

시연의 목적은 지도 데이터와 질의 표현을 확인하는 것이다. 범용 정확도, 총 질의 비용, 한국 내 실제 데이터 지원 범위가 검증된 것은 아니다. 운영 제품이라면 검색된 문서의 버전, 질의의 허용 데이터 범위, 결과의 집계 수준과 지도에 표시된 범위, 읽기 권한을 별도로 검증해야 한다.

다른 데이터 분석 SaaS에도 적용할 만한 아이디어는 모든 규칙을 하나의 긴 프롬프트에 넣기보다 분야별 문서와 계산 기준, 결과 표시를 분리하는 것이다. 사용자가 보는 수치와 정의가 일치하는지를 검증하기도 쉬워진다.

## 출처

- [Google Cloud: Query Google Maps Platform Geospatial Analytics in BigQuery with AI agents and skills (12월 15일)](https://cloud.google.com/blog/products/data-analytics/build-geospatial-ai-agents-with-adk-skills-on-google-cloud)
- [Google Cloud: What's new with Google Data Cloud (12월 17일)](https://cloud.google.com/blog/products/data-analytics/whats-new-with-google-data-cloud)
