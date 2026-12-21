---
title: "Raycast Agents, Mac에서 코딩 작업마다 worktree를 나눈다"
date: 2026-12-21 20:20:00 +0900
slug: 2026-12-21-raycast-agents-mac-worktree-review
tags: ["AI 에이전트", "개발도구", "macOS"]
summary: "Raycast가 별도 Mac 앱을 공개했다. 작업마다 Git worktree를 만들고 변경을 검토할 수 있지만, 팀 공유 프로젝트와 클라우드 실행의 제공 상태는 다르다."
---

Raycast는 12월 17일 기존 런처와 별개인 **Raycast Agents**를 공개했다. 사용자가 저장소와 할 일을 지정하면 별도의 Git worktree에서 작업하고, 앱 안에서 변경 내용을 검토한 뒤 PR로 이어갈 수 있다. 12월 18일자 macOS 2.18 변경 기록에도 이 별도 앱이 소개됐다.

### worktree가 해결하는 문제

작업 디렉터리를 분리하면 여러 작업이 동시에 같은 체크아웃을 수정하는 일을 줄일 수 있다. 가령 한 작업에서 API 테스트를 추가하는 동안 다른 작업에서 문서를 고치고, 각각의 변경을 따로 비교할 수 있다. 다만 worktree는 Git 작업 분리 수단이지 보안 격리가 아니다. 서로 다른 브랜치에서 같은 코드를 수정하면 병합 충돌이 생길 수 있고, 저장소별 명령이나 접근 권한도 별도로 검토해야 한다.

### 지금 쓸 수 있는 범위

Raycast 구독 없이 앱을 쓸 수 있지만 Raycast 계정과 지원되는 Claude 또는 ChatGPT 구독을 연결하는 방식이다. **앱 무료와 모델 사용량 무제한은 같은 말이 아니다.** 현재 발표에서 에이전트는 Mac에서 실행되며, 랩톱이 닫혀 있어도 일하는 클라우드 실행은 향후 계획이다. 팀 공유 프로젝트도 일반 제공이 아니라 얼리 액세스다.

- [Raycast 공식 발표](https://www.raycast.com/blog/introducing-raycast-agents)
- [공식 코딩 사용 설명서](https://manual.raycast.com/agents/coding)
- [macOS 2.18 변경 기록](https://www.raycast.com/changelog/macos/2-18)
