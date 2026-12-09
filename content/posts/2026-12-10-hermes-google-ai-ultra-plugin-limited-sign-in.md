---
title: "Hermes Agent의 Google AI Ultra 연동: 플러그인 공개와 로그인 개방은 별개"
date: 2026-12-10T04:40:25+09:00
slug: hermes-google-ai-ultra-plugin-limited-sign-in
tags: [NousResearch, HermesAgent, Gemini, OAuth]
draft: false
---

Hermes Agent 1.0에 Google AI Ultra 구독으로 Gemini를 호출하는 경로가 문서화됐다. 다만 플러그인이 있고 설정 화면에 항목이 보인다는 것과 일반 구독자가 로그인할 수 있다는 것은 다르다. [Hermes 개발팀의 공개 답변](https://github.com/NousResearch/hermes-agent/issues/166172)에서 12월 8일 기준 해당 로그인이 일반 공개되지 않았음을 확인했고, 이후 전체 개방을 확인할 공식 공지는 찾지 못했다.

## 같은 Gemini여도 구독과 API 키는 다르다

[Hermes의 Gemini 안내](https://hermesagent.com/docs/guides/google-gemini)는 Google AI Ultra 구독을 연동하는 경로와 Gemini API 키를 쓰는 경로를 구분한다. 전자는 대상 구독과 로그인 권한이 필요하다. 후자는 API 키에 연결된 할당량과 과금 조건을 따르며, Ultra 구독 한도를 그대로 쓰는 방법이 아니다. 프로젝트를 포크해 배포하더라도 공식 Hermes의 Google 로그인 권한을 그대로 물려받지는 않는다.

정리하면 연동 코드가 공개된 것은 확인되지만, 지금 모든 Ultra 구독자가 사용할 수 있다고 단정할 수는 없다. 이 기능만 보고 구독을 바꾸기보다는 공식 개방 공지를 기다리는 편이 낫다.
