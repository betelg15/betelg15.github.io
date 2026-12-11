---
title: "Moshi Chief, 코딩 에이전트가 맡긴 일과 대기 상태를 아이폰에서 확인"
date: 2026-12-11T13:50:00+09:00
draft: false
tags: ["agents", "iOS", "developer-tools"]
summary: "호스트의 에이전트를 한곳에서 관리하고, 실행 중인 일과 사용자 입력이 필요한 일을 분리합니다."
---

모바일 터미널 Moshi의 Chief 화면에서 지정한 호스트 에이전트의 위임 작업, 타이머와 대기 상태를 볼 수 있습니다. 제작자가 소개한 흐름은 여러 세션을 직접 순회하는 대신, 호스트별 Chief에게 상태를 물어보고 필요한 작업으로 들어가는 방식입니다.

Moshi Desktop에서는 호스트에 설치된 Claude나 Codex를 골라 시작할 수 있고, iPhone에서는 실행 중인 호스트 에이전트를 Chief로 지정할 수 있습니다. iPhone의 작업 목록은 실행 중·사용자 입력 필요·타이머 및 확인 대기를 구분합니다. 이 목록 표시에는 해당 기능을 탑재한 Moshi iOS와 호스트의 moshi-hook 0.4.77 이상이 필요합니다. 호스트의 터미널 세션에서 동작하므로 별도의 클라우드 에이전트가 생기는 기능은 아닙니다.

공식 문서에 따르면 Chief를 교체하거나 제거하면 열려 있던 작업, 알림과 확인 일정은 새 Chief에 자동으로 인계되지 않습니다. 장시간 작업을 맡길 때라면 호스트 연결과 담당 세션을 유지하고, 인계해야 할 상태는 따로 기록하는 편이 낫습니다.

- [Moshi Chief 공식 문서](https://getmoshi.app/docs/chief-of-staff)
- [moshi-hook 0.4.77 릴리스](https://github.com/rjyo/homebrew-moshi/releases/tag/v0.4.77)
