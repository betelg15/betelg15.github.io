---
title: "Expo Observe 오류·크래시 정식 출시: 문제를 일으킨 빌드와 업데이트를 찾는다"
slug: "expo-observe-error-crash-ga-agent-review"
date: 2026-12-11T06:20:00+09:00
draft: false
tags: ["Expo","React Native","관측성","AI 에이전트"]
summary: "iOS·Android 오류를 릴리스에 연결하고, 검토에 필요한 오류 맥락을 코딩 에이전트로 전달할 수 있다."
---

Expo는 12월 10일 Observe의 오류·크래시 보고를 정식 출시했습니다. 10월부터 공개 프리뷰였던 부분의 정식 전환입니다. JavaScript 오류와 iOS·Android의 네이티브 크래시를 시작 시간이나 화면 성능 지표와 같은 곳에서 보고, 해당 네이티브 빌드 또는 Expo Update에 연결할 수 있습니다.

## 어떤 정보를 에이전트로 넘기나

대시보드에서 오류를 선택하면 스택 트레이스, 플랫폼·버전별 분포와 필터 등을 담은 조사 프롬프트를 만들어 Claude Code나 Codex에 넘길 수 있습니다. 새 오류 그룹으로 Expo Workflow를 자동 실행하려면 Expo 프로젝트를 GitHub에 연결해야 합니다. 공식 예시는 에이전트가 원인과 수정안을 제시한 뒤 사람이 검토하는 흐름입니다. 운영 앱이라면 오류 로그에 계정·결제 정보가 그대로 들어가지 않도록 수집 필드를 먼저 확인해야 합니다.

네이티브 앱이 종료되는 순간에는 보고서를 바로 보낼 수 없어 다음 실행 때 전송합니다. 축약된 코드의 실제 파일과 줄을 보려면 JavaScript 소스맵과 네이티브 디버그 심볼이 각각 준비돼 있어야 합니다. 오류 보고는 SDK 57 이상, 네이티브 크래시에는 expo-observe 57.0.21 이상이 필요하며 iOS 심볼 해석 요구 버전은 더 높습니다. Datadog 전달은 이번 정식 출시와 달리 공개 프리뷰입니다.

- [Expo 정식 공개 안내](https://expo.dev/blog/observe-error-and-crash-reporting-ga)
- [오류 보고 및 심볼 문서](https://docs.expo.dev/eas/observe/errors/)
- [Expo 팀의 공개 게시물](https://x.com/expo/status/2131067808087781882)
