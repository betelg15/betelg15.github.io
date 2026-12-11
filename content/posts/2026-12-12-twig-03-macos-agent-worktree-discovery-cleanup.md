---
title: "Twig 0.3, 여러 코딩 에이전트의 Git 워크트리를 한곳에서 본다"
date: 2026-12-12T03:50:00+09:00
tags: ["Git","macOS","코딩 에이전트"]
summary: "Claude Code·Codex 등 8개 도구의 워크트리를 찾고, 병합된 작업 사본을 확인 후 정리한다."
draft: false
---

macOS 메뉴 막대 앱 Twig가 12월 11일 v0.3을 공개했다. 기존 Codex 중심 탐색을 확장해 Claude Code, Grok Build, Devin Desktop, Antigravity, Conductor, T3 Code, OpenCode의 Git 워크트리도 표시한다. 목록에서 어떤 에이전트가 만든 작업 사본인지 볼 수 있고, 필요 없는 탐색 출처는 설정에서 끌 수 있다.

## 정리할 때 확인할 점

Twig는 main 또는 master에 병합된 깨끗한 작업 사본을 분류한다. 일반 병합뿐 아니라 fast-forward와 squash 병합도 탐지한다고 릴리스 노트에 명시돼 있다. 정리는 확인을 거치며 Git의 삭제 동작을 사용해 잠겼거나 수정 사항이 남은 사본을 건드리지 않는다. 브랜치와 기본 체크아웃은 유지된다. 팀의 기본 브랜치가 다르거나 병합 이력이 복잡할 때는 먼저 한 작업 사본에서 분류가 맞는지 확인할 만하다.

배포 대상은 macOS 14 이상, Apple Silicon·Intel 공용이다. 계정이나 클라우드 서비스 없이 로컬 Git 메타데이터와 폴더 이름을 읽는다고 제작자가 설명한다. 업데이트는 수동이며, 기본 탐색에서 제외되는 위치에 있는 Claude Code 저장소는 설정에서 따로 추가해야 한다.

- [Twig v0.3 릴리스 노트와 체크섬](https://github.com/lkuczborski/Twig/releases/tag/v0.3)
- [Twig 공개 저장소](https://github.com/lkuczborski/Twig)
