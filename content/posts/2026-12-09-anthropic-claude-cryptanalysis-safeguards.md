---
title: "Anthropic, Claude 3개 모델에 암호 분석 안전장치 확대"
date: 2026-12-09T08:01:37+09:00
slug: anthropic-claude-cryptanalysis-safeguards
tags: ["Anthropic","Claude","AI 안전"]
draft: false
---

Anthropic이 12월 8일 Claude의 이용 정책을 개정하고 Opus 5.5, Fable 5.2, Mythos 5.2에 암호 분석 관련 안전장치를 확대했습니다. 널리 쓰이는 암호 체계를 무력화하는 새로운 방법을 개발하거나 개선하는 용도가 제한 대상입니다. 모든 암호화 관련 코딩이나 보안 유지보수가 금지된 것은 아닙니다.

## 일반 개발에서 달라지는 점

Anthropic은 앱에 암호화를 적용하거나 낡은 구성을 최신 보안 권고에 맞춰 교체하는 작업은 제한하려는 대상이 아니라고 설명했습니다. 다만 정상적인 수학 연구나 암호 설계에도 오탐이 생길 수 있다고 밝혔습니다. 같은 안전장치는 별도 보안 프로그램 참여 고객에게도 적용됩니다.

회사는 Opus 세션의 0.006% 미만이 영향을 받을 것으로 **예상**했습니다. 전 모델에 대한 측정 결과도, 오탐률도 아닙니다. 정당한 유지보수 요청이 차단되면 해당 작업의 방어적 목적을 팀 내 보안 문서에 남기고, 공식 지원이나 기존 검토 절차를 이용하는 편이 좋습니다.

[Anthropic 공식 변경 내역](https://claude.com/changelog/cyber-safeguards-cryptanalysis)
