---
title: "Fujitsu OneComp 1.5, 긴 도구 출력을 SQLite에 두고 필요한 줄만 복원"
date: 2026-12-11T21:50:00+09:00
tags: ["AI 에이전트","컨텍스트","SQLite"]
summary: "ARC는 요약만 남기는 대신 원문을 다시 조회할 수 있는 참조를 이력에 둡니다."
draft: false
---

Fujitsu Research가 12월 10일 OneComp v1.5.0을 공개했습니다. 이번 버전의 Addressable Recall Compaction(ARC)은 긴 도구 출력을 대화 이력에서 압축 참조로 바꾸고, 원문은 SQLite에 남기는 방식입니다. 에이전트가 검색해 필요한 줄만 다시 불러올 수 있습니다.

이력에 전체 로그를 매번 붙이면 입력이 커지고, 요약으로만 바꾸면 오류를 판단할 근거가 사라질 수 있습니다. ARC가 줄이는 것은 현재 대화에 계속 포함되는 텍스트입니다. 예컨대 테스트 로그를 저장해 두고 실패 구간을 다시 조회할 수 있지만, 어느 구간을 찾아야 하는지까지 자동으로 보장하지는 않습니다.

릴리스는 Claude Code·Codex 훅과 OpenCode·Claude Agent SDK·OpenHands 및 MCP 클라이언트 지원 경로를 설명합니다. 이는 모든 에이전트에 바로 적용되거나 VRAM 사용량이 일정 비율 줄어든다는 뜻이 아닙니다. 도구 원문에 고객 정보나 키가 들어갈 수 있다면, 붙이기 전에 SQLite 데이터의 접근 권한과 보존 기간부터 정하는 편이 좋습니다.

출처: [v1.5.0 릴리스](https://github.com/FujitsuResearch/OneCompression/releases/tag/v1.5.0) · [ARC 사용 문서](https://github.com/FujitsuResearch/OneCompression/blob/v1.5.0/docs/user-guide/arc-compaction.md)
