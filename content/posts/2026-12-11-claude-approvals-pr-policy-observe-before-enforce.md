---
title: "Claude Approvals: PR 자동 승인을 켜기 전에 관찰 모드부터"
slug: "claude-approvals-pr-policy-observe-before-enforce"
date: 2026-12-11T05:10:00+09:00
draft: false
tags: ["Claude","GitHub","코드 리뷰"]
summary: "정책을 판단하는 에이전트와 실제 병합 규칙을 분리하고 관찰 모드 비용을 확인합니다."
---

[Claude 개발팀의 안내](https://x.com/ClaudeDevs/status/2131114528100237504)는 Claude Approvals를 실제 승인에 쓰기 전에 관찰 모드로 정책을 평가하라고 권합니다. Claude Duet에서 작업을 승인하는 기능과는 달리, 저장소의 GitHub PR을 대상으로 하는 Claude Ship의 일부입니다.

## 저장소 정책과 병합 권한은 별개입니다

[Anthropic 변경사항](https://claude.com/changelog/claude-ship-unblocks-pull-requests)에 따르면 Team·Enterprise용 공개 베타이고, 기본 브랜치에 승인 정책 파일이 들어가면 실행됩니다. 관찰 모드는 정책이 어떤 판단을 내릴지 보고하는 용도입니다. 실제 병합은 GitHub 브랜치 규칙과 설정을 함께 따릅니다. PR Steward는 실패한 검사를 살피는 별 기능이고, PR 승인·병합을 맡도록 설계된 것이 아닙니다.

## 관찰은 무과금과 동의어가 아닙니다

[과금 안내](https://claude.com/resources/articles/introducing-claude-ship)에 따르면 정책의 분류 작업이나 정책이 요청하는 코드 리뷰는 관찰 모드에서도 비용이 생길 수 있습니다. 문서 전용 변경과 인증·결제 로직처럼 사람이 봐야 할 변경을 구분해, 실제 PR 표본에서 정책 판단과 사람의 판단이 얼마나 어긋나는지부터 보는 편이 좋습니다.
