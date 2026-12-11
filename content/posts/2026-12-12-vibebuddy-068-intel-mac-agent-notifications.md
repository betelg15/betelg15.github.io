---
title: "VibeBuddy 0.6.8, Intel Mac에도 코딩 에이전트 상태 표시 지원"
date: 2026-12-12T01:10:00+09:00
tags: ["Coding Agents","Hardware"]
summary: "Codex·Claude Code 입력 대기를 책상 위 장치에 표시합니다. 0.6.8은 Intel Mac 지원을 추가했고 별도 펌웨어 업데이트는 없습니다."
draft: false
---

## 무엇이 바뀌었나

VibeBuddy는 Codex나 Claude Code가 답변을 기다리는지, 작업이 끝났는지를 외부 표시 장치로 알리는 프로젝트입니다. 0.6.8 릴리스에서 Intel Mac 설치 파일이 추가됐고, Apple Silicon은 기존 설치 파일을 계속 사용합니다. 공식 릴리스는 이번 버전에 장치 펌웨어 변경이 없으며 최신 펌웨어는 0.6.5라고 명시합니다.

호스트의 훅이 상태 이벤트를 수집하고 로컬 데몬이 장치에 전달합니다. 앱을 전환하거나 알림이 사라져 현재 어느 세션이 입력을 기다리는지 놓치는 상황을 줄이려는 도구입니다.

## 도입 전 확인할 점

에이전트 자체가 장치에서 실행되는 것은 아닙니다. 지원 터미널에서 원래 세션으로 돌아가는 기능은 사용자가 필요한 권한을 허용한 경우에 적용되며, SSH로만 실행 중인 세션에는 돌아갈 로컬 창이 없을 수 있습니다. 설치 전 훅과 터미널 권한을 확인하는 편이 좋습니다.

- [VibeBuddy 0.6.8 공식 릴리스](https://github.com/second-state/vibebuddy/releases/tag/v0.6.8)
- [프로젝트 저장소](https://github.com/second-state/vibebuddy)
