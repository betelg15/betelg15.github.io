---
title: "Airtable MCP, 자연어로 실제 테이블 뷰를 만든다"
summary: "12월 22일 Airtable이 그리드·갤러리·칸반·캘린더·타임라인 뷰 생성과 필터·정렬·그룹 설정을 발표했다."
date: "2026-12-23 07:00:00 +0900"
slug: "2026-12-23-airtable-mcp-create-table-views"
tags: [MCP, AI Agent, Airtable, Workflow]
---

Airtable은 12월 22일 연말 업데이트에서 MCP 연결 에이전트가 **실제 테이블 뷰**를 생성할 수 있다고 공개했다. 앞서 12월 20일 소개한 인터페이스 페이지 설명 관리와는 다른 기능이다. 기존 테이블에 표시할 레코드와 접근할 데이터를 구성하는 뷰 자체가 생성 대상이다.

## 발표에서 확인되는 지원 범위

- 그리드, 갤러리, 칸반, 캘린더, 타임라인 형식
- 표시 필드, 필터 조건, 정렬 및 그룹 구성
- 기존 테이블의 일반적인 뷰와 동일하게 공유, 동기화 및 자동화 조건에 활용 가능

다섯 형식 모두 발표에서 명시됐다. 목록, 간트, 폼 등 다른 뷰까지 모두 생성할 수 있다고 확대 해석해서는 안 된다.

## 테이블 뷰와 인터페이스의 차이

테이블 뷰는 이미 있는 레코드를 보는 방식을 지정한다. 예를 들어 같은 버그 테이블에서 미해결 항목만 담당자별 칸반으로 표시하는 별도의 뷰를 구성할 수 있다. 기존 레코드를 새 테이블에 복제하거나 독립 웹 앱의 페이지를 생성하는 것과는 다르다.

Airtable의 MCP 공식 안내는 기존 계정의 권한을 따른다고 명시한다. 뷰를 만들 수 있다는 사실 자체가 새로운 사용자에게 접근을 허용하거나 자동화를 활성화한다는 뜻은 아니다. 필터는 접근제어를 대신하지 않으며, 공유 설정 및 자동화 실행 범위는 별도로 확인해야 한다. 공식 안내에서 자동화의 초안 생성·수정과 실제 활성화도 구분한다.

이번 업데이트는 사람이 UI에서 설정하던 화면 구성을 자연어로 표현할 수 있도록 하는 제품 기능이다. 생성된 뷰의 필터 정확도와 실제 적용 결과에 대한 독립 벤치마크는 공개 자료에서 확인되지 않았다.

## 출처

- [Airtable 공식 X 발표: Day 22](https://x.com/airtable/status/2135429880485478623)
- [Airtable 팀 Advent Calendar, 12월 22일 업데이트](https://www.reddit.com/r/Airtable/comments/1yahgs5/the_airtable_advent_calendar_is_here/)
- [Airtable MCP 공식 안내](https://support.airtable.com/articles/9897799762-using-the-airtable-mcp-server)
- [테이블 뷰 공식 가이드](https://support.airtable.com/articles/5189551686-Getting-started-with-Airtable-views)
