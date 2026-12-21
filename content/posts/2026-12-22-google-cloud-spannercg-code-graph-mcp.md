---
title: "Google Cloud SpannerCG: 코딩 에이전트의 파일 탐색을 코드 그래프로 줄이는 방식"
date: "2026-12-22 06:56:00 +0900"
slug: "2026-12-22-google-cloud-spannercg-code-graph-mcp"
tags: ["Google Cloud","SpannerCG","MCP","코딩 에이전트"]
summary: "Google Cloud 자체 비교 실험의 최대 감소치와, 팀 환경에서 따로 측정할 비용을 구분한다."
---

Google Cloud가 12월 19일 [SpannerCG를 소개했다](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner). 오픈소스 코드 인덱서와 MCP 도구를 묶어, 코딩 에이전트가 큰 저장소에서 파일을 여러 번 훑기 전에 코드 구조와 의존 관계를 그래프로 조회하도록 한다. Google에 따르면 원본 소스 파일은 개발 환경에 남고 그래프 메타데이터는 팀의 Spanner 인스턴스에 저장된다. 따라서 원본 파일이 전송되지 않는다는 설명과, 메타데이터도 외부 환경에 전혀 저장되지 않는다는 주장은 다르다.

## 토큰 감소 수치는 어디서 나왔나

Google Cloud는 오픈소스 저장소에서 기존 에이전트 파일 검색과 비교한 내부 A/B 테스트에서 최대 50% 적은 토큰과 최대 65% 적은 도구 호출을 보고했다. 평균치나 일반적인 보장 수치가 아니다. 공지에서도 저장소의 구조와 언어, 모델이 사용하는 추론량, 에이전트 실행 환경에 따라 결과가 달라졌다고 설명한다. 토큰 최대 50% 감소는 전체 비용 50% 절감을 뜻하지 않는다. 인덱스 구축·갱신과 Spanner 운영 비용은 개선 여부를 평가할 때 따로 계산해야 한다.

## 먼저 비교해볼 작업

여러 모듈이 공통 API를 호출하는 저장소라면, 같은 API 변경 과제를 두 방식으로 수행하고 놓친 호출처, 입력 토큰, 도구 호출 횟수, 작업 시간, 테스트 결과를 함께 기록하는 편이 좋다. 탐색에 쓰는 토큰이 줄어도 변경 영향 범위를 빠뜨리면 제품팀의 검토 비용이 오를 수 있다. Claude Code, Google Antigravity, OpenAI Codex 연동은 공식 발표에 명시되어 있다.
