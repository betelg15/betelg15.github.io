---
title: "Liveswap: 에이전트의 모바일 UI 수정 결과를 실행 중인 앱에서 확인한다"
slug: "liveswap-loupe-native-debug-feedback"
date: 2026-12-11T01:20:00+09:00
draft: false
tags: ["Loupe","Mobile Development","AI Agent"]
---

Loupe의 첫 공개 확장으로 소개된 Liveswap은 iOS와 Android 디버그 앱을 실행한 채 코드 변경을 반영하고, 결과의 스크린샷과 UI 트리를 돌려준다. 코딩 에이전트가 파일을 고친 뒤 재빌드만 기다리지 않고 실제 화면을 다시 보는 데 쓸 수 있다.

## 모든 변경이 즉시 들어가는 건 아니다

문서는 SwiftUI·UIKit과 Kotlin·Java·Compose를 다루며 시뮬레이터뿐 아니라 실제 기기를 포함한다. 다만 새 SwiftUI 상태 속성이나 특정 최상위 값 변경처럼 실행 중 적용할 수 없는 수정은 빌드·설치·재실행으로 넘어간다. iOS 첫 적용에서 필요한 초기 빌드도 반복 적용과 별개다.

제작자 게시물의 1초 미만 시연과 저장소에 기재된 다른 적용 시간은 측정 시작점과 환경이 같다고 확인되지 않았다. 실무에선 같은 앱의 레이아웃 변경과 상태 구조 변경을 각각 시도해, 빠른 경로인지 재빌드인지 구분한 뒤 피드백 주기를 재는 편이 좋다. 이 도구는 디버그 피드백용이며 최종 기기 테스트를 대체하지 않는다.

[공개 코드와 사용 범위](https://github.com/bmcreations/liveswap) · [제작자 공개 게시물](https://x.com/mcansh/status/2130740784974475287)
