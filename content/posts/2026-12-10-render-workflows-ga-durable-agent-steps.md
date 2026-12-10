---
title: "Render Workflows 정식 출시: AI 작업을 실패한 단계부터 이어 간다"
date: 2026-12-10T22:00:01+09:00
draft: false
slug: "render-workflows-ga-durable-agent-steps"
tags: ["AI 에이전트","백엔드","워크플로"]
summary: "중간 결과를 저장하는 Flow와 전체를 재시도하는 Task를 구분합니다."
---

Render가 12월 9일 Workflows를 정식 출시했다. 오래 걸리는 AI 작업이나 데이터 처리가 중단돼도 완료 단계의 결과를 다시 쓸 수 있는 서비스다.

## Flow와 Task의 복구 단위

Flow는 명시한 단계의 결과를 저장한다. 실행 머신이 중단되면 새 머신에서 흐름을 재생하되 끝난 단계는 저장된 결과를 반환한다. 자체 머신에서 실행하는 Task에는 같은 단계 저장이 없어 실패하면 Task 처음부터 다시 실행한다. TypeScript·Python SDK, CLI, API로 실행을 시작할 수 있다.

출시 안내 기준 활성 실행은 최대 24시간이다. Flow의 시간 기반 대기는 최고 30일이며, 대기 중 컴퓨팅 자원은 반납한다. 사람 승인이나 외부 이벤트 신호에 반응하는 기능은 후속 계획이다. 컴퓨팅 외에 실행 상태 저장이나 연결한 모델의 비용은 따로 확인해야 한다.

긴 문서 처리라면 추출·분류·결과 생성 중 실패 지점을 분리할 수 있다. 하지만 외부 API 호출이 끝난 직후 결과를 저장하기 전에 연결이 끊기면 같은 요청이 재실행될 수 있다. 메일 발송이나 청구 같은 작업의 중복 방지는 단계 복구와 별도로 설계할 부분이다.

- [Render Workflows 정식 출시 안내](https://render.com/blog/render-workflows-generally-available)
