---
title: "Process Monitor 4.2의 CLI·에이전트 지원과 4.21의 드라이버 서명 수정"
slug: sysinternals-procmon-cli-agent-skills-driver-signature
date: 2026-12-11T07:30:00+09:00
draft: false
tags: ["Windows","Sysinternals","진단"]
summary: "Windows 파일·레지스트리·프로세스 관찰에 명령줄 버전과 에이전트 스킬 지원을 추가했다."
---

Microsoft Sysinternals는 12월 9일 Process Monitor 4.2에 명령줄 버전과 에이전트 스킬 지원을 추가했다고 발표했습니다. 이어 12월 10일 4.21에서 빠진 드라이버 서명을 수정했습니다. 같은 업데이트 묶음에 소개된 Sysmon 15.3의 Rust 재구현은 별개입니다. Process Monitor가 Rust로 바뀌었다는 발표는 아닙니다.

## 대화형 화면 없이도 추적을 다루는 이유

Process Monitor는 Windows의 파일 시스템, 레지스트리, 프로세스·스레드 활동을 시간순으로 관찰하는 도구입니다. 예를 들어 사내 앱이 부팅 직후 구성 파일을 어디에서 읽다가 멈추는지 알아보는 작업에 쓸 수 있습니다. 기존에도 콘솔에서 GUI 실행 파일에 옵션을 전달하는 방법이 문서화돼 있었으므로, 4.2의 차이는 콘솔에서 쓸 수 있었다는 사실 자체가 아니라 별도 명령줄 버전과 스킬 지원이 들어갔다는 점입니다.

## 운영 적용에서 확인할 부분

에이전트에 전체 이벤트를 전달하는 것보다, 권한이 있는 테스트 환경에서 대상 프로세스와 수집 시간대를 먼저 좁히는 것이 좋습니다. 경로, 사용자 이름, 명령줄 인자처럼 내부 정보가 포함될 수 있으므로 공유 전에 추적 내용을 확인해야 합니다. 4.2에서 드라이버 서명 문제가 의심된다면 서명 검증을 끄는 대신 공식 수정 버전을 확인하는 편이 안전합니다.

[Sysinternals 4.2 발표](https://techcommunity.microsoft.com/blog/sysinternals-blog/process-monitor-v4-2-sysmon-v15-3-process-explorer-process-explorer-for-macos-an/4580802) · [4.21 서명 수정 안내](https://techcommunity.microsoft.com/blog/sysinternals-blog/process-monitor-v4-21/4581107)
