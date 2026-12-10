---
title: "Upstash Box가 Antigravity CLI를 내장: 실행 환경과 모델 인증은 별개다"
slug: "upstash-box-antigravity-harness-auth"
date: 2026-12-11T00:20:00+09:00
draft: false
tags: ["Upstash","Antigravity","AI Agent"]
---

Upstash가 12월 10일 Box에서 Antigravity CLI를 내장 에이전트로 지원한다고 발표했다. 공식 SDK 문서에도 Antigravity가 내장 실행기로 들어 있다. 개발자가 직접 CLI를 설치한 범용 컨테이너를 준비하는 대신, 박스의 작업 환경과 에이전트를 따로 구성하는 방식이다.

## 발표와 문서에서 각각 확인되는 것

Box는 에이전트가 코드를 다루는 실행 환경이고, 문서에 나온 Antigravity는 Gemini 모델을 쓰는 CLI다. 공식 X 발표는 Google OAuth와 구독 사용도 언급하지만, 확인한 SDK 문서의 Antigravity 예시는 Gemini API 키를 요구한다. 따라서 SDK 작업에서도 개인 구독이 곧바로 API 키를 대체한다거나 기존 구독에 박스 비용이 포함된다고 해석하면 안 된다.

도입을 검토한다면 먼저 공개 샘플 저장소 하나에서 CLI 경로와 SDK 경로의 인증·과금을 각각 확인할 만하다. 컨테이너 격리는 연결한 저장소 토큰이나 네트워크 권한까지 자동으로 최소화하지 않는다. 처음에는 읽기 권한만 부여하고, 쓰기와 배포는 별도 단계로 유지하는 편이 안전하다.

[공식 발표](https://x.com/upstash/status/2131030836145500537) · [Box 에이전트 문서](https://upstash.com/docs/box/overall/agent) · [Box 요금](https://upstash.com/pricing/box)
