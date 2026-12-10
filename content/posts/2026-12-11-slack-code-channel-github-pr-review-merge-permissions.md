---
title: "Slack Code 채널에서 GitHub PR을 리뷰하고 병합한다"
slug: "slack-code-channel-github-pr-review-merge-permissions"
date: 2026-12-11T05:30:00+09:00
draft: false
tags: ["Slack","GitHub","코딩 에이전트"]
summary: "12월에 안내된 PR 탭과 리뷰 동기화, 기존 GitHub 권한의 적용 범위를 정리합니다."
---

[Slack의 12월 변경 안내](https://slack.com/help/articles/115004846068-Slack-updates-and-changes)에 따르면 코드 채널 안에서 GitHub PR을 열고 리뷰하고 병합할 수 있습니다. 에이전트를 채널에서 부르는 기능에 더해, 에이전트가 만든 코드의 검토 상태를 같은 대화에서 이어서 볼 수 있게 된 것입니다.

## 채널에는 작업 대화, PR 탭에는 코드와 검사 결과

[공식 사용법](https://slack.com/help/articles/58148396890643-Create-review-and-merge-pull-requests-in-a-code-channel)을 보면 에이전트가 PR을 열 때 해당 PR의 채널 탭이 생깁니다. 같은 채널에 PR이 여러 개면 탭도 각각 생깁니다. 코드 변경에 댓글을 달거나 리뷰를 요청할 수 있고, 승인·변경 요청·CI 상태는 GitHub와 Slack 양쪽에서 확인할 수 있습니다.

## Slack 채널 가입이 GitHub 권한을 주지는 않습니다

[연결 가이드](https://slack.com/help/articles/58175569114259-Connect-your-GitHub-organization-to-Slack-Code)에 따르면 GitHub 조직 소유자가 앱을 설치하고 Slack 관리자가 연결을 승인해야 합니다. PR 댓글·승인·병합에는 개인 GitHub 계정과 해당 저장소 권한이 적용됩니다. 테스트 저장소에 먼저 붙여 필수 리뷰와 CI를 통과하기 전에는 Slack에서도 병합할 수 없는지 확인하는 편이 좋습니다.
