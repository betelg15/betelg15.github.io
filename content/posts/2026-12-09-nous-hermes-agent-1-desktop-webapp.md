---
title: "Nous Hermes Agent 1.0 정식 출시, 데스크톱·웹 작업공간 개편"
date: 2026-12-09T05:31:46+09:00
slug: nous-hermes-agent-1-desktop-webapp
tags: ["Nous Research", "Hermes Agent", "AI 에이전트"]
draft: false
---

Nous Research가 [Hermes Agent 1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)을 공개했다. 베타에서 정식 버전으로 넘어가면서 Desktop과 Webapp의 작업공간을 개편했다. 이번 업데이트의 초점은 새 모델이 아니라, 여러 기기와 프로젝트에 걸친 에이전트 세션과 예약 작업을 한곳에서 관리하는 데 있다.

### 작업공간과 예약 실행 결과

새 화면이 기본으로 열리고, 사이드바에서 기기·에이전트·프로젝트별로 채팅을 찾을 수 있다. 에이전트별 개요와 기록을 살펴보거나 화면을 나눠 볼 수 있으며, 기존 화면으로 되돌려도 채팅과 설정은 유지된다고 릴리스 노트는 안내한다.

Desktop이나 웹 채팅에서 만든 예약 작업은 실행 결과를 받은편지함에서 확인할 수 있다. 완료된 결과에 답장을 달면 일반 채팅으로 이어진다. 정기 보고를 운영한다면 결과를 찾으려고 원래 대화를 뒤질 필요가 줄어드는 변화다.

### 로컬·원격 연결의 차이

Nous 계정에 로그인하면 해당 계정의 Hermes Cloud 기기가 Desktop과 Webapp의 기기 목록에 표시된다. Webapp에서도 저장된 연결을 쓸 수 있고, SSH로 연결하는 Desktop은 원격 호스트에서 이미 실행 중인 게이트웨이에 붙을 수 있다. 단, 기기 목록에 표시되는 것과 기기가 실제로 작업을 실행할 수 있는 것은 다르다. 공식 문서는 백그라운드 상태 확인으로 잠든 클라우드 기기를 깨우지는 않는다고 명시했다.

그룹 채팅은 앱 화면이 아니라 게이트웨이에서 실행되므로 Desktop을 닫은 뒤에도 이어질 수 있다. 이것이 호스트가 꺼져도 실행된다는 뜻은 아니다. 예약 작업의 실행 위치와 가동 상태는 따로 확인할 필요가 있다.

출처: [Nous Research 릴리스 노트](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) · [공식 X 발표](https://x.com/NousResearch/status/2130395444509323555)
