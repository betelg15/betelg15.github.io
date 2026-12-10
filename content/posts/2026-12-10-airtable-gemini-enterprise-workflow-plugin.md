---
title: "Airtable, Gemini Enterprise용 업무 스킬 플러그인 공개"
date: 2026-12-10T10:10:02+09:00
slug: airtable-gemini-enterprise-workflow-plugin
tags: ["Gemini","Airtable","MCP"]
draft: false
---

Airtable이 [공식 발표](https://x.com/airtable/status/2130689897732198888)에서 Gemini용 플러그인을 소개했다. [Google Cloud의 통합 안내](https://aisolutionfinder.withgoogle.com/solution/gem-014/)와 [v0.1.0 공개 릴리스](https://github.com/Airtable/gemini-airtable-plugin/releases/tag/v0.1.0)를 보면 기존 Airtable MCP 서버의 데이터 접근에 제품 운영·마케팅·레코드 필터링 등을 위한 스킬을 묶었다.

예를 들어 프로젝트에서 위험 상태인 항목을 걸러 관련 고객 피드백을 요약한 뒤, 허용된 범위에서 상태 업데이트를 기록할 수 있다. 단순 데이터 조회와 여러 단계를 정해 반복하도록 만드는 스킬은 역할이 다르다. 활동 기록용 테이블도 선택적으로 쓸 수 있으며, 모든 작업 공간에 자동 활성화되는 것은 아니다.

Google 안내는 관리자가 작업 공간에서 플러그인을 활성화하도록 명시한다. 기존 Airtable 권한이 늘어나는 것은 아니며, 개인용 Gemini에서 누구나 바로 쓸 수 있다는 뜻도 아니다. 실제 레코드를 바꾸기 전에는 연결 계정 권한과 승인 절차를 먼저 확인해야 한다.
