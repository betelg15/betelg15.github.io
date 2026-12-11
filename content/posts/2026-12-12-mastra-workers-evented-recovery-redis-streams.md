---
title: "Mastra Workers 베타, 워크플로 단계를 서버와 분리해 장애 뒤 재실행"
date: 2026-12-12T02:30:00+09:00
tags: ["Mastra","AI Agent","TypeScript","워크플로"]
summary: "Redis Streams 등 분산 PubSub에서 작업을 다시 받을 수 있습니다. 중복 실행과 놓친 예약은 별도로 처리해야 합니다."
draft: false
---

Mastra가 12월 11일 Workers 베타를 발표했습니다. 에이전트의 오래 걸리는 도구 호출은 백그라운드 작업 워커에 맡기고, 워크플로 단계는 오케스트레이션 워커가 PubSub 이벤트로 받아 실행합니다. 스케줄러 워커는 크론으로 에이전트나 워크플로를 시작합니다. 이 구성을 쓰면 웹 서버와 처리 워커의 확장 단위를 분리할 수 있습니다.

기본 인프로세스 PubSub는 로컬 개발에 쓸 수 있지만 장애 복구를 보장하지 않습니다. 공식 분산 예시는 Redis Streams, PostgreSQL 영속 저장소, Redis 캐시를 조합합니다. Valkey Streams와 Google Cloud Pub/Sub도 분산 옵션으로 안내합니다.

## 운영에서 주의할 점

이벤트는 최소 한 번 전달됩니다. 워커가 중간에 내려가면 같은 단계가 재실행될 수 있으므로 결제·외부 알림처럼 부작용이 있는 작업에는 주문 ID 등으로 중복 처리를 막아야 합니다. 공식 발표 시점에는 재시도 소진 이벤트를 보관하는 별도 큐가 없고, 스케줄러가 꺼져 있던 동안 놓친 실행도 자동으로 재생되지 않습니다. 베타이므로 메이저 버전 변경 없이 호환성이 깨질 수 있습니다.

- [Mastra Workers 공식 발표](https://mastra.ai/blog/announcing-mastra-workers)
- [Mastra 내구성 에이전트 문서](https://mastra.ai/docs/harness/durable-agents)
