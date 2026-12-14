---
title: "Marionette MCP 1.0: Flutter 테스트에서 권한 팝업과 파일 선택기까지 확인한다"
date: 2026-12-14 21:20:00 +0900
tags: ["Flutter", "MCP", "모바일 테스트", "AI 에이전트"]
summary: "Marionette MCP 1.0의 네이티브 테스트 기능과 Android·iOS Simulator 지원 범위 및 버전 전환 주의점을 살펴봅니다."
---

Flutter 앱에서 ‘사진 추가’ 버튼을 찾았다고 사진 추가 흐름이 끝난 것은 아닙니다. 운영체제의 권한 창이나 파일 선택기가 뜨는 순간, Flutter 위젯 트리만 보는 테스트는 다음 조작을 확인하기 어렵습니다. LeanCode가 12월 14일 X에서 소개한 **marionette_mcp 1.0.0**은 운영체제 화면을 검사하는 별도 경로를 추가했습니다. [개발사 공지](https://x.com/LeanCodePl/status/2132441446955249873) · [1.0.0 변경 이력](https://pub.dev/packages/marionette_mcp/changelog)

## Flutter 위젯 검사와 운영체제 화면 검사는 다르다

Flutter 경로는 디버그 앱의 위젯과 상태를 확인합니다. 새 네이티브 경로는 운영체제 권한 창, 파일 선택기, 공유 시트, WebView 안의 일부 컨트롤처럼 Flutter가 그리지 않는 화면을 다룹니다. Android는 **실기기 또는 에뮬레이터**에서 UIAutomator2를, iOS는 **시뮬레이터**에서 WebDriverAgent를 사용합니다. 네이티브 경로 호스트는 macOS 또는 Linux이고, iOS 시뮬레이터는 Xcode가 있는 macOS가 필요합니다. 실물 아이폰과 Windows 호스트의 네이티브 테스트까지 지원하는 것은 아닙니다. [운영체제별 공식 문서](https://marionette.leancode.co/docs/native/)

## 권한 창을 닫는 것보다 거부 뒤 복구를 확인한다

테스트용 앱의 사진 첨부를 예로 들면, 운영체제 권한 창에서 **거부했을 때 앱이 다시 선택할 방법을 알려주는지**, 테스트 파일을 고른 뒤 **Flutter 화면에 파일명이 표시되는지**를 각각 검사할 수 있습니다. 운영체제 UI가 열린 상태와 앱으로 돌아온 상태를 따로 기다리면, 화면 전환 중 우연히 통과한 결과를 줄일 수 있습니다. 실제 계정이나 개인 사진이 없는 환경에서 시작하고, 위젯만 검사할 때는 네이티브 도구를 끄는 옵션을 쓰는 편이 좋겠습니다. [네이티브 경로의 화면 범위와 로그](https://marionette.leancode.co/docs/native/)

기존 사용자는 1.0에서 삭제된 구버전 콜백부터 확인할 필요가 있습니다. 기본 marionette_flutter의 최소 Flutter 버전은 **3.27**이지만 선택형 Cupertino UI·Material UI 연동 패키지는 **3.44 이상**이 필요합니다. 출시 노트와 문서에서 지원 범위를 확인했으며, 실제 기기의 테스트 속도나 안정성을 독립적으로 측정한 것은 아닙니다. [변경 이력](https://pub.dev/packages/marionette_mcp/changelog)
