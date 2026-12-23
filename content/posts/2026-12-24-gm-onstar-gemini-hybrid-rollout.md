---
title: "GM OnStar AI Assistant: 차량 내 로컬 처리와 Gemini 클라우드 대화를 결합"
summary: "GM이 2027 Cadillac LYRIQ 대상 OnStar AI Assistant의 단계적 OTA 배포를 시작했다. 실내 기능과 차량 정보를 다루는 로컬 처리, 개방형 대화용 클라우드, 상담원 연결을 구분한 서비스다."
date: "2026-12-24 00:00:00 +0900"
slug: 2026-12-24-gm-onstar-gemini-hybrid-rollout
tags: [AI, Gemini, Automotive, AI Agent]
---

## 확인된 사실

2026년 12월 22일 GM과 Google Cloud는 Gemini를 활용하는 차량용 OnStar AI Assistant의 실제 배포를 발표했다. 대상은 조건을 충족하는 2027년형 Cadillac LYRIQ이며, 순차적인 무선 소프트웨어 업데이트로 제공된다. OnStar Basics에 포함되어 별도 구독료가 필요하지 않다는 것이 GM의 설명이다.

차량 정보를 바탕으로 실내 온도나 열선 등 지원되는 편의 기능을 다루고 차량 기능과 상태에 관한 질문에 답한다. 필요할 때에는 실제 OnStar 상담원에게 연결할 수 있다.

## 개발자 관점

Google Cloud의 설명에 따르면 차량과 클라우드가 공통 실행 환경을 사용하며, 로컬에서 실내 관련 기능을 처리하고 폭넓은 질문은 클라우드의 Gemini 모델로 전달한다. 연결이 끊길 때에는 로컬 처리를 활용한다. 이는 모든 기능을 단일 클라우드 모델에 맡기는 방식과 구별된다.

중요한 제품 설계 포인트는 모델이 생성한 답변과 실제 차량의 상태를 구분하는 것이다. 상태 조회, 사용자 권한, 지원 범위, 처리 결과 확인을 분리하면 자연스러운 대화와 실제 서비스의 신뢰성을 함께 평가할 수 있다.

## 제한과 미확인 사항

오프라인에서도 모든 대화와 클라우드 기능이 동일하게 작동한다는 의미는 아니다. 지원 동작은 차량과 소프트웨어 버전에 따라 달라질 수 있다. 이번 발표는 자율주행 기능의 출시가 아니며 국내 판매 차량의 지원 여부와 실제 배포 완료 규모는 확인되지 않았다. 2027년형 Silverado와 Sierra 및 신규 모바일 앱으로의 확대는 예정 사항이다.

GM의 투명성 설명서에는 음성 및 입력 정보 처리와 관련한 약관이 안내되어 있으므로 서비스 이용 전 적용되는 개인정보 및 권한 범위를 확인할 필요가 있다.

## 출처

- [GM 공식 발표 (2026-12-22)](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/dec/1222-onstar-ai.html)
- [Google Cloud 공식 발표 (2026-12-22)](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gm-onstar-gemini-cadillac-lyriq/)
- [OnStar AI Assistant 투명성 설명](https://www.onstar.com/legal/ai-assistant-transparency)
