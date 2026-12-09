---
title: "React Native 0.89, 코딩 에이전트도 프레임과 WebSocket 기록을 확인"
date: 2026-12-10T04:30:31+09:00
slug: react-native-089-agent-debugging-cdp
tags: [ReactNative, DevTools, 에이전트, 디버깅]
draft: false
---

[React Native 0.89 릴리스 노트](https://reactnative.dev/blog/2026/12/09/react-native-0.89)에 따르면 DevTools에 추가된 프레임 타이밍, 화면 캡처, WebSocket 이벤트 기록을 Chrome DevTools Protocol(CDP)로 연결한 코딩 에이전트에서도 사용할 수 있다. 새 AI 모델이나 완성형 디버깅 에이전트가 들어간 것이 아니라, 기존 에이전트가 앱의 실행 상태를 살필 때 활용할 정보가 늘어난 것이다.

## 언제 멈췄는지와 그때 화면이 어땠는지를 함께 본다

Performance 패널은 프레임별 소요 시간을 보여준다. 화면 캡처를 켜면 달라진 프레임의 이미지가 시간순으로 남아, 화면이 밀리거나 끊긴 순간을 기록과 대조할 수 있다. Network 패널의 WebSocket 이벤트는 실시간 업데이트가 늦었을 때 화면 문제인지, 데이터가 늦게 도착한 것인지 구분하는 데 참고할 수 있다. 기록 시각이 비슷하다는 것만으로 원인이 입증되는 것은 아니다.

화면이나 네트워크 기록에는 실제 사용자 데이터가 들어갈 수 있다. 에이전트와 공유할 기록은 테스트 계정과 샘플 데이터로 만드는 편이 안전하다. 한편 Swift Package Manager 기본값 변경은 macOS에서 Community CLI로 만드는 새 프로젝트에 적용되며, 기존 CocoaPods 프로젝트가 업그레이드만으로 자동 전환되는 것은 아니다.
