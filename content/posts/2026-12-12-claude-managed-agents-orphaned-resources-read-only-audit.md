---
title: "Claude Managed Agents 미사용 리소스를 찾는 커뮤니티 감사 도구 공개"
date: 2026-12-12T04:10:00+09:00
tags: ["Claude Managed Agents","운영","읽기 전용 감사"]
summary: "사용하지 않는 세션·파일 등의 후보를 읽기 전용 호출로 모으고, 의존성과 근거를 Markdown 보고서로 정리한다."
draft: false
---

Claude Code Templates 프로젝트가 Claude Managed Agents 계정에 남은 리소스를 조사하는 커뮤니티 스킬을 추가했다. 테스트용 에이전트와 실행 환경, 업로드 파일이 남아 있는지 목록으로 확인하고 현재 배포와 연결돼 있는지도 대조한다. Anthropic이 직접 제공하는 기능은 아니다.

## 감사와 정리를 분리

공개 문서에 따르면 인벤토리를 만드는 스크립트는 목록만 읽으며 리소스를 보관 처리하거나 삭제하지 않는다. 예를 들어 30일 동안 갱신되지 않은 세션을 후보로 잡되 예상 의존성과 정리 제안을 따로 보여 준다. 기본 동작에서는 프로젝트 범위가 명시되지 않으면 정리 제안을 만들지 않는다. 실제 정리는 계정 소유자가 정확한 대상과 영향을 확인하고 별도로 승인해야 한다.

운영에서는 보고서의 ‘미사용’ 표시를 곧바로 삭제 근거로 쓰지 않는 편이 좋다. 외부 배치나 휴면 프로젝트가 해당 리소스를 참조하는지 확인하고, 우선 리소스 등록 기준과 검토 주기를 정하는 데 활용할 수 있다. 계정 키가 필요한 커뮤니티 코드이므로 실제 조직에 연결하기 전 코드와 권한 범위를 검토해야 한다.

- [공개 스킬 문서와 소스](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/development/cma-orphaned-resources)
- [프로젝트 추가 변경 내역](https://github.com/davila7/claude-code-templates/pull/2035)
