---
title: "Synara 2.0: 여러 코딩 에이전트의 작업을 Git worktree로 나눈다"
slug: "synara-20-mates-worktree-parallel-tasks"
date: 2026-12-11T05:10:00+09:00
draft: false
tags: ["Synara","Git worktree","코딩 에이전트"]
summary: "읽기 전용 대화와 실제 파일 변경, 병렬 작업 한도를 구분합니다."
---

[Synara 2.0 릴리스](https://github.com/Emanuele-web04/synara/releases/tag/v2.0.0)는 SynMate가 역할이 다른 에이전트에 일을 나누고 결과를 한 번에 요약하는 Mates 기능을 추가했습니다. 병렬 대화 수보다 더 중요한 점은 상황을 논의하는 채팅과 파일을 실제로 바꾸는 작업 환경을 분리한 것입니다.

## 파일 수정은 작업별 worktree에서

공식 릴리스에 따르면 Mate의 대화는 읽기 전용이고, 코드 변경은 작업별 Git worktree에서 실행됩니다. 각 Mate는 한 번에 하나의 작업을 실행하며, 전체 병렬 작업의 기본값은 3개입니다. 설정에서 1~8개로 바꿀 수 있습니다. 앞선 결과에 의존하는 작업은 그 작업의 브랜치에서 시작합니다. 승인 질문과 중단 버튼은 해당 작업 카드에서 볼 수 있습니다.

[worktree 문서](https://www.trysynara.com/docs/workflows/worktrees)가 설명하듯, 대화를 여러 개 열기만 해서는 작업 파일이 격리되지 않습니다. 또 worktree는 변경을 분리하지만 브랜치를 합칠 때 생기는 충돌까지 없애주지는 않습니다. 먼저 서로 다른 모듈의 작은 수정으로 시작하고, 테스트와 합치는 순서를 작업 경계에 맞춰 정하는 편이 좋습니다.
