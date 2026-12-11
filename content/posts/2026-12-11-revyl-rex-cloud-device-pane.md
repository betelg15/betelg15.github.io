---
title: "Rex 터미널에 Revyl 클라우드 기기 패널 추가"
date: 2026-12-11T19:20:00+09:00
summary: "코딩 에이전트 옆에서 iPhone·Android·Mac 세션을 열고 직접 조작하는 macOS 플러그인입니다."
draft: false
tags: ["AI 에이전트","모바일 테스트"]
---

Revyl이 Rex 터미널에서 클라우드 기기를 열 수 있는 MIT 라이선스 플러그인을 공개했습니다. 코딩 에이전트와 iPhone·Android·Mac 화면을 나란히 띄워 수정 후 화면을 확인할 수 있습니다.

## 개발에 어떻게 쓰나

세션 중에는 Revyl 작업 공간에서 기기를 조작하고, 종료 후에는 녹화 화면을 볼 수 있습니다. Expo와 React Native 앱은 변경 사항을 핫 리로드하는 흐름을 지원합니다. 패널을 닫는 것만으로 기기 세션이 끝나지는 않으므로 테스트 뒤에는 세션 종료 여부를 확인하는 편이 좋습니다.

## 조건과 한계

Rex 1.0.0 이상, macOS, Xcode 명령줄 도구, Revyl 로그인과 클라우드 서비스 접근이 필요합니다. MIT는 플러그인 코드에 적용되며 클라우드 사용 조건은 별개입니다. 원본 문서는 가로 화면 입력 매핑이 아직 지원되지 않는다고 명시합니다.

[Revyl 원본 저장소](https://github.com/RevylAI/revyl-rex) · [Rex 플러그인 목록](https://rexpluginmarketplace.com/plugins/revyl-rex)
