---
title: "Grafana Gavel-1: 에이전트 로그의 요청 이행을 판정하는 모델"
date: 2026-12-11T12:40:00+09:00
draft: false
tags: ["Grafana", "Agent Evaluation", "Observability"]
summary: "도구 호출 성공과 사용자 요청 충족을 따로 평가합니다. 자체 호스팅 Flash·Nano와 비공개 클라우드 프리뷰를 구분했습니다."
---

Grafana Labs가 12월 10일 에이전트 세션을 평가하는 Gavel-1 계열을 공개했습니다. 대시보드를 만들고 쿼리를 작성하는 O11y-1 Flash와 달리, Gavel-1의 일은 대화와 도구 실행 기록을 보고 사용자 요청이 충족됐는지 판정하는 것입니다.

## HTTP 200이어도 사용자 요청은 실패할 수 있다

예를 들어 사용자가 심각한 결제 장애만 알려 달라고 했는데 에이전트가 경고 알림까지 보냈다면, 알림 API가 성공했어도 요청을 제대로 지킨 건 아닙니다. Gavel-1은 세션을 읽고 실패·부분 완료·완료 가능성을 반환합니다. 이 점수로 검토 순서를 정할 수 있지만, 모델이 세션 밖의 실제 시스템 상태까지 확인한 것은 아닙니다.

## 자체 호스팅과 벤치마크를 읽는 법

Flash(5B)와 Nano(2B) 가중치는 Apache 2.0으로 제공됩니다. Grafana Cloud에서 바로 고르는 호스팅 버전은 비공개 프리뷰입니다. 내부 JudgeBench는 미학습 94개 작업의 538개 세션으로 평가했으며, 발표의 88.2 대 66.0은 정상 세션 통과율에서 실패 세션 통과율을 뺀 점수입니다. 전체 정확도도, 공개 가중치 두 모델이 공통으로 낸 점수도 아닙니다. 특히 제작사는 Nano가 나쁜 세션의 45%를 통과시켰다고 밝혔습니다.

업무에 붙일 때는 사람이 판정한 실제 세션으로 기준선을 만들고, 실패를 성공으로 분류하는 비율부터 보는 편이 좋습니다. 자체 호스팅에서 판정하더라도 원본 대화가 관측 시스템으로 전송되는지는 별도 텔레메트리 설정에 달려 있습니다.

[Grafana 발표와 평가 조건](https://grafana.com/blog/introducing-gavel-1/) · [자체 평가 및 텔레메트리 문서](https://grafana.com/docs/grafana-cloud/observe-and-act/agent-observability/evaluate-and-improve/judge-task-completion-with-gavel-1/)
