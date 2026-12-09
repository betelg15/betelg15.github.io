---
title: "자체 호스팅 Claude Managed Agents에 세션 위험 탐지 추가"
date: 2026-12-10T03:20:00+09:00
slug: claude-self-hosted-managed-agents-risk-detection
tags: ["AI", "기술"]
draft: false
---

Anthropic이 자체 호스팅 Claude Managed Agents에 위험 탐지 기능을 추가했다. Claude가 하루 한 번 실행 기록과 에이전트의 지시·허용 도구를 대조해, 자격 증명 오용이나 외부 데이터 전송처럼 운영자가 확인해야 할 행동에 근거와 권장 조치를 붙인다.

## 사전 차단과는 다르다

도구 권한 정책은 실행 전에 요청을 허용할지 결정한다. 위험 탐지는 이미 있었던 세션을 검토하는 별도 기능이다. 고위험 세션을 찾으면 알림을 보낼 수 있고, 자동 일시 정지를 켜면 반복 위험이 감지된 에이전트를 관리자 검토 전까지 멈춘다. 이미 실행된 작업을 되돌리지는 않는다. 오탐과 누락이 가능하고 너무 큰 세션은 검토 대상에서 빠질 수 있다.

## 자체 호스팅이어도 검토 데이터가 외부로 갈 수 있다

공식 문서에 따르면 검토할 세션 내용은 조직이 설정한 추론 제공자에게 전달된다. 도구 응답에 자격 증명이 들어 있었다면 그 내용도 따라갈 수 있다. 따라서 검토 기능을 켜기 전에 도구 출력에 민감한 값이 남지 않도록 하고, 추론 제공자의 데이터 처리 조건을 확인해야 한다.

- [Claude 공식 위험 탐지 문서](https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection)
- [Claude 개발자 공지](https://x.com/ClaudeDevs/status/2130723893526552608)
