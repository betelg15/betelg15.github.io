---
title: "Firecrawl Local에 키 없는 웹 검색 추가: 검색은 클라우드, 수집은 로컬"
date: 2026-12-10T02:10:02+09:00
slug: firecrawl-local-keyless-cloud-search
tags: ["AI", "생성형 미디어"]
draft: false
---

Firecrawl이 로컬 도구에서 API 키 없이 웹 검색을 쓸 수 있도록 연결했다고 발표했다. 변경의 핵심은 검색 엔진이 컴퓨터 안에서 실행된다는 것이 아니라, 같은 도구에서 클라우드 검색과 로컬 페이지 수집을 이어 쓸 수 있다는 점이다.

## 검색과 수집은 실행 위치가 다르다

공식 저장소는 스크레이프·크롤링·사이트 URL 목록 추출은 로컬에서 실행하고, 검색이나 Alexandria 데이터가 필요하면 Firecrawl Cloud에 연결한다고 설명한다. 즉 로컬에서 문서를 처리하더라도 웹 검색어는 외부 서비스로 전달된다. 민감한 내부 문구를 그대로 검색하지 않도록 둘을 구분할 필요가 있다.

## 이번에 추가된 것과 기존 기능

Firecrawl은 키 없는 경로에 월 1,000 무료 크레딧을 안내했다. 이는 월 1,000회 검색을 보장하는 표기가 아니며, 크레딧과 요청 제한은 문서에서 따로 확인해야 한다. 키 없는 검색 자체는 앞서 공개됐고 이번 소식은 이를 Firecrawl Local에 연결한 것이다. 발표에 적힌 37배는 회사가 이전 자체 호스팅 방식과 비교한 로컬 처리 수치로, 클라우드 검색 속도가 37배 빨라졌다는 의미는 아니다.

- [Firecrawl 공식 발표](https://x.com/firecrawl/status/2130706550826193113)
- [Firecrawl 공식 저장소](https://github.com/firecrawl/firecrawl)
- [Firecrawl Local 최초 변경 기록](https://www.firecrawl.dev/changelog/firecrawl-local)
