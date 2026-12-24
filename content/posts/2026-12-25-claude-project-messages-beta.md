---
title: "Claude 프로젝트 간 메시지 베타: 작업 전달과 승인 경계"
summary: "Anthropic이 12월 22일 개인 Pro·Max·Ultra의 새 Projects 사이 메시지 기능을 공개했다. 첫 전송은 승인이 필요하며 특정 프로젝트 쌍에 지속 허용을 설정할 수도 있다."
date: "2026-12-25 02:30:00 +0900"
slug: 2026-12-25-claude-project-messages-beta
tags: [Claude, AI Agent, Developer Tools, Project Management]
---

Anthropic은 2026년 12월 22일 [프로젝트 간 메시지 기능](https://claude.com/changelog/projects-can-message-each-other)을 베타로 공개했다. 새 Projects 기능을 사용하는 개인 Pro, Max, Ultra 요금제 대상이다. 여러 프로젝트를 하나로 합치는 것이 아니라, 나뉘어 있는 업무 맥락 사이에서 필요한 사항을 전달하는 기능이다.

## 어떤 변화인가

프로젝트에서 진행 중인 일을 다른 프로젝트에 질문하거나 의사결정을 전달하고, 관련 작업을 넘길 수 있다. 수신 프로젝트에서 응답하면 발신 프로젝트 대화에서 확인할 수 있다. 예를 들어 API 설계가 바뀌었을 때 문서 프로젝트로 변경 내용을 전달하고, 그곳에서 필요한 문서 수정 사항을 확인하는 식이다.

## 권한은 어떻게 처리되나

공식 문서에 따르면 두 프로젝트 사이 첫 메시지를 보내기 전에 메시지가 표시되고 승인을 받는다. 한 번만 허용하면 해당 메시지만 전달한다. 지속 허용을 선택하면 해당 프로젝트 쌍이 이후에도 메시지를 교환할 수 있다. 거부하면 전송되지 않는다. 프로젝트 설정에서 메시지 기능을 끄면 해당 프로젝트의 지속 허용 설정도 해제된다.

## 활용과 한계

공통 결정과 변경 이력을 업무별 에이전트에 별도로 복사하는 수고를 줄일 가능성이 있다. 다만 메시지를 교환한다고 프로젝트의 모든 파일, 저장소, 전체 기억이나 실행 권한을 자동으로 공유한다는 뜻은 아니다. 프로젝트별 데이터 경계를 유지하고 필요한 변경사항만 전달하는 것이 좋다. 고객 데이터, 인증 비밀과 내부 문서는 전달 전에 범위와 필요성을 확인해야 한다.

Projects 자체는 순차 배포 중이며 메시지 기능은 별도의 개인 요금제 베타다. 기존 프로젝트와 새 프로젝트의 구분도 필요하다. 공식 문서 기준으로 Projects는 웹·데스크톱·모바일에서 제공되며 터미널 CLI나 IDE 확장 내에서 직접 사용하는 동일 기능이라고 볼 수 없다. 모든 계정에 이미 활성화됐다는 의미도 아니다. 실제 사용량이나 메시지 지연, 실패율은 독립적으로 측정하지 않았다.

## 출처

- [Anthropic 공식 변경 내역, 2026-12-22](https://claude.com/changelog/projects-can-message-each-other)
- [Claude Code Docs: Projects](https://code.claude.com/docs/en/claude-projects#message-another-project)
- [Claude Help Center: Projects](https://support.claude.com/en/articles/9517075-what-are-projects)
