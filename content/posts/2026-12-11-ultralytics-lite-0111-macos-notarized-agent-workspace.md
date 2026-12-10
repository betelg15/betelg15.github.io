---
title: "Ultralytics Lite 0.1.11: macOS 서명·공증을 적용한 로컬 에이전트 작업 공간"
slug: "ultralytics-lite-0111-macos-notarized-agent-workspace"
date: 2026-12-11T03:10:00+09:00
draft: false
tags: ["macOS","코딩 에이전트","Ultralytics"]
summary: "Apple Silicon용 DMG의 설치 경로를 정리했다. 앱의 로컬 실행과 연결된 에이전트의 데이터 처리는 별개다."
---

Ultralytics는 12월 10일 Lite 0.1.11의 Apple Silicon용 macOS 배포본에 개발자 서명과 Apple 공증을 적용했다고 밝혔다. 공식 페이지에서 해당 버전의 DMG와 설치 흐름을 확인할 수 있다. 새 모델이 아니라 Claude Code, Codex 등 여러 CLI의 세션과 파일·Git 작업을 한 화면에 모으는 데스크톱 앱이다.

## 로컬 앱이라는 말의 범위

Lite를 설치해도 연결할 제공자의 CLI 설치와 계정 연결은 별개다. 공식 페이지는 macOS 외에도 Windows와 Linux 빌드를 제공하지만 이번 공증 소식은 Apple Silicon용 DMG에 해당한다. Lite 자체의 로컬 실행이나 제작사가 밝힌 자체 텔레메트리 미수집은 각 CLI가 사용하는 모델 요청·원격 연동의 데이터 정책과 동일하지 않다.

팀에서 비교할 때는 설치 편의 외에 세션마다 저장소와 인증이 분리되는지, 쓰기 승인 요청이 어떤 화면에 나타나는지, 기록을 누가 읽을 수 있는지 같이 확인할 만하다. 공증은 배포물의 서명·검사 절차이며 연결된 모든 동작의 안전성을 보증하는 것은 아니다. Lite 소스의 공식 표기는 AGPL-3.0이다.

출처: [Ultralytics Lite 공식 페이지](https://www.ultralytics.com/lite) · [0.1.11 공지](https://x.com/ultralytics/status/2131067771903504878)
