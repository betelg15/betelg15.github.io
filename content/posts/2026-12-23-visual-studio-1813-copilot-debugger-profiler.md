---
title: "Visual Studio 18.13: Copilot이 실제 앱 동작과 성능 측정으로 디버깅을 지원"
date: "2026-12-23 02:10:01 +0900"
slug: "2026-12-23-visual-studio-1813-copilot-debugger-profiler"
summary: "12월 업데이트는 실행 중인 UI의 재현·검증과 프로파일러 측정 기능을 소개합니다. 12월 16일 패치에서는 채팅 메모리 증가 문제도 수정했습니다."
tags: [Visual Studio, GitHub Copilot, Debugging]
---

## 무엇이 달라졌나

Microsoft의 Visual Studio 2026 18.13 업데이트는 Copilot의 코드 분석을 실제 실행 환경과 연결하는 기능을 확장합니다. 12월 16일 공개된 18.13.2는 별도의 패치 릴리스이며, Copilot 채팅의 메모리 사용량이 계속 증가하는 문제 등을 수정했다고 공지했습니다.

## 실행 상태를 검토하는 두 기능

- Debugger Agent는 작동 중인 테스트 앱의 화면과 UI 구조를 확인하고 사용자의 조작을 재현할 수 있도록 설계됐습니다. 공식 설명은 Windows 데스크톱 앱과 웹 앱에서 사용하는 UI 접근 방식이 다르다고 밝힙니다.
- 내장 Profiler는 대표적인 작업 부하에서 실제 측정 정보를 수집하고 병목 개선 후보를 정리합니다. Microsoft는 이 탐색 단계가 운영 코드 자체를 수정하지 않는다고 설명합니다.

## 왜 중요한가

사용자에게 보이는 화면의 문제와 코드 내부의 오류는 항상 일대일로 대응하지 않습니다. 예를 들어 목록 화면을 열 때 느려지는 UI 문제라면 추측에 의존한 코드 변경보다 문제의 재현과 측정 자료가 먼저 필요합니다. 수정 전후에 같은 테스트를 비교하고, 결과가 의도한 기능을 보존하는지 확인해야 합니다.

이 기능은 개발 중인 앱에서 허용된 범위의 검증을 도울 수 있지만, 운영 환경이나 실제 고객 데이터에 대한 권한을 자동 부여하는 기능은 아닙니다. 특히 테스트 데이터와 스테이징 환경을 사용하고 변경 및 배포에는 별도의 검토를 유지하는 것이 중요합니다.

공식 릴리스 설명의 내용을 정리한 것이며 생산성 향상률, 모든 UI 지원 여부 또는 오류 해결 성능을 독립적으로 측정한 것은 아닙니다.

## 출처

- [Visual Studio 2026 릴리스 노트](https://learn.microsoft.com/en-us/visualstudio/releases/2026/release-notes?view=vs-2026)
- [Microsoft의 Copilot 전문 에이전트 설명](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-specialized-agents?view=visualstudio)
