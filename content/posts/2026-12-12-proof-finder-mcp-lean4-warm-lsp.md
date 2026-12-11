---
title: "Proof Finder MCP, Lean 4 검증을 Codex·Claude Code로 확장"
date: 2026-12-12T00:00:00+09:00
tags: ["Lean","MCP"]
summary: "Nous Research 도구를 별도 MCP 서버로 옮긴 MIT 프로젝트입니다. 제작자는 99개 증명에서 재시작 비용을 줄인 측정치를 공개했습니다."
draft: false
---

## 무엇이 공개됐나

Rohan Arun이 12월 11일 Nous Research의 Proof Finder를 일반 MCP 클라이언트에 연결할 수 있도록 이식한 프로젝트를 공개했습니다. Nous의 Hermes 플러그인과 달리 별도 서버로 동작하며 README는 Antigravity, Claude Code, Codex를 연결 대상으로 명시합니다. 코드는 MIT입니다.

프로젝트는 Lean 언어 서버를 유지해 같은 프로젝트에서 파일과 증명 목표를 다시 확인할 때 초기화 비용을 줄입니다. 별도 검증 단계는 원래 명제 파일이 바뀌지 않았는지 확인하고, 증명에서 허용하지 않는 공리 사용을 걸러냅니다. 실제 컴파일과 증명 검증에는 Lean 4와 Lake 등이 필요합니다.

## 벤치마크 해석

제작자는 AutoPrize의 99개 Lean 4 증명을 대상으로 전체 파일 검사 40ms 대 210ms, 증분 전술 검사 5.9ms 및 비교 실행 방식별 37~92배를 보고했습니다. 작성자가 공개한 표본과 환경의 검사 시간이지, 새 정리를 증명할 확률이나 에이전트 전체 작업 시간이 그만큼 개선된다는 뜻은 아닙니다. 실제 프로젝트에서는 차가운 시작과 언어 서버를 재사용하는 검사 시간을 분리해서 보아야 합니다.

- [Proof Finder MCP 저장소](https://github.com/rohanarun/proof-finder-mcp)
- [제작자의 측정 발표](https://x.com/RohanArun/status/2131353044038103256)
