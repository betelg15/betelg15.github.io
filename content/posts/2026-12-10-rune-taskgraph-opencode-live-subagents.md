---
title: "Rune Taskgraph: OpenCode 하위 에이전트 작업을 트리로 확인"
date: 2026-12-10T10:10:01+09:00
slug: rune-taskgraph-opencode-live-subagents
tags: ["OpenCode","AI 에이전트","개발 도구"]
draft: false
---

OpenCode Rune용 공개 플러그인 Rune Taskgraph는 한 세션에서 생성된 하위 에이전트를 트리나 카드 그래프로 보여준다. [개발자 시연](https://x.com/Anak1n_I/status/2130819014150480030)과 [MIT 저장소](https://github.com/Anak1n-twelf/rune-taskgraph)에서 작업 계층과 두 가지 표시 방식을 확인할 수 있다.

각 노드에서 진행 상태와 결과를 볼 수 있고, 노드를 선택하면 해당 세션 탭으로 이동한다. 첫 요청의 일부와 백그라운드 셸 상태를 함께 보여주는 이유는 부모 세션에서 하위 작업이 어디까지 진행됐는지 추적하기 위해서다.

새 에이전트 모델이나 OpenCode 코어 배포가 아니라 Rune용 시각화 플러그인이다. 세션 내용을 보여주는 화면인 만큼 고객명이나 비공개 프롬프트가 있는 작업을 화면 공유할 때는 노출 범위를 먼저 확인하는 편이 좋다.
