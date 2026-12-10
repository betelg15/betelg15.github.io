---
title: "StaffDeck 1.0.0 공개: 업무 에이전트에 앱 조작 기능 추가"
date: 2026-12-10T10:20:02+09:00
slug: staffdeck-100-computer-use-authorized-apps
tags: ["AI 에이전트","Computer Use","OpenBMB"]
draft: false
---

OpenBMB가 [StaffDeck 1.0.0](https://github.com/OpenBMB/StaffDeck/releases/tag/v1.0.0)을 공개했다. [팀의 발표](https://x.com/OpenBMB/status/2130678817845133624)는 사용자가 허용한 앱의 인터페이스를 탐색하고 조작하는 Computer Use를 주요 변경으로 소개한다. 공개 버전 태그가 있지만 세부 기능과 실행 환경은 [프로젝트 설명](https://github.com/OpenBMB/StaffDeck)을 함께 보는 편이 좋다.

이 기능은 연결 API로만 처리하기 어려운 화면 속 작업을 맡기는 용도다. 브라우저나 데스크톱 화면을 읽는 작업과, 버튼을 눌러 외부로 메시지를 보내거나 데이터를 바꾸는 작업은 같은 권한으로 취급하면 안 된다.

README에 따르면 앱은 OpenAI 호환 모델 엔드포인트를 사용한다. 설치했다고 모델까지 기기 안에서 실행되는 것은 아니며, 사용한 엔드포인트에 따라 데이터 처리 위치가 달라진다. 실제 조직에 연결하기 전에는 테스트 계정에서 읽기·쓰기 범위와 승인 절차를 나눠 확인할 필요가 있다.
