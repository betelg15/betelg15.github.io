---
title: "LiveKit·Anam의 산타 찾기 게임: 질문 20개로 살펴보는 실시간 AI 아바타"
date: "2026-12-22 06:34:00 +0900"
slug: "2026-12-22-livekit-anam-santas-sleigh-avatar-game"
tags: ["LiveKit", "Anam", "AI 아바타", "음성 AI"]
summary: "산타와 영상 통화하며 도시를 찾는 게임에서 LiveKit Agents와 Anam 아바타가 맡는 역할을 살펴본다."
---

LiveKit과 Anam이 산타와 영상 통화하며 썰매가 있는 도시를 맞히는 웹 게임을 공개했다. [공식 데모](https://anam.ai/avatar-games/santas-sleigh)는 후보 도시 50곳 중 하나를 예·아니요 질문 최대 20개로 찾는 방식이라고 안내한다. 찾은 도시를 기록하는 여권 화면도 있다. [LiveKit의 공개 안내](https://x.com/livekit/status/2135116176107970872)는 대화에 LiveKit Agents, 영상 아바타에 Anam 플러그인을 썼다고 설명한다.

## 대화와 영상은 어떻게 나뉘나

음성으로 대화하는 에이전트와 입 모양을 맞춰 영상을 내보내는 작업자가 분리된다. [LiveKit의 아바타 문서](https://docs.livekit.io/agents/models/avatar/)에 따르면, 에이전트가 생성한 음성은 별도의 아바타 참여자에게 전달되고, 이 참여자가 동기화된 오디오와 비디오를 방에 발행한다. 데모는 Anam의 Cara-4.1 Express를 소개한다. [Anam 플러그인 문서](https://docs.livekit.io/agents/models/avatar/plugins/anam/)에는 Python·Node.js용 연동이 안내되어 있고, 개발자가 직접 붙일 때는 Anam API 키가 필요하다.

## 이 데모가 보여주는 것과 보여주지 않는 것

정답과 질문 횟수가 정해진 게임은 자유 대화형 캐릭터보다 동작을 확인하기 쉽다. 비슷한 제품을 평가한다면 첫 답변이 나오기까지 걸리는 시간, 음성과 입 모양의 어긋남, 질문 횟수의 일관성을 따로 측정해볼 만하다. 공식 페이지와 구성 문서는 확인했지만, 실제 통화 품질이나 응답 지연을 측정한 것은 아니다. 이 공개 소식은 아바타 활용 데모이며 새 기반 모델 출시나 성능 벤치마크는 아니다.
