---
title: "Solo kagent Agent Builder: 캔버스에서 에이전트와 일정을 함께 만든다"
slug: solo-kagent-agent-builder-canvas-kubernetes-resources
date: 2026-12-11T07:20:00+09:00
draft: false
tags: ["Kubernetes","kagent","AI 에이전트"]
summary: "기업판 2026.12.0에 에이전트 캔버스가 추가됐다. 기존 리소스 수정이 아닌 신규 구성 생성용이다."
---

Solo Enterprise for kagent 2026.12.0(12월 8일 공개)에 Agent Builder가 추가됐습니다. 모델, 실행 환경, 도구와 일정을 화면에서 연결하고 게시하면 Kubernetes 리소스가 생성됩니다. 기업판의 날짜형 버전과 오픈소스 kagent 버전은 별개입니다. 이 배포판은 업스트림 1.1.0-alpha1에 추가 변경을 얹었습니다.

## 캔버스에서 만든 것이 무엇으로 저장되나

`AgentTemplate`에는 모델·프롬프트·도구처럼 에이전트가 무엇을 할지 담깁니다. `Harness`는 어떤 이미지와 실행 환경에서 동작할지 정하고, `Agent`는 두 자원을 연결합니다. 게시 시 템플릿과 에이전트, 설정한 일정이 함께 만들어지며 새 Harness를 선택한 경우 그 리소스도 생성됩니다. 대상 네임스페이스에 이용할 모델을 가리키는 `ModelConfig`가 먼저 있어야 합니다.

내장 도우미로 자연어 요청을 캔버스로 바꿀 수 있지만, Agent Builder는 이미 존재하는 리소스를 편집하지 않습니다. 게시한 에이전트는 Agents 화면의 편집 폼에서 바꿔야 합니다. 운영팀이라면 처음 게시할 때 선택한 네임스페이스, 도구 권한, 일정이 예상과 맞는지 확인하고, 출시 이후의 변경은 기존 배포 검토 절차에 포함하는 편이 좋습니다.

[기업판 2026.12.0 변경 내역](https://docs.solo.io/kagent/latest/reference/changelog/kagent-ent/) · [Agent Builder 문서](https://docs.solo.io/kagent/latest/ui/agent-builder/)
