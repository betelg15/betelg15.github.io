---
title: "Claude Code 자체 호스팅 Agent Proxy 베타: 내부 API 권한과 데이터 전송을 구분"
date: 2026-12-22 01:32:00 +0900
slug: "2026-12-22-claude-code-self-hosted-agent-proxy-beta"
tags: ["Claude Code","AI 기술"]
summary: "Claude Code 2.1.352의 자체 호스팅 프록시가 조직 자격 증명을 다루는 방식과 운영 제약을 살펴봤다."
---

Anthropic이 Claude Code 2.1.352에서 자체 호스팅 Agent Proxy의 Linux 공개 베타를 추가했다. 조직이 운영하는 Claude Code 러너와 내부 API 사이에 프록시를 두고, Claude Tag에서 정한 접근 범위를 세션에 적용하는 방식이다. [변경 기록](https://code.claude.com/docs/en/changelog?v=2.1.352) · [공식 문서](https://code.claude.com/docs/en/self-hosted-agent-proxy)

허용된 요청은 프록시가 서비스용 자격 증명을 붙여 보내므로 세션에 비밀값을 직접 넣지 않아도 된다. 프록시가 내부망에 있어도 Claude Code 세션이 완전히 오프라인으로 동작하는 것은 아니다. 요청 허용 여부를 확인하는 과정과 모델 호출 등은 Anthropic과 통신한다. 어떤 데이터가 나가는지 회사 정책과 공식 문서를 대조해야 한다. [데이터 흐름 문서](https://code.claude.com/docs/en/self-hosted-agent-proxy-data)

도입 시에는 필요한 내부 API에만 좁은 권한을 붙이고, 허용하지 않은 호출이 실제로 차단되는지 비운영 환경에서 확인하는 편이 좋다. 프록시 경유 시 SSH Git, GitHub GraphQL, 일반 gRPC와 일부 WebSocket은 지원되지 않는다. HIPAA 등 제한된 규정 준수 설정이 적용된 조직에서는 이 베타를 쓸 수 없다.
