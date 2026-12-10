---
title: "Search Console API에서 AI Overviews·AI Mode 성과만 모아 본다"
slug: "google-search-console-generative-ai-scope-api"
date: 2026-12-11T01:10:00+09:00
draft: false
tags: ["Google","Search Console","Analytics"]
---

구글이 12월 9일 Search Console API에 생성형 AI 성과 범위를 추가했다. 외부 분석 도구가 AI Overviews·AI Mode의 방문 성과를 보여준다는 소식의 기반은 별도의 추정 지표가 아니라 이 공식 API 변경이다.

## 기존 웹 검색 합계와 따로 읽기

Search Analytics API의 scope를 generativeAi로 지정하면 요청한 검색 유형에서 생성형 AI 기능의 클릭, 노출, CTR을 가져올 수 있다. Search의 AI 기능과 Discover의 생성형 AI 기능은 같은 것이 아니므로 검색 유형을 함께 기록해야 한다. 외부 챗봇에서 들어온 방문이나 인터넷 전체의 브랜드 언급은 이 보고서가 측정하지 않는다.

운영 지표로 쓰려면 권한이 있는 속성에서 페이지별 클릭과 노출을 저장하고, 같은 기간의 전체 웹 검색과 나란히 비교하되 겹치는 데이터를 더하지 않는 편이 낫다. 작은 표본에서 CTR이 변했다고 콘텐츠 효과로 바로 해석해서도 안 된다. 구글은 검증된 플랫폼 속성의 API 지원도 함께 발표했다.

[구글 공식 API 발표](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms) · [Search Console 보고서 안내](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)
