---
title: "Omarchy Spaces, Git worktree와 원격 코딩 에이전트 세션을 한 사이드바에"
slug: "omarchy-spaces-worktree-ssh-agent-sessions"
date: 2026-12-11T06:00:00+09:00
draft: false
tags: ["Omarchy","Hyprland","Git worktree","AI 에이전트"]
summary: "프로젝트별 데스크톱, 로컬 worktree, SSH에서 실행하는 원격 세션을 구분해 관리하는 커뮤니티 플러그인이다."
---

Omarchy Spaces 제작자가 12월 10일 Git worktree와 원격 머신 지원을 공개했습니다. Omarchy의 Hyprland 데스크톱에서 프로젝트별로 창을 나누는 커뮤니티 플러그인에, 여러 브랜치와 머신에서 실행하는 코딩 에이전트를 구분할 수 있는 기능이 추가됐습니다.

Git worktree는 저장소를 여러 번 내려받지 않고도 브랜치별 작업 디렉터리를 만드는 Git 기능입니다. 저장소의 공식 예제는 프로젝트 메뉴에서 새 worktree를 만드는 항목을 추가합니다. 원격 연결은 별개입니다. 기존에 접근 권한이 있는 머신을 SSH로 연결하고 Rex 또는 Herdr를 세션 도구로 사용하면, 해당 머신이 사이드바에 표시됩니다. UI가 세션을 보여준다고 원격 파일을 로컬에 복제하거나 브랜치 충돌을 해결해 주는 것은 아닙니다.

플러그인은 Omarchy 4.5 이상이 필요하고, 공식 Omarchy 기본 기능이 아닙니다. 기본 메뉴와 작업공간 표시 구성요소를 교체하므로 자기 환경의 설정 변경을 먼저 확인하는 편이 좋습니다. 기존 터미널에서 실행 중인 모든 프로세스를 알아서 감지하는 것도 아닙니다. 문서는 지정된 터미널 실행 방식을 통해 Codex와 Claude Code 등의 작업 상태를 구분한다고 설명합니다. 저장소는 MIT 라이선스입니다.

- [Omarchy Spaces 공식 저장소](https://github.com/t4t5/omarchy-spaces#remote-machines)
- [제작자의 업데이트 공개](https://x.com/t4t5/status/2131069425876947142)
