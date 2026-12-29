---
title: "Google Workspace AI Tools Addendum 개정: MCP 접근과 30일 보존 규정의 범위"
summary: "12월 21일 개정 약관을 11월 24일판과 비교했다. 2027년 2월 1일 적용 예정인 외부 AI 도구의 접근 규정과 파생 정보 보존 범위를 구분한다."
date: "2026-12-29 14:00:00 +0900"
slug: "2026-12-29-google-workspace-ai-tools-addendum-dec21"
tags: ["Google Workspace", "MCP", "AI Agents", "Data Governance"]
---

Google Workspace의 외부 AI 에이전트 접근 정책을 두고 AI의 기억이 모두 30일 만에 사라진다는 설명이 확산되고 있다. Google이 12월 21일 수정한 AI Tools Addendum과 이전 버전, 개발자 릴리스 노트를 비교하면 적용 범위가 더 구체적이다.

## 12월 21일 버전의 변화

- **접근 방식:** 외부 AI 에이전트, 하네스, 모델뿐 아니라 AI 모델의 색인·임베딩·질의용 사용자 데이터를 체계적으로 수집하는 도구에도 Google MCP 사용 요건을 명시했다. Workspace CLI도 공식 경로에 포함된다.
- **내부용 예외:** Workspace 관리자가 내부 사용 예외 요건에 맞는 도구임을 인증한 경우 MCP 의무의 예외를 명시했다. 다른 데이터 정책까지 면제되는 것은 아니다.
- **보존 기간:** 기존 약관의 30일 제한을 AI 에이전트·하네스·모델이 얻거나 접근한 Google Technical Information에 대해 최초 취득일로부터 30일이라는 표현으로 구체화했다.

## 모든 기억과 원본 데이터에 같은 30일 규정이 적용되는가?

원문상 Google Technical Information은 Workspace 서비스와의 상호작용에서 얻거나 도출한 임베딩, 기억 인덱스, 프로필, 조직 관계 데이터, 분석 결과 등을 포함한다. 약관에서 사용자 데이터는 이 정의와 구분한다. 원본 사용자 데이터 처리에는 기존 API 정책 및 승인된 활성 작업 범위에 관한 제한이 적용된다.

따라서 30일 제한을 모든 앱 데이터나 사용자가 작성한 모든 문서에 적용되는 제한으로 단정하면 정확하지 않다. 연결 해제 또는 접근 권한 철회 이후 보존 금지와 모델 학습 등에 대한 이용 제한도 별도 조항에 명시돼 있다.

## 개발팀이 확인할 일정

Google 개발자 릴리스 노트는 2027년 2월 1일 약관 적용과 외부 에이전트의 공식 MCP·CLI 접근 요건을 안내한다. 사용량 단계 및 청구 체계는 별도 조건이며, 과금 적용은 4월 1일 예정이다. 기존 연결과 내부·외부 도구 구분, 저장한 파생 정보, 사용 권한 철회 시 처리 방식, 예상 호출량을 검토할 필요가 있다.

이 글은 공개 문서의 변경 사항을 비교한 기술 정보다. 개별 서비스 계약 준수 여부와 구체적 법률 해석은 별도로 확인해야 한다.

## 출처

- [Workspace AI Tools Addendum (12월 21일 개정)](https://workspace.google.com/terms/ai-tools/)
- [11월 24일 이전 버전](https://workspace.google.com/terms/ai-tools-20261124/)
- [Google Workspace 개발자 릴리스 노트](https://developers.google.com/workspace/release-notes.html)
- [X에서 확인한 소식](https://x.com/teedubya/status/2137751346430304372)
