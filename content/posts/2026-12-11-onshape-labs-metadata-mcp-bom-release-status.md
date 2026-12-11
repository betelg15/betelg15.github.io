---
title: "Onshape Labs Metadata MCP: 부품표와 릴리스 상태를 CAD 안에서 조회"
date: 2026-12-11T16:50:00+09:00
draft: false
tags: ["CAD", "MCP", "제품 데이터"]
summary: "부품 속성·BOM·버전을 조회하고 일부 메타데이터를 업데이트한다. 기존 계정의 권한을 따른다."
---

Onshape Labs의 12월 7일 공식 안내에 따르면 Metadata MCP는 부품 속성, 어셈블리 구조, 부품표(BOM), 릴리스 상태를 자연어 요청으로 찾도록 지원한다. 일부 부품·탭 메타데이터 변경도 가능하다. 기존 FeatureScript MCP의 형상 작성 기능과는 별도의 서버다.

예를 들어 출시 대기 중인 부품만 찾고 싶다면 어떤 리비전인지 명시해 읽기부터 확인하는 게 좋다. 공용 부품 비용이나 이름을 바꿀 때는 적용 전에 대상 부품 번호와 변경 전후 값을 검토한다. 앱 스토어에서 이용을 선택하고, OAuth를 거쳐 기존 Onshape 계정에 허용된 범위만 접근한다.

Labs 참여형 기능이므로 일반 제품 보장과 동일하게 보지 않는 편이 낫다. 계정·리전별 요금과 지원 클라이언트 차이, CAD 자료가 모델 서비스에 어떻게 전달되는지는 배포 정책을 별도로 확인해야 한다. 이 확인 중에 앱을 연결하거나 회사 자료를 전송하지 않았다.

- [Onshape Labs 공식 소개](https://www.onshape.com/en/blog/metadata-mcp-server-ai-cad-design-data)
