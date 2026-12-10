---
title: "Vercel Sandbox의 screen-relay: 에이전트가 보는 데스크톱을 함께 확인한다"
slug: "vercel-sandbox-screen-relay-desktop-handoff"
date: 2026-12-11T05:10:00+09:00
draft: false
tags: ["Vercel","AI 에이전트","샌드박스"]
summary: "브라우저 뷰어와 채팅 안의 데스크톱 제어, 링크와 세션 수명 주의점을 정리합니다."
---

[Vercel의 12월 7일 공개 기능](https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser-or-chat-client)은 원격 Linux 샌드박스에 뜬 브라우저나 Blender 화면을 사람과 에이전트가 함께 확인할 수 있게 합니다. DOM 응답만으로 결과를 판단하기 어려운 화면 배치나 3D 렌더 검수에 특히 유용한 구조입니다.

## 브라우저와 채팅 경로가 다릅니다

[공식 가이드](https://vercel.com/docs/sandbox/examples/desktop-streaming)의 브라우저 경로는 Sandbox CLI 4.12.0 이상과 screen-relay용 이미지를 사용합니다. 입력은 한 번에 한 쪽만 제어하고, 뷰어에서 제어권을 놓거나 가져올 수 있습니다. 채팅 안의 뷰어를 쓰려면 Vercel MCP에 팀 접근을 연결하고 클라이언트가 MCP Apps를 지원해야 합니다.

## 링크를 공유하면 화면 제어도 공유됩니다

브라우저 뷰어 링크에는 접근 토큰이 들어 있어 볼 수 있는 사람과 제어할 수 있는 사람이 같을 수 있습니다. 공유 채팅·로그·이슈에 붙이지 않는 편이 좋습니다. 공식 설명상 채팅 데스크톱을 일시 정지하면 파일이 남지만 닫으면 데스크톱과 파일이 삭제됩니다. 실행 요금도 있으므로, 테스트가 끝나기 전에 필요한 결과를 보존하고 세션을 종료하세요.
