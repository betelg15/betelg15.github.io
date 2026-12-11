---
title: "Tanomu, 에이전트가 읽는 스킬 문서를 Mac에서 그래프로 점검"
date: 2026-12-11T14:00:00+09:00
draft: false
tags: ["agents", "macOS", "developer-tools"]
summary: "스킬과 링크는 일반 Markdown 파일로 남고, 변경은 검토하거나 되돌릴 수 있습니다."
---

Tanomu는 기존 저장소의 에이전트 스킬과 작업 노트를 읽어 관계를 그래프로 보여주는 맥 앱입니다. 새로 필요한 문서나 연결을 제안하고, 고립된 문서나 중복을 찾습니다. 결과는 별도 포맷이 아니라 일반 Markdown으로 남아서 Tanomu를 끈 뒤에도 Claude Code, Obsidian, Git에서 읽을 수 있습니다.

팀에서 써볼 만한 출발점은 배포 체크리스트처럼 관련 노트가 여러 파일에 흩어진 경우입니다. 에이전트가 만든 설명이나 링크는 자동으로 올바른 운영 절차가 되는 게 아니므로, 파일 변경을 검토하고 기존 저장소 규칙과 맞는지 확인해야 합니다. 공개 데모에는 수정 내용을 되돌리는 흐름이 나옵니다.

공식 저장소는 macOS 14 이상, Apple Silicon과 Intel을 명시합니다. 배포 앱은 프로젝트 자체 인증서로 서명돼 Apple Developer ID 서명과는 다르고, 소스 라이선스는 PolyForm Noncommercial 1.0.0입니다. 무료 다운로드가 상업적 사용 허용을 뜻하지는 않습니다.

- [Tanomu 공식 페이지](https://www.cucos.zip/tanomu/)
- [저장소 및 라이선스](https://github.com/skiezest/tanomu)
