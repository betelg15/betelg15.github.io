---
title: "Linear Workbench 베타: 로컬·클라우드 코딩 에이전트를 한곳에서 검토"
date: 2026-12-10T14:32:00+09:00
slug: linear-workbench-cloud-local-coding-agents-beta
tags: [AI, 코딩 에이전트, Linear]
draft: false
---

Linear가 서로 다른 코딩 에이전트의 작업을 프로젝트별로 모아 보는 **Workbench**를 공개했습니다. 현재는 신청형 베타입니다. 기존의 Linear Code가 이슈를 받아 코드를 고치는 실행 도구라면, Workbench는 여러 에이전트의 진행 상황과 결과를 사람이 확인하는 작업 화면입니다.

## 이슈에서 시작해 변경 내용을 검토하기까지

- **실행 위치를 고릅니다.** Linear Code뿐 아니라 Codex·Cursor·Devin 같은 외부 클라우드 에이전트나 사용자 컴퓨터에서 실행하는 로컬 에이전트도 지원 대상으로 소개됐습니다. Linear는 로컬 실행에서 기존 에이전트 구독을 쓸 수 있다고 설명합니다.
- **작업 맥락을 함께 넘깁니다.** 이슈와 프로젝트 정보를 에이전트가 참조하므로, 작업 배경을 채팅마다 다시 입력하지 않아도 됩니다. 담당자는 진행 중 피드백을 주거나 터미널에서 이어받을 수 있습니다.
- **검토가 필요한 작업을 먼저 봅니다.** 변경 내역, 코드 댓글, 스크린샷을 대화와 함께 볼 수 있고, 합치기 전에 실행 결과를 미리보기에서 확인할 수 있습니다.

## 도입할 때 확인할 점

베타에서는 작은 수정 한 건을 로컬 실행과 클라우드 실행으로 각각 맡겨보고, 어떤 저장소와 이슈 정보가 각 에이전트에 전달되는지 확인하는 편이 좋습니다. 기존 로컬 구독을 쓸 수 있다는 안내가 모든 클라우드 실행 비용을 포함한다는 뜻은 아닙니다. Linear Code의 클라우드 실행에는 별도 AI 크레딧이 필요하다고 [공식 문서](https://linear.app/docs/linear-cloud-coding-agent)에서 안내합니다. Workbench 정식 출시일과 외부 에이전트별 세부 비용은 공개 안내에서 확인되지 않았습니다.

출처: [Linear Workbench](https://linear.app/workbench), [The new Linear](https://linear.app/releases/2026).
