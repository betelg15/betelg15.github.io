---
title: "GitHub 이슈 산출물 정식 출시: 에이전트가 만든 계획과 HTML 목업을 이슈에 붙인다"
slug: "github-issue-artifacts-ga-html-plans-cli"
date: 2026-12-11T06:40:00+09:00
draft: false
tags: ["GitHub","Copilot","AI 에이전트","개발 도구"]
summary: "이슈에 문서와 링크, HTML을 보관하고 변경 이력을 남긴다. 전체 화면과 Copilot 앱 내 편집이 추가됐다."
---

GitHub는 12월 10일 이슈 산출물(issue artifacts)의 정식 출시를 발표했습니다. 10월 공개 프리뷰에서 한 단계 나아간 것으로, 에이전트가 만든 구현 계획이나 조사 내용을 이슈 대화와 따로 찾아다니지 않도록 같은 이슈에 보관합니다.

## 무엇을 같이 볼 수 있나

Markdown 문서, 구현 계획, 링크, 단일 HTML 문서를 붙일 수 있습니다. HTML로 화면 목업이나 흐름도를 만들었다면 전체 화면으로 열거나 GitHub Copilot 앱에서 만들고 편집할 수 있습니다. 이슈를 다루는 Copilot 앱 세션에서 생성한 산출물은 이슈에 자동 첨부됩니다. 다른 도구는 GitHub CLI의 issue artifact 명령으로 생성·조회할 수 있습니다. Slack 앱으로 스레드를 이슈로 만들 때 대화가 함께 첨부되는 흐름도 발표됐지만 Teams 지원은 예정입니다.

산출물을 편집하면 버전 이력이 남고, 삭제하면 이력도 함께 사라집니다. HTML은 이슈에 붙였다고 해서 신뢰할 수 있는 파일이 되는 것은 아닙니다. GitHub 문서는 소스를 먼저 열고, 미리보기에서 사용자 제공 코드가 실행된다고 설명합니다. 공개 이슈에 내부 조사 내용이나 민감한 데이터를 첨부하지 않도록 검토가 필요합니다.

정식 출시 공지는 GitHub.com의 Free·Team·Enterprise Cloud를 대상으로 합니다. Enterprise Server는 3.25, 데이터 소재지 지정 Enterprise Cloud는 2027년 초 지원 예정입니다.

- [GitHub 정식 출시 공지](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/)
- [산출물 관리 및 미리보기 문서](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/using-artifacts-with-issues)
