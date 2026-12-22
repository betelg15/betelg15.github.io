---
title: "HPE Zerto 10.10: AI 에이전트 오류 이후 복구 시점 식별"
summary: "HPE가 12월 소개한 Zerto 10.10은 보호 대상 VM의 복구 기록과 에이전트 작업을 연결한다. 작업 중지와 데이터 복구는 서로 다른 안전장치다."
date: "2026-12-23 05:20:00 +0900"
slug: 2026-12-23-hpe-zerto-10-10-agent-action-recovery
tags: [AI Agent, Data Protection, Disaster Recovery, HPE]
---

## 어떤 문제를 해결하나

HPE는 12월 1일 AI 에이전트 운영 보호를 위한 Zerto 연동을 발표했다. 12월 17일 공개한 후속 설명과 데모에서는 에이전트가 의도와 다른 변경을 했을 때 작업 중지만으로는 이미 변경된 데이터가 돌아오지 않는다는 점을 강조한다.

## 복구 기록과 AI 작업 연결

Zerto 10.10의 보호 대상 가상 머신에서는 연속적인 데이터 보호 기록에 관련 에이전트 활동을 표시할 수 있다. 운영팀은 해당 기록을 참조해 변경 전 복구 지점을 판단한다. HPE는 수초 간격의 복구 지점과 최대 30일의 저널 이력을 설명한다. 실제 설정 및 보호 범위에 따라 달라지는 자료다.

일반 Zerto 복구 기능은 에이전트 연동 없이도 사용할 수 있다. 추가 연동은 사고 시 관련 변경을 빠르게 식별하는 데 초점이 있다. 이는 AI의 오류를 예방하거나 자동으로 모든 피해를 해결한다는 뜻이 아니다.

## 운영 관점에서 중요한 경계

- 복구 대상은 사전에 보호하도록 구성한 자원이다. 외부 서비스에서 이미 실행된 거래나 발송 등까지 되돌릴 수 있다는 근거는 없다.
- 복구 시점 이후 정상적인 변경도 영향을 받을 수 있어 승인된 운영자가 범위를 확인하고 별도 검증해야 한다.
- 수초 단위 복구 지점은 데이터 유실 범위에 관한 설명이지, 서비스 중단 시간이 수초라는 보장은 아니다. 실제 복구 시간과 데이터 손실은 환경별 검증이 필요하다.

사고 대응 능력은 최소 권한, 승인, 감사 기록, 독립 백업과 함께 운용해야 한다. 복구 솔루션이 있다고 해서 에이전트에 더 넓은 권한을 부여할 필요는 없다.

## 출처

- [HPE 공식 12월 1일 발표](https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-advances-agentic-ai-with-nvidia-to-give-enterprises-control-over-ai-agents-data-and-token-costs.html)
- [HPE 12월 후속 복구 설명](https://community.hpe.com/t5/around-the-storage-block/do-you-have-an-ai-rewind-button-hpe-zerto-software-makes-it/ba-p/7275141)
- [HPE Zerto 10.10 기능 설명](https://community.hpe.com/t5/around-the-storage-block/stay-operational-through-change-and-disruption-with-hpe-zerto/ba-p/7275504)
