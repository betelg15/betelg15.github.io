---
title: "OpenMBEE의 OpenSysML 개발 사례: Devin 병렬 작업과 사람이 정한 검증 기준"
date: 2026-12-09T13:32:41+09:00
slug: devin-openmbee-opensysml-case-study
tags: ["Devin","OpenMBEE","SysML"]
draft: false
---

[Cognition의 사례 보고서](https://devin.ai/blog/opensysml)는 OpenMBEE 팀이 코딩 에이전트 Devin을 활용해 [OpenSysML](https://github.com/Open-MBEE/OpenSysML) 런타임을 10주 만에 구축했다고 설명합니다. OpenSysML은 시스템의 구조와 동작을 표현하는 SysML v2 모델을 실행할 수 있는 오픈소스 도구입니다. 에이전트가 우주선을 설계했다는 이야기가 아니라, 엔지니어가 모델을 실행하고 검증하는 소프트웨어를 만든 사례입니다.

## 병렬 구현보다 중요한 검증 기준

사례 보고서에 따르면 사람은 아키텍처 선택과 사양 해석, 적합성 결과 리뷰를 맡았습니다. 에이전트에는 구현과 테스트를 병렬로 나눠 맡겼습니다. 검증 기준에는 표준 문서, 참조 구현, 기존 예제 모델 100개가 포함됐고, 결과가 나빠졌을 때 예제의 기대값을 바꿔 통과시키지 않는 규칙을 뒀습니다.

Cognition이 제시한 80.8%는 11월 1일까지의 **커밋 수** 중 Devin이 작성한 비율입니다. 코드 줄 수나 사람의 기여도, 전체 비용 절감률을 뜻하지 않습니다. 10주도 이 프로젝트에 대한 공급사 보고입니다. 다른 팀에 적용할 만한 교훈은 그 숫자 자체보다, 에이전트를 늘리기 전에 사양과 독립적인 합격 기준을 먼저 정해 둔 점입니다.
