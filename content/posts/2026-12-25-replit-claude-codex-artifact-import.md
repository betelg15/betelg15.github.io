---
title: "Replit Desktop, Claude Code·Codex 작업 맥락과 Artifacts 가져오기"
summary: "Replit이 기존 코딩 도구의 프로젝트 폴더, 스킬, 원격 MCP 및 대화 이력을 이어서 활용하는 기능을 소개했다. Artifacts는 파일을 새 프로젝트로 재구성한다."
date: "2026-12-25 03:50:00 +0900"
slug: "2026-12-25-replit-claude-codex-artifact-import"
tags: [Replit, Claude, Codex, AI개발도구]
---

## 12월 23~24일 발표

Replit은 12월 23일 데스크톱 앱에서 Claude Code와 Codex의 기존 작업 맥락을 가져올 수 있다고 발표했고, 24일에는 Claude Artifacts 가져오기도 안내했다. 공식 문서를 확인하면 두 기능은 구분된다. 로컬 도구를 검색하는 기능은 지원되는 데스크톱 앱과 계정별 기능 접근이 필요하고, 내보낸 Artifacts 파일을 가져오는 기능은 웹에서도 이용할 수 있다.

## 무엇을 가져올 수 있나

- 기존 프로젝트 폴더는 Agent가 읽기 전용으로 참고할 수 있다.
- 스킬은 Replit의 스킬 라이브러리에 추가된다.
- 원격 MCP 서버는 통합 기능으로 가져올 수 있다. 워크스페이스마다 지원 여부가 다르다.
- 대화는 이전 이력을 맥락으로 활용하며, 문서상 기존 항목을 덮어쓰지 않는다.

Artifacts의 경우 문서나 프레젠테이션, 스프레드시트, 디자인, 애니메이션, 웹 앱용 파일을 새 Replit 작업으로 재구성할 수 있다. 예를 들어 PDF는 선택한 대상에 따라 문서나 슬라이드, 디자인이 될 수 있다. 공식 설명은 파일 기반 재구성이지 원본 앱의 모든 기능과 결과를 그대로 복제한다는 보장은 아니다.

## 개발자 관점의 의미

AI 개발 도구를 바꿀 때 소스만 옮기면 프로젝트 규칙과 이전 의사결정이 사라질 수 있다. 이번 기능은 그러한 작업 맥락의 이전 비용을 낮추려는 접근이다. 다만 대화에 업무상 비공개 정보가 있을 수 있고 자동 가림 처리가 모든 민감정보를 찾아내지는 못한다고 Replit도 경고한다. 가져오기 전에 데이터 범위와 워크스페이스의 파일 정책을 확인하고, 재구성된 산출물의 동작과 형식을 검증할 필요가 있다. 실제 계정에서 기능이나 비용을 테스트하지는 않았다.

## 공식 출처

- [Replit 공식 X 발표, 12월 24일](https://x.com/Replit/status/2135827793313476991)
- [Replit 공식 문서: Import from Claude and Codex](https://docs.replit.com/features/platforms/desktop-import)
- [Replit 공식 문서: Import from a provider](https://docs.replit.com/build/import-from-providers)
