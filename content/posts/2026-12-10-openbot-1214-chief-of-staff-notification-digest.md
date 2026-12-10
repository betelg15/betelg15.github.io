---
title: "OpenBot 1.2.14, 여러 봇의 알림을 Chief of Staff로 모아 보여준다"
date: 2026-12-10T10:30:01+09:00
slug: openbot-1214-chief-of-staff-notification-digest
tags: ["AI 에이전트","OpenBot","업무 자동화"]
draft: false
---

[OpenBot 1.2.14](https://github.com/CopilotKit/OpenBot/releases/tag/v1.2.14)는 여러 업무용 봇이 띄운 알림을 한곳에 모으는 Chief of Staff 기능을 추가했다. [공식 X 발표](https://x.com/0penBot/status/2130779620471648645)에서 소개한 핵심은 봇을 새로 만드는 템플릿이 아니라, 기존 봇의 알림이 사용자에게 도달하는 경로를 고르는 기능이다.

릴리스 문서에 따르면 보고 대상으로 지정한 봇은 사용자에게 직접 알리지 않는다. Chief of Staff가 올라온 항목을 시간당 최대 한 번, 그리고 사용자 시간 기준 매일 오전 7시에 살핀다. 어떤 봇이 올린 항목인지 표시하며, 직접 알림을 유지할 봇은 따로 둘 수 있다.

따라서 일반 진행 상황은 묶되, 장애나 마감처럼 즉시 봐야 하는 알림은 직접 받도록 분리하는 편이 좋다. 여러 알림을 모으는 기능이 각 봇의 실행 권한을 자동으로 줄이거나 늘리는 것은 아니다.
