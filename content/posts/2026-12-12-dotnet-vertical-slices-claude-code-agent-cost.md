---
title: "같은 .NET 기능을 두 구조로 구현했을 때 Claude Code 비용 비교"
date: 2026-12-12T00:30:00+09:00
tags: ["Software Architecture","Agent Benchmarks"]
summary: "회의실 예약 API 두 구현에서 50회 실행한 실험입니다. Vertical Slice의 집계 비용은 3.33달러, Clean Architecture는 3.70달러였습니다."
draft: false
---

## 무엇을 비교했나

Milan Jovanović가 동일한 회의실 예약 API를 Clean Architecture와 Vertical Slice Architecture로 구현한 뒤 Claude Code에 같은 기능 수정 5개를 맡긴 실험을 12월 11일 공개했습니다. 각각의 과제를 두 구현에서 다섯 번씩, 총 50회 실행했습니다. 모델은 Opus 5.5의 높은 추론 설정이었고, 공개 저장소의 숨김 테스트 기준으로 50회 모두 정답이었습니다.

저자가 과제별 결과를 합친 표에서 비용은 3.70달러 대 3.33달러로 Vertical Slice가 약 10% 낮았습니다. 수정한 파일 수는 52 대 28로 차이가 컸습니다. 반면 두 구현 모두 한 파일만 수정하는 작은 과제에서는 비용 차이가 거의 없었고, 한 보고서 과제에서는 Vertical Slice 쪽이 더 많은 턴을 사용했습니다.

## 설계에서 볼 점

특정 기능을 고칠 때 에이전트가 읽고 편집해야 하는 파일의 경계가 비용에 영향을 줄 수 있다는 사례입니다. 한 .NET 애플리케이션·모델·과제 집합의 비교이므로, 장기 유지보수성과 팀 경계까지 따지지 않고 아키텍처를 바꿀 근거로 쓰기는 어렵습니다.

- [두 구현, 비교 코드와 결과](https://github.com/m-jovanovic/ca-vs-vsa-agent-benchmark)
