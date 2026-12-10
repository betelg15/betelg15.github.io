---
title: "Langfuse: 에이전트 실행 전체를 API와 MCP로 평가하기"
slug: "langfuse-trace-evaluations-api-mcp"
date: 2026-12-11T02:20:00+09:00
draft: false
tags: ["Langfuse","에이전트 평가","MCP"]
summary: "12월 10일 베타로 실행 기록 전체를 평가하는 규칙을 API와 MCP에서 설정할 수 있습니다."
---

Langfuse는 12월 10일 실행 기록 전체를 평가하는 규칙을 Public API와 MCP에서 설정할 수 있게 했습니다. 실행 단위 평가 자체는 12월 4일 베타로 나왔고, 이번 변화는 관리 화면 외에 코드나 에이전트 도구에서도 규칙을 설정할 수 있다는 점입니다.

규칙의 대상을 trace로 지정하면 기록의 메시지 스레드를 평가기에 넘길 수 있습니다. MCP에서는 기존 기록을 대상으로 평가기를 시험할 수 있다고 안내합니다. 프로젝트마다 수동 설정하기보다 규칙을 배포 코드와 함께 버전별로 관리하려는 팀에 유용합니다.

최종 JSON 형식만 확인한다면 해당 응답만 검사하면 됩니다. 반대로 승인 뒤에 실행했는지처럼 여러 단계의 순서를 점검하려면 전체 기록이 적합합니다. 베타인 만큼 자체 호스팅 지원 버전과 권한, 평가기에 전달되는 메시지의 민감정보 범위를 확인해야 합니다.

- [12월 10일 공식 변경 이력](https://langfuse.com/changelog/2026-12-10-trace-evaluations-api-mcp) · [12월 4일 베타](https://langfuse.com/changelog/2026-12-04-trace-evaluations-beta)
