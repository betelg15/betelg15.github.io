---
title: "Judgment Self-Reporting, 추적 로그에 없는 에이전트의 막힌 이유를 남긴다"
slug: "judgment-agent-self-reporting-runtime-mcp-issues"
date: 2026-12-11T06:40:00+09:00
draft: false
tags: ["Judgment Labs","MCP","AI 관측성","에이전트 운영"]
summary: "실행 중 에이전트가 도구 실패·권한 부족 등을 Issues로 보고한다. 호스팅형 서비스에만 제공된다."
---

Judgment Labs는 실행 중인 에이전트가 문제를 직접 알리는 Agent Self-Reporting을 소개했습니다. 로그는 어떤 도구가 호출됐는지 보여주지만, 응답이 엉뚱해서 에이전트가 우회했는지, 권한이 없어 필요한 단계를 건너뛰었는지는 드러나지 않을 수 있습니다.

Runtime MCP의 보고 도구는 기존에 추적하던 에이전트가 실행 중 문제를 기록하는 용도입니다. 도구 실패나 권한 부족, 서로 맞지 않는 지시를 보고하면, Judgment는 이를 추적 기록 및 대화와 함께 읽어 Issues의 후보로 삼습니다. 이 연결은 데이터 조회나 편집에 쓰는 기존 Judgment MCP와 별개이고, 보고가 실패해도 원래 작업을 중단할 필요가 없다고 문서에 명시돼 있습니다.

공식 문서상 Runtime MCP는 Judgment 호스팅 클라우드에서만 제공되며 자체 클라우드(BYOC)에는 없습니다. 조직의 프로젝트들이 하나의 런타임 토큰을 공유하기 때문에 토큰 순환이 다른 프로젝트에도 영향을 줍니다. 운영에서는 실패 사유를 남기되 실제 비밀 값이나 고객 원문을 보고문에 복사하지 않는 기준부터 정하는 편이 좋습니다. 에이전트의 보고는 검토할 단서이지 실제 원인의 확정 판정은 아닙니다.

- [Judgment Runtime MCP 공식 문서](https://docs.judgmentlabs.ai/documentation/tracing/runtime-mcp)
- [제작사의 Self-Reporting 발표](https://x.com/JudgmentLabs/status/2131134436020527487)
