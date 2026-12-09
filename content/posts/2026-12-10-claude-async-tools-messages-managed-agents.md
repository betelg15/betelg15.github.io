---
title: "Claude 비동기 도구 출시: 테스트를 기다리는 동안에도 답변"
date: 2026-12-10T06:00:02+09:00
slug: claude-async-tools-messages-managed-agents
tags: ["Claude","Anthropic","Agents","API"]
draft: false
---

Anthropic이 12월 9일 Messages API에 비동기 도구를 추가했습니다. Claude Managed Agents에서는 같은 목적의 기능을 베타로 제공합니다. 빌드나 테스트처럼 몇 분 걸리는 사용자 정의 도구가 실행 중이어도 Claude는 다른 도구를 호출하거나 사용자 질문에 답할 수 있습니다.

## Messages API와 Managed Agents의 차이

Messages API에서 앱은 오래 걸리는 도구 호출에 우선 `tool_result`와 `status: "running"`을 반환하고, 완료되면 결과를 다시 보냅니다. 할 일이 없으면 모델이 앱이 선언한 대기 도구를 호출할 수 있습니다. 작업을 실제로 실행하고, 진행 상태와 타임아웃을 관리하는 쪽은 여전히 앱입니다. API가 대기 동안 연결을 계속 열어두는 방식은 아닙니다.

Managed Agents에서는 세션 생성 시 `async_tools`를 켭니다. 기존 도구 연동을 바꿀 때는 이벤트와 결과 전달 방식이 달라지므로 Managed Agents 문서를 따로 확인해야 합니다.

## 언제 쓸 만한가

테스트 결과가 나오기 전에 변경된 파일을 설명하거나, 데이터 적재를 시작한 뒤 독립적인 분석을 먼저 진행할 때 유용합니다. 반대로 몇 초 만에 끝나는 호출은 늦은 결과를 보내기 위한 추가 요청 때문에 일반 도구가 더 단순할 수 있습니다. 지원 범위도 모델과 플랫폼별로 다릅니다. Claude API에서는 Models API의 `capabilities.async_tools.supported`로 모델별 지원을 확인할 수 있습니다.

출처: [Anthropic 12월 9일 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) · [Messages API 문서](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) · [Managed Agents 문서](https://platform.claude.com/docs/en/managed-agents/async-tools)
