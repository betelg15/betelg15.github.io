---
title: "draw.io 2026 결산: 수정 가능한 AI 다이어그램과 Fusion 편집기"
summary: "12월 31일 draw.io가 공개한 연말 요약을 12월 22일 공식 결산 및 기능 문서와 대조한다. 텍스트 기반 다이어그램의 편집 가능성, Fusion의 검색 UI, 자동 배치의 지원 범위를 살펴본다."
date: "2027-01-01 01:10:00 +0900"
slug: "2027-01-01-drawio-2026-fusion-editable-ai-diagrams-recap"
tags: ["draw.io", "AI", "다이어그램", "개발 도구", "Mermaid"]
---

12월 31일 draw.io가 X에 올해의 변경을 정리했다. [12월 22일 공식 결산](https://www.drawio.com/blog/drawio-2026/)에 따르면 2026년 편집기 릴리스는 170회 이상, 변경 사항은 2,000개 이상이었다. 이는 회사가 발표한 집계 수치이며, 모든 변경이 AI 기능이라는 의미는 아니다.

## 텍스트로 만든 그림을 다시 편집한다

기존의 텍스트 기반 다이어그램은 결과가 정적인 이미지라면 세부 내용을 고치기 어렵다. draw.io는 2026년 Mermaid와 PlantUML을 편집 가능한 도형으로 표현하는 기능을 소개했다. [Mermaid 기능 설명](https://www.drawio.com/blog/mermaid-updates/)에 따르면 도형과 연결선의 스타일을 변경할 수 있고, 원본 Mermaid 설명을 다시 편집할 수도 있다. 흐름도, 시퀀스 다이어그램, 클래스 다이어그램 등 구조를 문서화하기에 알맞은 방향이다.

AI 대화에서 작성한 다이어그램도 편집기로 가져가 사람이 수정하는 기능이 소개됐다. 연말 X 게시물의 빠른 모드 언급은 관련 [공식 기능 설명](https://www.drawio.com/docs/reference/diagram-generation/)에서 확인되지만, 시간 절감률이나 비용 절감률을 비교한 실측 결과는 이번 조사에서 찾지 못했다.

## Fusion과 자동 배치는 별개의 개선점

[12월 15일 Fusion 소개](https://www.drawio.com/blog/fusion-editor-theme/)는 Simple과 Classic 테마를 결합하고 선택한 도형 옆에서 바로 스타일을 편집하는 UI를 설명한다. 통합 검색에서는 편집 기능과 선택된 도형의 속성, 도움말을 함께 찾을 수 있다. 처음 draw.io를 여는 경우 기본 테마도 Fusion으로 변경됐다.

[12월 7일 자동 배치 소개](https://www.drawio.com/blog/arrange-my-diagram/)는 여러 배치 후보를 미리 비교하고, 겹치는 도형이나 연결선을 정리하는 Tidy Up 기능을 설명했다. 기존 위치를 가능한 한 보존하는 선택지가 있다. 다만 이 글에서 설명하는 새로운 Arrange my diagram 대화상자는 데스크톱 앱, Docker 이미지, Confluence·Jira 및 임베디드 환경에서는 제공되지 않는다고 공식 문서에 명시돼 있다. 편집기가 공통이라고 기능까지 모두 동일한 것은 아니다.

## 개발팀 관점에서 검증할 것

설계 초안이 훌륭해 보이는 것과 실제 시스템을 정확히 표현하는 것은 다르다. 예를 들어 가상의 도서 대출 시스템을 그린 후, 책의 대출·반납 관계와 예외 조건이 업무 규칙대로 표현됐는지 검토할 수 있다. 자동 배치로 보기 좋아진 그림도 관계 자체가 틀리면 설계 문서로는 부적합하다.

AI 초안의 편집 가능성은 실제 수정 과정에서 가치가 있다. 기능을 비교한다면 합성 예제에서 잘못된 관계 수, 누락된 상태, 사람의 검토·수정 시간처럼 확인 가능한 기준을 사용할 수 있다. 이번 글은 공식 문서 확인이며 실제 생성 품질이나 작업 시간을 직접 측정한 실험은 아니다.

## 참고 자료

- [draw.io 12월 31일 X 게시물](https://x.com/drawio/status/2138636294125412806)
- [2026년 공식 제품 결산](https://www.drawio.com/blog/drawio-2026/)
- [Fusion 편집기 소개](https://www.drawio.com/blog/fusion-editor-theme/)
- [자동 배치와 Tidy Up](https://www.drawio.com/blog/arrange-my-diagram/)
- [편집 가능한 Mermaid](https://www.drawio.com/blog/mermaid-updates/)
