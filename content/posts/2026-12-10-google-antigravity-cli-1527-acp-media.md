---
title: "Antigravity CLI 1.5.27, ACP에서 오디오·동영상·PDF 입력 지원"
date: 2026-12-10T11:10:16+09:00
slug: google-antigravity-cli-1527-acp-media
tags: ["Google","Antigravity","ACP"]
draft: false
---

Google이 12월 9일 [Antigravity CLI 1.5.27](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.27)을 공개했다. 가장 실질적인 변화는 편집기 등이 CLI 에이전트와 통신할 때 쓰는 ACP(Agent Client Protocol)에서 오디오·동영상·PDF를 프롬프트에 첨부할 수 있게 된 점이다. 데스크톱 앱 전체의 변경이 아니라 `agy acp`에 해당한다.

## 편집기 통합에서 바뀌는 점

릴리스 노트에 따르면 클라이언트는 연결 초기화 때 오디오 입력 지원 여부를 확인할 수 있다. 프롬프트에는 오디오 블록이나 오디오·동영상·PDF 리소스를 첨부할 수 있으며, 형식이 잘못됐거나 너무 큰 미디어는 요청 단계에서 거부된다. 편집기에서 첨부 버튼을 제공하려면 해당 클라이언트도 이 입력을 전달하도록 지원해야 한다. CLI만 업데이트한다고 모든 편집기에서 같은 기능이 생기는 것은 아니다.

이 버전은 대화 전환 시 중복 조회를 줄이고, 큰 변경 파일에서 `/diff` 스크롤을 개선했다. Remote Control 브라우저 화면은 큰 도구 출력을 표시할 때 64KiB로 제한하지만, 전체 터미널 출력과 저장된 대화 기록은 그대로 유지한다고 Google은 설명했다.
