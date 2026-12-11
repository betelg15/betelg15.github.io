---
title: "Claude Code 터미널 옆에서 Markdown 초안을 보는 커뮤니티 모드"
date: 2026-12-11T18:40:00+09:00
draft: false
tags:
  - AI
  - Claude Code
summary: "v0.1.0은 별도 브라우저나 포트 없이 Markdown 파일을 채팅 옆에 표시하고 변경을 따라간다."
---

커뮤니티 프로젝트 **claude-markdown-preview**가 12월 11일 v0.1.0을 공개했다. Claude Code가 작성한 계획서·이슈·PR 본문을 터미널 채팅 옆 패널에서 읽는 모드다. 파일이 바뀌면 작성자가 누구든 패널을 다시 그린다.

별도의 브라우저나 HTTP 포트를 열지 않고 터미널 안에서 그리므로, 에이전트가 원격 호스트에서 실행될 때도 같은 방식으로 볼 수 있다고 제작자는 설명한다. 예컨대 에이전트가 긴 PR 초안을 쓰는 동안 채팅을 유지한 채 산출물만 확인할 수 있다.

Anthropic 공식 기능은 아니다. TypeScript 플러그인 훅을 지원하는 터미널용 Claude Code가 필요하고, 제작자가 명시한 테스트 환경은 macOS의 Claude Code 2.1.345다. 이미지는 대체 텍스트로 표시되므로 브라우저 렌더링과 같지 않다. 코드 라이선스는 MIT이며, 회사 저장소에 적용한다면 플러그인 소스와 접근 범위를 먼저 검토하는 편이 좋다.

- [프로젝트와 사용 조건](https://github.com/babarot/claude-markdown-preview)
